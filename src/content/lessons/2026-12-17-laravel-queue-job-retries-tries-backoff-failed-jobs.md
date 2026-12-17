---
categories: [PHP, Laravel]
title: "Laravel Queue Retries: Tries, Backoff, MaxExceptions and What Lands in failed_jobs"
seoTitle: "Laravel Queue Job Retries Explained: #[Tries], #[Backoff], MaxExceptions, retryUntil, failed() and ShouldBeEncrypted (Real Worker Logs)"
date: 2026-12-17
description: "By default a Laravel queue job gets one attempt. Real Laravel 13.45 worker logs show what #[Tries], #[Backoff([1, 2])], release(), #[MaxExceptions], retryUntil() and failed() actually do, why retries can send the same email three times, and why a failed job can leave a card token in plain text in failed_jobs."
summary: "A queued job that throws once is gone unless you allow retries: the worker's default is --tries=1. In a Laravel 13.45 demo with real queue:work processes, #[Tries(3)] #[Backoff([1, 2])] got a flaky API job through on attempt 3. A job that only called release() still failed with MaxAttemptsExceededException. retryUntil() overrode Tries(2) and gave 5 attempts. A job that sent an email before the failing step sent it 3 times. And a failed job stored a fake card token in plain text in failed_jobs.payload until the job used ShouldBeEncrypted."
tags: ["php", "laravel", "queues", "security", "concurrency", "best-practices"]
hero: "posts/laravel-queue-job-retries-tries-backoff-failed-jobs-hero.webp"
heroAlt: "A glowing teal orb travels along a dark track in three dotted arcs that grow longer and higher, with faded copies of the orb at each landing point; on the right stands an open amber tray with a translucent teal panel hovering above it like a lid"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues and Encryption docs and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database queue on SQLite 3.45.2, database cache store) run on 17 Dec 2026 at about 5:54 PM IST. Each scenario dispatches its job(s) and then starts a real `php artisan queue:work` process.*

Quick answer:

- A job is attempted **once** unless you allow more. `queue:work` defaults to `--tries=1`. Put `#[Tries(3)]` on the job class (it overrides `--tries`).
- Add `#[Backoff([10, 30, 60])]` so retries wait. Without it, a failed job is retried immediately.
- `$this->release()` **uses up an attempt**. A job that only releases itself still ends up in `failed_jobs` with `MaxAttemptsExceededException`.
- `#[MaxExceptions(3)]` lets a job be released many times but fail after 3 real exceptions.
- `retryUntil()` beats `Tries`. It is calculated when you dispatch, not when the job runs.
- Retries re-run **the whole `handle()` method**. Anything done before the failing line (emails, charges, API calls) happens again unless you guard it.
- `failed_jobs` keeps the serialized job, so it stores any secret in the job's properties. Use `ShouldBeEncrypted` for jobs that carry tokens or personal data, and prune `failed_jobs` on a schedule.

This continues the concurrency series: [jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [atomic locks](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing) and [row locking](/lessons/2026-12-16-laravel-pessimistic-optimistic-locking-lockforupdate-sharedlock-version-column). Those lessons stopped two copies of the same work running at once. This one is about the same job running **again**, one attempt after another.

## The setup

Every scenario:

1. clears the `jobs`, `failed_jobs` and cache tables,
2. dispatches one or two jobs,
3. runs `php artisan queue:work database --stop-when-empty-for=3 --sleep=0.2` as a separate process (it exits once the queue has been idle for 3 seconds),
4. prints what each attempt did, using `+seconds` since dispatch, then counts the rows in `jobs` and `failed_jobs`.

The `worker|` lines are the worker's own output.

## 1) The default: one attempt, then failed_jobs

A job with no `Tries` attribute that always throws:

```php
class ChargeCardNoTries implements ShouldQueue
{
    use Queueable;

    public function handle(): void
    {
        throw new RuntimeException('Payment API timed out');
    }

    public function failed(?Throwable $e): void { /* log it */ }
}
```

```text
1) No Tries attribute, worker started without --tries (default --tries=1), handle() always throws
 worker| App\Jobs\ChargeCardNoTries .. RUNNING
 worker| App\Jobs\ChargeCardNoTries .. 3.43ms FAIL
 [+ 0.3s] ChargeCardNoTries attempt 1 handle calling payment API
 [+ 0.3s] ChargeCardNoTries attempt 1 failed() RuntimeException: Payment API timed out
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

The job got one attempt. A two-second hiccup at your payment provider is enough to make it fail permanently. The docs say it directly: "By default, Laravel will only attempt a job once." In the framework source, `queue:work` has `{--tries=1 : The number of times to attempt a job before logging it failed}`. `--tries=0` means retry forever. That's rarely what you want, because a job that can never succeed keeps coming back.

## 2) Tries + Backoff: survive a flaky API

```php
use Illuminate\Queue\Attributes\Backoff;
use Illuminate\Queue\Attributes\Tries;

#[Tries(3)]
#[Backoff([1, 2])]
class SyncInvoice implements ShouldQueue
{
    use Queueable;

    public ?string $step = null;

    public function handle(): void
    {
        $this->step = 'invoice built';
        // the accounting API answers 503 until attempt 3 ...
    }
}
```

```text
2) #[Tries(3)] #[Backoff([1, 2])], API is back on attempt 3
 worker| App\Jobs\SyncInvoice .. RUNNING
 worker| App\Jobs\SyncInvoice .. 3.10ms FAIL
 worker| App\Jobs\SyncInvoice .. RUNNING
 worker| App\Jobs\SyncInvoice .. 1.54ms FAIL
 worker| App\Jobs\SyncInvoice .. RUNNING
 worker| App\Jobs\SyncInvoice .. 1.28ms DONE
 [+ 0.3s] SyncInvoice attempt 1 handle API returned 503 -> throw
 [+ 1.1s] SyncInvoice attempt 2 handle API returned 503 -> throw
 [+ 3.1s] SyncInvoice attempt 3 handle API 200 -> done
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

`FAIL` in the worker output means *this attempt* threw. The job went back on the queue. It only became a failed job once all three attempts were used.

How the delays work: `Backoff([1, 2])` means wait 1 second before retry 1 and 2 seconds before retry 2. If there are more retries than values, the last value is reused (`Worker::calculateBackoff()` reads `$backoff[$job->attempts() - 1] ?? last($backoff)`). The gaps above are 0.8s and 2.0s, not exactly 1s and 2s, because the database queue stores `available_at` as a whole-second Unix timestamp. In production, use values like `[10, 30, 60]` so a struggling API gets time to recover.

You can also set a worker-wide `--backoff=3` on `queue:work`. A `Backoff` attribute or `backoff()` method on the job takes precedence.

## 3) When every attempt fails: what failed() receives

The same job, but the API never comes back:

```text
3) Same job, API never comes back: failed() gets the last exception; $this->step set in handle() is gone
 [+ 0.3s] SyncInvoice attempt 1 handle API returned 503 -> throw
 [+ 0.9s] SyncInvoice attempt 2 handle API returned 503 -> throw
 [+ 2.9s] SyncInvoice attempt 3 handle API returned 503 -> throw
 [+ 2.9s] SyncInvoice attempt 3 failed() RuntimeException: Accounting API 503 on attempt 3 | $this->step = NULL
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

Two things to notice:

- `failed()` got the **exception from the last attempt**.
- `$this->step` was set in `handle()`, but it is `NULL` in `failed()`. The docs warn: "A new instance of the job is instantiated before invoking the `failed` method; therefore, any class property modifications that may have occurred within the `handle` method will be lost." If `failed()` needs to know how far the job got, store that progress in the database.

Use `failed()` to undo partial work, mark the order as "sync failed" and alert someone. Don't just log there.

## 4) release() uses up attempts too

A polling job that never throws. While the payment is still pending, it releases itself to check again in a second:

```php
#[Tries(3)]
class PollPaymentStatus implements ShouldQueue
{
    use Queueable;

    public function handle(): void
    {
        // still pending
        $this->release(1);
    }
}
```

```text
4) #[Tries(3)], job never throws, only $this->release(1) while "pending"
 worker| App\Jobs\PollPaymentStatus .. RUNNING
 worker| App\Jobs\PollPaymentStatus .. 3.24ms RELEASED
 worker| App\Jobs\PollPaymentStatus .. RUNNING
 worker| App\Jobs\PollPaymentStatus .. 1.58ms RELEASED
 worker| App\Jobs\PollPaymentStatus .. RUNNING
 worker| App\Jobs\PollPaymentStatus .. 1.52ms RELEASED
 worker| App\Jobs\PollPaymentStatus .. RUNNING
 worker| App\Jobs\PollPaymentStatus .. 1.43ms FAIL
 [+ 0.3s] PollPaymentStatus attempt 1 handle still pending -> release(1)
 [+ 0.9s] PollPaymentStatus attempt 2 handle still pending -> release(1)
 [+ 1.9s] PollPaymentStatus attempt 3 handle still pending -> release(1)
 [+ 3.0s] PollPaymentStatus attempt 4 failed() MaxAttemptsExceededException: App\Jobs\PollPaymentStatus has been attempted too many times.
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

There was no exception at all, yet the job failed. `handle()` ran 3 times. On the 4th pickup, the worker checked `attempts() > maxTries` **before** calling `handle()` (`markJobAsFailedIfAlreadyExceedsMaxAttempts()` in `Worker.php`) and failed the job with `MaxAttemptsExceededException`. The same applies when the `WithoutOverlapping` or `RateLimited` middleware release a job. The docs list both under ways attempts get "consumed". Jobs that release themselves need a much higher `Tries`, or a time limit instead (scenario 6).

## 5) MaxExceptions: many releases, few real errors

```php
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;

#[Tries(10)]
#[MaxExceptions(2)]
class CallRateLimitedApi implements ShouldQueue
{
    // attempts 1-3: rate limited -> $this->release(); after that the API throws
}
```

```text
5) #[Tries(10)] #[MaxExceptions(2)]: 3 releases, then the API throws
 [+ 0.3s] CallRateLimitedApi attempt 1 handle rate limited -> release()
 [+ 0.3s] CallRateLimitedApi attempt 2 handle rate limited -> release()
 [+ 0.3s] CallRateLimitedApi attempt 3 handle rate limited -> release()
 [+ 0.3s] CallRateLimitedApi attempt 4 handle API error -> throw
 [+ 0.4s] CallRateLimitedApi attempt 5 handle API error -> throw
 [+ 0.4s] CallRateLimitedApi attempt 5 failed() RuntimeException: Partner API 500 on attempt 5
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

The three releases didn't count as exceptions. The job failed on the second real exception (attempt 5 of 10). Under the hood, the worker counts exceptions in the **cache** under `job-exceptions:{job uuid}`. That means every worker must use the same shared cache store (database, Redis), not the per-process `array` store, and not a local `file` store if your workers run on more than one server.

## 6) retryUntil() wins over Tries

```php
#[Tries(2)]
#[Backoff(1)]
class RetryWindowJob implements ShouldQueue
{
    public function retryUntil(): DateTime
    {
        return now()->addSeconds(4)->toDateTime();
    }
    // handle() always throws
}
```

```text
6) #[Tries(2)] #[Backoff(1)] plus retryUntil() = now + 4s
 [+ 0.4s] RetryWindowJob attempt 1 handle throw
 [+ 0.6s] RetryWindowJob attempt 2 handle throw
 [+ 1.6s] RetryWindowJob attempt 3 handle throw
 [+ 2.6s] RetryWindowJob attempt 4 handle throw
 [+ 3.6s] RetryWindowJob attempt 5 handle throw
 [+ 3.6s] RetryWindowJob attempt 5 failed() RuntimeException: Still failing on attempt 5
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

`Tries(2)` was ignored, and the job got 5 attempts in 4 seconds. The docs: "If both `retryUntil` and `tries` are defined, Laravel gives precedence to the `retryUntil` method." The deadline is calculated **when the job is dispatched** and stored in the payload (`'retryUntil' => $this->getJobExpiration($job)` in `Queue.php`). A job that waits an hour in a backed-up queue may get no retries at all if its window was shorter than that. Laravel 13 also has a `#[RetryFor(minutes: 10)]` attribute for the same thing. This is the right tool for polling and rate-limited jobs: "keep trying for 10 minutes", however many attempts that takes.

## 7) Retries re-run everything before the failing line

This is the bug that reaches customers. The job emails a receipt, **then** syncs the order to a CRM. The CRM is down for two attempts:

```php
#[Tries(3)]
class SendReceiptThenSync implements ShouldQueue
{
    public function handle(): void
    {
        Mail::to($this->order->email)->send(new Receipt($this->order)); // step 1
        $this->crm->sync($this->order);                                 // step 2 throws on attempts 1-2
    }
}
```

The demo ran two copies of this job: order 501 as written above, and order 502 with a guard (below).

```text
7) Side effect before the failing step: email the receipt, then CRM sync fails twice (#[Tries(3)])
 [+ 0.3s] SendReceiptThenSync attempt 1 handle receipt email sent
 [+ 0.3s] SendReceiptThenSync attempt 1 handle CRM sync 503 -> throw
 [+ 0.3s] SendReceiptThenSync(guarded) attempt 1 handle receipt email sent
 [+ 0.3s] SendReceiptThenSync(guarded) attempt 1 handle CRM sync 503 -> throw
 [+ 0.3s] SendReceiptThenSync attempt 2 handle receipt email sent
 [+ 0.3s] SendReceiptThenSync attempt 2 handle CRM sync 503 -> throw
 [+ 0.4s] SendReceiptThenSync(guarded) attempt 2 handle receipt already sent -> skip
 [+ 0.4s] SendReceiptThenSync(guarded) attempt 2 handle CRM sync 503 -> throw
 [+ 0.4s] SendReceiptThenSync attempt 3 handle receipt email sent
 [+ 0.4s] SendReceiptThenSync attempt 3 handle CRM sync 200 -> done
 [+ 0.4s] SendReceiptThenSync(guarded) attempt 3 handle receipt already sent -> skip
 [+ 0.4s] SendReceiptThenSync(guarded) attempt 3 handle CRM sync 200 -> done
 => receipt emails for order 501 (no guard): 3
 => receipt emails for order 502 (insertOrIgnore on unique(order_id, kind)): 1
```

The retries "worked": the CRM sync eventually succeeded. But the customer got **three** receipts. With a charge or payout instead of an email, that's money sent three times. The guarded version claims the side effect first, using a unique index:

```php
// migration: $table->unique(['order_id', 'kind']);
$claimed = DB::table('receipts_sent')->insertOrIgnore([
    'order_id' => $this->order->id, 'kind' => 'receipt',
    'created_at' => now(), 'updated_at' => now(),
]);

if ($claimed) {
    Mail::to($this->order->email)->send(new Receipt($this->order));
}

$this->crm->sync($this->order);
```

Even better, split it into **two jobs**: one that sends the receipt, one that syncs the CRM. Each then retries only its own step. Pass the same idempotency key to payment APIs on every attempt (see [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints)).

In this guarded version, the claim row is written just before the email is sent. If the mail call itself throws, a retry will skip the email. For a must-deliver message, record "sent" only after the send succeeds, or put the email in its own job.

## 8) Security: failed_jobs keeps your secrets

A job that carries a card-vault token in a constructor property (a fake `tok_demo_4242` in the demo) fails while the vault is down. A second copy of the same job implements `ShouldBeEncrypted`:

```php
use Illuminate\Contracts\Queue\ShouldBeEncrypted;

class StoreCardToken implements ShouldQueue
{
    use Queueable;

    public function __construct(public int $customerId, public string $cardToken) {}
    // handle() throws 'Card vault unavailable' while the vault is down
}

class StoreCardTokenEncrypted extends StoreCardToken implements ShouldBeEncrypted {}
```

```text
8) What a failed job leaves in failed_jobs.payload (fake demo token tok_demo_4242), plain vs ShouldBeEncrypted
 StoreCardToken payload contains "tok_demo_4242": YES data.command starts: O:23:"App\Jobs\StoreCardToken":2:{s:10:"customerId";i:7;s:9:
 StoreCardTokenEncrypted payload contains "tok_demo_4242": no data.command starts: eyJpdiI6IlVqSGE0QW5tNjliMmkvQzZBMC81cmc9PSIsInZhbHVlIjoianVu
 $ php artisan queue:failed
 <failed_at> 128a50a8-d09d-457b-a652-a7dc3be1bb0a database@default App\Jobs\StoreCardTokenEncrypted
 <failed_at> 0588f21d-bfb2-4f01-be6c-5eb817ddfc48 database@default App\Jobs\StoreCardToken
 (vault is back) $ php artisan queue:retry all
 INFO Pushing failed queue jobs back onto the queue.
 128a50a8-d09d-457b-a652-a7dc3be1bb0a .. 3.57ms DONE
 0588f21d-bfb2-4f01-be6c-5eb817ddfc48 .. 0.47ms DONE
 => after queue:retry: jobs 2, failed_jobs 0
 worker| App\Jobs\StoreCardTokenEncrypted .. 3.84ms DONE
 worker| App\Jobs\StoreCardToken .. 1.29ms DONE
 [+ 4.4s] StoreCardTokenEncrypted attempt 1 handle stored token ending 4242
 [+ 4.4s] StoreCardToken attempt 1 handle stored token ending 4242
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

The plain job's payload is PHP `serialize()` output with the token in clear text. It sits in the `jobs` table while queued and in `failed_jobs` after it fails, until someone deletes it. Database backups, read replicas, admin tools and anyone with SQL access can read it. With `ShouldBeEncrypted`, Laravel encrypts the serialized job with your app's encrypter before pushing it (`Queue::createObjectPayload()`), so the payload is an encrypted string. `queue:retry` still worked for both jobs, and the retried jobs started again at attempt 1.

Also:

- Workers need the same `APP_KEY` to decrypt. When you rotate the key, keep the old one in `APP_PREVIOUS_KEYS` (see the [Laravel encryption lesson](/lessons/2026-11-16-encryption-laravel-crypt-app-key-sodium)) until old jobs have drained.
- `failed_jobs.exception` stores the whole exception as a string, **including the stack trace** (`(string) $exception` in `DatabaseUuidFailedJobProvider::log()`). Don't put tokens or personal data in exception messages.
- Pass IDs instead of secrets where you can: queue `$customerId` and load the token from the vault inside `handle()`.
- Laravel doesn't prune `failed_jobs` by itself. Schedule `php artisan queue:prune-failed --hours=48` (with no `--hours` option it prunes records older than 24 hours).

## Stop retrying errors that will never succeed

Retrying a 401 or a validation error just wastes attempts and delays the alert. Laravel 13 has two ways to fail immediately:

```php
// bootstrap/app.php: never retry these exceptions
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetry([InvalidPodcastSourceException::class]);
})

// or per job, as middleware
public function middleware(): array
{
    return [new FailOnException([AuthorizationException::class])];
}
```

## Checklist

- [ ] Every queued job that calls an external service has `#[Tries(n)]` or `#[RetryFor(...)]`. Don't rely on the worker's `--tries=1` default.
- [ ] Retries have `#[Backoff([...])]`, and the delays grow (for example `[10, 30, 60]`)
- [ ] Jobs that call `release()`, or use `WithoutOverlapping` / `RateLimited`, have a time limit (`RetryFor`/`retryUntil()`) or a high `Tries` plus `MaxExceptions`
- [ ] All workers share one cache store (needed for `MaxExceptions`)
- [ ] `handle()` is safe to run again: side effects are claimed with a unique key, or split into separate jobs
- [ ] `failed()` records the failure somewhere a human will see it, and keeps progress in the database, not in job properties
- [ ] Jobs with tokens, passwords or personal data implement `ShouldBeEncrypted`, or carry only IDs
- [ ] `queue:prune-failed` runs on a schedule. Exception messages contain no secrets.
- [ ] Permanent errors use `dontRetry()` or `FailOnException` so they fail fast

**Where it applies in real work:** payment and payout jobs, invoice and accounting sync, CRM and email-marketing webhooks, SMS/WhatsApp sends, PDF generation, and any job that calls a third-party API. If you'd like a review of a Laravel app's queues for duplicate side effects and leaked job payloads, see [PHP Hub services](/services). Related: [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [Laravel atomic locks and ShouldBeUnique](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing), [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) and [PHP and Laravel logging without leaking PII](/lessons/2026-11-22-php-laravel-logging-without-leaking-pii).

## Sources

- Laravel 13.x docs: [Queues, Max Attempts](https://laravel.com/docs/13.x/queues#max-attempts) ("By default, Laravel will only attempt a job once", ways attempts are consumed, `Tries` overrides `--tries`, `--tries=0`), [Time Based Attempts](https://laravel.com/docs/13.x/queues#time-based-attempts) (`retryUntil` precedence, `RetryFor`), [Max Exceptions](https://laravel.com/docs/13.x/queues#max-exceptions), [Stopping Retries by Exception](https://laravel.com/docs/13.x/queues#stopping-retries-by-exception), [Failing Jobs on Specific Exceptions](https://laravel.com/docs/13.x/queues#fail-jobs-on-exceptions)
- Laravel 13.x docs: [Dealing With Failed Jobs](https://laravel.com/docs/13.x/queues#dealing-with-failed-jobs) (`--backoff`, `Backoff` arrays), [Cleaning Up After Failed Jobs](https://laravel.com/docs/13.x/queues#cleaning-up-after-failed-jobs) (new instance warning, `MaxAttemptsExceededException`), [Retrying Failed Jobs](https://laravel.com/docs/13.x/queues#retrying-failed-jobs), [Pruning Failed Jobs](https://laravel.com/docs/13.x/queues#pruning-failed-jobs), [Encrypted Jobs](https://laravel.com/docs/13.x/queues#encrypted-jobs)
- Laravel 13.x docs: [Encryption, Gracefully Rotating Encryption Keys](https://laravel.com/docs/13.x/encryption#gracefully-rotating-encryption-keys) (`APP_PREVIOUS_KEYS`)
- laravel/framework 13.45.0 source: `Illuminate/Queue/Console/WorkCommand.php` (`--tries=1`, `--backoff=0` defaults), `Queue/Worker.php` (`markJobAsFailedIfAlreadyExceedsMaxAttempts`, `markJobAsFailedIfWillExceedMaxAttempts`, `markJobAsFailedIfWillExceedMaxExceptions` with the `job-exceptions:` cache key, `calculateBackoff`), `Queue/Queue.php` (`createObjectPayload`, `jobShouldBeEncrypted`, `getJobExpiration`), `Queue/Console/RetryCommand.php` (`resetAttempts`, `refreshRetryUntil`), `Queue/Failed/DatabaseUuidFailedJobProvider.php` (`log`), `Support/InteractsWithTime.php` (`availableAt`, whole seconds)
