---
categories: [PHP, Laravel]
title: "Laravel Job Middleware: RateLimited and WithoutOverlapping on Real Workers"
seoTitle: "Laravel Queue Job Middleware: RateLimited, WithoutOverlapping, releaseAfter, dontRelease, shared() and the Tries Trap (Real Worker Logs)"
date: 2026-12-18
description: "Laravel's RateLimited and WithoutOverlapping job middleware release jobs back onto the queue, and every release counts as an attempt. Real Laravel 13.45 worker logs show rate-limited SMS jobs failing with the default --tries=1, overlapping jobs being dropped, dontRelease() deleting jobs quietly, and a misspelled limiter name turning the limit off."
summary: "Job middleware wraps a queued job's handle() method. RateLimited holds a job back when a named limiter is used up, and WithoutOverlapping stops two jobs with the same key from running at the same time. Both do it by releasing the job, and a release uses up an attempt. In a Laravel 13.45 demo with real queue:work processes, 4 SMS jobs behind a limit of 2 per 6 seconds all went out when the job had #[Tries(10)], but with the default of 1 try the 2 extra jobs landed in failed_jobs. dontRelease() deleted the extra jobs without a trace in failed_jobs. A limiter name with a typo let all 4 jobs run at once. With two workers, WithoutOverlapping made two jobs for the same invoice run one after the other, but only within the same job class unless you add shared()."
tags: ["php", "laravel", "queues", "job-middleware", "rate-limiting", "concurrency"]
hero: "posts/laravel-job-middleware-ratelimited-withoutoverlapping-hero.webp"
heroAlt: "Rows of glowing teal orbs crowd together on the left and funnel toward a narrow gap between two amber posts; one orb is passing through the gap, and on the right four teal orbs continue in a single evenly spaced line"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues docs and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database queue driver in a separate SQLite file, database cache store, SQLite 3.45.2) run on 18 Dec 2026 at about 6:03 PM IST. Each scenario dispatches its jobs and then starts one or two real `php artisan queue:work` processes.*

Quick answer:

- **`RateLimited('name')`** checks a limiter you registered with `RateLimiter::for('name', ...)`. If the limit is used up, the job is **released** back onto the queue until the window resets (plus 3 seconds).
- **`WithoutOverlapping($key)`** takes a cache lock for that key. If another job already holds it, this job is **released** (by default, with no delay).
- **Every release counts as an attempt.** With the default of 1 try, a job that gets released once **fails** the next time a worker picks it up, with `MaxAttemptsExceededException`. Give these jobs a higher `#[Tries]` or a time limit (`retryUntil()` / `#[RetryFor]`).
- **`dontRelease()`** deletes the job instead of releasing it. It does not go to `failed_jobs`, so the work disappears quietly.
- If the limiter name doesn't match a registered limiter, `RateLimited` **runs the job without any limit**.

This continues the queue series: [jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [atomic locks and ShouldBeUnique](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing), [row locking](/lessons/2026-12-16-laravel-pessimistic-optimistic-locking-lockforupdate-sharedlock-version-column) and [queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs). The retries lesson showed that `$this->release()` uses up an attempt. Both middleware in this lesson call `release()` for you.

## The setup

Every scenario:

1. clears the queue, `failed_jobs`, the event log and the cache (including cache locks),
2. dispatches the jobs,
3. starts one real `php artisan queue:work external --sleep=0.2` process, or two at the same time for the overlap scenarios,
4. stops the workers once the jobs table is empty and no job is still running, then prints what each job did, as `+seconds` since dispatch.

The demo command stops the workers itself, which is why the worker output ends with `Worker STOPPED Interrupted`. The `worker|` lines are the worker's own output. `external` is the demo's name for a database queue stored in a separate SQLite file.

The demo limiter allows **2 jobs every 6 seconds**:

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

public function boot(): void
{
    RateLimiter::for('sms', fn (object $job) => Limit::perSecond(2, 6));
}
```

In a real app the window would usually be per minute or per hour, for example `Limit::perMinute(50)`. Six seconds keeps the demo short.

## 1) Without middleware: everything runs at once

Four SMS jobs, no middleware, one worker:

```text
1) Four SMS jobs, no middleware, one worker
 [+ 0.3s] SendSmsPlain A attempt 1 SENT
 [+ 0.3s] SendSmsPlain B attempt 1 SENT
 [+ 0.3s] SendSmsPlain C attempt 1 SENT
 [+ 0.3s] SendSmsPlain D attempt 1 SENT
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

All four are sent within the same fraction of a second. If the SMS gateway only allows 2 calls per window, two of them would be rejected.

## 2) RateLimited: extra jobs wait for the next window

The job returns the middleware from `middleware()`:

```php
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\RateLimited;

#[Tries(10)]
class SendSmsRateLimited implements ShouldQueue
{
    use Queueable;

    public function __construct(public string $label) {}

    public function middleware(): array
    {
        return [new RateLimited('sms')];
    }

    public function handle(): void
    {
        // call the SMS gateway
    }
}
```

```text
2) Four SMS jobs, RateLimited('sms'), #[Tries(10)]
 worker| App\Jobs\SendSmsRateLimited .. 4.06ms DONE
 worker| App\Jobs\SendSmsRateLimited .. 1.63ms DONE
 worker| App\Jobs\SendSmsRateLimited .. 1.13ms RELEASED
 worker| App\Jobs\SendSmsRateLimited .. 1.10ms RELEASED
 worker| App\Jobs\SendSmsRateLimited .. 3.01ms DONE
 worker| App\Jobs\SendSmsRateLimited .. 1.82ms DONE
 [+ 0.3s] SendSmsRateLimited A attempt 1 SENT
 [+ 0.3s] SendSmsRateLimited B attempt 1 SENT
 [+ 8.7s] SendSmsRateLimited C attempt 2 SENT
 [+ 8.7s] SendSmsRateLimited D attempt 2 SENT
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

- A and B are sent at +0.3s. That uses up the limit of 2.
- C and D are **RELEASED**, not run. `handle()` is never called for them on that attempt.
- C and D are sent at +8.7s, on **attempt 2**. The middleware releases a rate-limited job for "seconds until the window resets, plus 3" (`availableIn($key) + 3` in the framework source), so the job comes back after the 6-second window has ended.

All four SMS messages went out, two per window. You can set your own delay with `releaseAfter(60)`, which releases the job for 60 seconds instead.

## 3) The trap: released jobs use up attempts

Same job, same limiter, but **no `Tries` attribute**. The worker's default is `--tries=1`.

```text
3) Same, but no Tries attribute (default --tries=1)
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 4.24ms DONE
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 1.67ms DONE
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 1.12ms RELEASED
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 1.12ms RELEASED
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 1.23ms FAIL
 worker| App\Jobs\SendSmsRateLimitedOneTry .. 0.72ms FAIL
 [+ 0.3s] SendSmsRateLimitedOneTry A attempt 1 SENT
 [+ 0.3s] SendSmsRateLimitedOneTry B attempt 1 SENT
 => jobs table: 0 row(s); failed_jobs: 2 row(s)
 failed: SendSmsRateLimitedOneTry | Illuminate\Queue\MaxAttemptsExceededException: App\Jobs\SendSmsRateLimitedOneTry has been attempted too many times.
 failed: SendSmsRateLimitedOneTry | Illuminate\Queue\MaxAttemptsExceededException: App\Jobs\SendSmsRateLimitedOneTry has been attempted too many times.
```

C and D were released once, and when the worker picked them up again their attempt count was already over 1. The worker failed them **before** `handle()` ran. Two SMS messages were never sent, and nothing in the job threw an exception.

The docs warn about this: "Releasing a rate limited job back onto the queue will still increment the job's total number of `attempts`." They suggest tuning `Tries` and `MaxExceptions`, or using `retryUntil()` to set a time limit instead. A time limit suits rate limiting well, because you usually care that the job runs *eventually*, not how many times it was put back.

## 4) dontRelease(): the extra jobs vanish

```php
public function middleware(): array
{
    return [(new RateLimited('sms'))->dontRelease()];
}
```

```text
4) Same, RateLimited('sms')->dontRelease()
 worker| App\Jobs\SendSmsRateLimitedDrop .. 4.64ms DONE
 worker| App\Jobs\SendSmsRateLimitedDrop .. 1.84ms DONE
 worker| App\Jobs\SendSmsRateLimitedDrop .. 0.98ms DONE
 worker| App\Jobs\SendSmsRateLimitedDrop .. 0.95ms DONE
 [+ 0.3s] SendSmsRateLimitedDrop A attempt 1 SENT
 [+ 0.3s] SendSmsRateLimitedDrop B attempt 1 SENT
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

The worker reports all four jobs as **DONE**, but only A and B were sent. C and D were deleted without running, and they are **not** in `failed_jobs`. Use `dontRelease()` only when dropping the work is acceptable, for example a "refresh the dashboard cache" job that will be dispatched again soon. Don't use it for messages, payments or syncs you need to be sure happened.

## 5) A misspelled limiter name turns the limit off

The limiter is registered as `'sms'`, but the job asks for `'sms-api'`:

```php
return [new RateLimited('sms-api')];
```

```text
5) Four SMS jobs, RateLimited('sms-api') but the limiter is registered as 'sms' (typo), #[Tries(10)]
 [+ 0.3s] SendSmsTypoLimiter A attempt 1 SENT
 [+ 0.3s] SendSmsTypoLimiter B attempt 1 SENT
 [+ 0.3s] SendSmsTypoLimiter C attempt 1 SENT
 [+ 0.3s] SendSmsTypoLimiter D attempt 1 SENT
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

All four were sent at once, and nothing warned about it. In the framework source, if no limiter is registered under that name, `RateLimited` just calls the next step and runs the job. The same happens if the `RateLimiter::for()` call is missing, for example after a refactor or in a package that registers its limiters in a service provider that isn't loaded. After adding a job rate limit, check it with a burst like this one and confirm that some jobs are RELEASED.

By default the rate limiter uses your application's default cache store. The rate limiting docs show how to point it at another store with a `limiter` key in `config/cache.php`. Whichever store you use, all workers must share it, or each worker counts separately.

## 6) Two workers, same invoice, no guard

`WithoutOverlapping` only matters when jobs can run at the same time, so the overlap scenarios start **two** workers together. Each job works on invoice #7 for 2 seconds.

```text
6) Two SyncInvoice jobs for invoice #7 (2.0s each), no middleware, two workers
 [+ 0.3s] SyncInvoiceNoGuard invoice #7 attempt 1 START
 [+ 0.3s] SyncInvoiceNoGuard invoice #7 attempt 1 START
 [+ 2.3s] SyncInvoiceNoGuard invoice #7 attempt 1 END
 [+ 2.3s] SyncInvoiceNoGuard invoice #7 attempt 1 END
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

Both jobs start at +0.3s and run side by side. If each one reads the invoice, changes it and writes it back, one change can overwrite the other.

## 7) WithoutOverlapping: one at a time

```php
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\WithoutOverlapping;

#[Tries(10)]
class SyncInvoiceOverlap implements ShouldQueue
{
    use Queueable;

    public function __construct(public int $invoiceId, public float $seconds) {}

    public function middleware(): array
    {
        return [(new WithoutOverlapping($this->invoiceId))->releaseAfter(1)];
    }

    public function handle(): void
    {
        // update invoice $this->invoiceId
    }
}
```

```text
7) Same two jobs, WithoutOverlapping($invoiceId)->releaseAfter(1), #[Tries(10)], two workers
 worker A| App\Jobs\SyncInvoiceOverlap .. 3.14ms RELEASED
 worker A| App\Jobs\SyncInvoiceOverlap .. 1.22ms RELEASED
 worker A| App\Jobs\SyncInvoiceOverlap .. 1.33ms RELEASED
 worker B| App\Jobs\SyncInvoiceOverlap .. 2s DONE
 worker B| App\Jobs\SyncInvoiceOverlap .. 2s DONE
 [+ 0.3s] SyncInvoiceOverlap invoice #7 attempt 1 START
 [+ 2.3s] SyncInvoiceOverlap invoice #7 attempt 1 END
 [+ 2.7s] SyncInvoiceOverlap invoice #7 attempt 4 START
 [+ 4.7s] SyncInvoiceOverlap invoice #7 attempt 4 END
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

- The first job takes the lock for invoice #7 and runs from +0.3s to +2.3s.
- The second job can't get the lock, so it is RELEASED for 1 second (`releaseAfter(1)`). It is released again each time it comes back while the lock is held: three RELEASED lines in total.
- It finally runs from +2.7s to +4.7s, **after** the first job finished, on **attempt 4**.

Three releases for a 2-second job shows why the attempt count matters here too. Without `releaseAfter`, the default release delay is 0, so a blocked job is put straight back and can be picked up again immediately, using up attempts faster.

## 8) WithoutOverlapping with the default tries

```text
8) Same as 7, but no Tries attribute (default --tries=1)
 worker A| App\Jobs\SyncInvoiceOverlapOneTry .. 2s DONE
 worker B| App\Jobs\SyncInvoiceOverlapOneTry .. 3.04ms RELEASED
 worker B| App\Jobs\SyncInvoiceOverlapOneTry .. 1.23ms FAIL
 [+ 0.3s] SyncInvoiceOverlapOneTry invoice #7 attempt 1 START
 [+ 2.3s] SyncInvoiceOverlapOneTry invoice #7 attempt 1 END
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
 failed: SyncInvoiceOverlapOneTry | Illuminate\Queue\MaxAttemptsExceededException: App\Jobs\SyncInvoiceOverlapOneTry has been attempted too many times.
```

The second update to invoice #7 never ran. The docs say it directly: "leaving `Tries` to 1 as it is by default would prevent any overlapping job from being retried later."

`WithoutOverlapping` is built on Laravel's atomic locks, so the cache store must support locks. The docs list `memcached`, `redis`, `dynamodb`, `database`, `file` and `array`; `array` lives in one process, so it can't coordinate separate workers. If a job crashes or times out in a way that leaves the lock behind, `expireAfter(180)` sets how long the lock can live.

## 9) The lock is per job class by default

Now two **different** job classes, `SyncInvoiceOverlap` and `RefreshInvoiceOverlap`, both use `WithoutOverlapping($this->invoiceId)` with key 7, without `shared()`:

```text
9) SyncInvoiceOverlap + RefreshInvoiceOverlap, same key 7, default (per-class) keys, two workers
 [+ 0.3s] SyncInvoiceOverlap invoice #7 attempt 1 START
 [+ 0.3s] RefreshInvoiceOverlap invoice #7 attempt 1 START
 [+ 2.3s] SyncInvoiceOverlap invoice #7 attempt 1 END
 [+ 2.3s] RefreshInvoiceOverlap invoice #7 attempt 1 END
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

They overlap. By default the lock key includes the job class, so the same key in two classes means two different locks.

## 10) shared(): one lock across job classes

Add `->shared()` to the middleware in both classes:

```php
return [(new WithoutOverlapping($this->invoiceId))->releaseAfter(1)->shared()];
```

```text
10) SyncInvoiceShared + RefreshInvoiceShared, same key 7, both ->shared(), two workers
 worker A| App\Jobs\RefreshInvoiceShared .. 3.49ms RELEASED
 worker A| App\Jobs\RefreshInvoiceShared .. 1.21ms RELEASED
 worker A| App\Jobs\RefreshInvoiceShared .. 1.22ms RELEASED
 worker B| App\Jobs\SyncInvoiceShared .. 2s DONE
 worker B| App\Jobs\RefreshInvoiceShared .. 2s DONE
 [+ 0.3s] SyncInvoiceShared invoice #7 attempt 1 START
 [+ 2.3s] SyncInvoiceShared invoice #7 attempt 1 END
 [+ 2.9s] RefreshInvoiceShared invoice #7 attempt 4 START
 [+ 4.9s] RefreshInvoiceShared invoice #7 attempt 4 END
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

Now the refresh waits until the sync is done. If several job classes write to the same record, they all need `shared()` with the same key.

## WithoutOverlapping or ShouldBeUnique?

The [atomic locks lesson](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing) covered `ShouldBeUnique`, which stops a duplicate job from being **queued** while an earlier copy is still waiting or running. The docs describe the difference like this: if you only need to limit the concurrent processing of a job, use `WithoutOverlapping`. In short:

- `ShouldBeUnique`: don't put a second copy on the queue at all.
- `WithoutOverlapping`: let both copies be queued, but don't let them run at the same time. The second one waits and runs later.

## Checklist

- [ ] Jobs using `RateLimited` or `WithoutOverlapping` have a higher `#[Tries]` or a time limit (`retryUntil()` / `#[RetryFor]`), not the default of 1 try
- [ ] Every `RateLimited('name')` matches a `RateLimiter::for('name', ...)` that is actually registered; test with a burst and look for RELEASED
- [ ] `dontRelease()` is only used where losing the job is acceptable
- [ ] `WithoutOverlapping` jobs that touch the same record from different classes use `->shared()`
- [ ] `releaseAfter()` is set so blocked jobs don't spin and burn attempts
- [ ] `expireAfter()` is set so a crashed job can't hold the overlap lock forever
- [ ] All workers share the cache store used by the limiter and the locks
- [ ] `failed_jobs` is monitored, so jobs lost to `MaxAttemptsExceededException` are noticed

**Where it applies in real work:** SMS, WhatsApp and email sends with provider limits, sync jobs for accounting or CRM APIs, invoice and report updates, imports that touch the same customer record, and webhook processing. If you'd like a review of a Laravel app's queues for lost jobs and race conditions, see [PHP Hub services](/services). Related: [Laravel queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [Laravel atomic locks and ShouldBeUnique](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing), [Laravel login rate limiting](/lessons/2026-11-12-laravel-login-rate-limiting-throttle-fortify) and [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints).

## Sources

- Laravel 13.x docs: [Queues, Job Middleware](https://laravel.com/docs/13.x/queues#job-middleware), [Rate Limiting](https://laravel.com/docs/13.x/queues#rate-limiting) (defining limiters with `RateLimiter::for`, release on limit, attempts note, `releaseAfter`, `dontRelease`), [Rate Limiting With Redis](https://laravel.com/docs/13.x/queues#rate-limiting-with-redis)
- Laravel 13.x docs: [Preventing Job Overlaps](https://laravel.com/docs/13.x/queues#preventing-job-overlaps) (release and attempts, the `Tries` = 1 warning, `releaseAfter`, `dontRelease`, `expireAfter`, cache drivers that support locks), [Sharing Lock Keys Across Job Classes](https://laravel.com/docs/13.x/queues#sharing-lock-keys), [Unique Jobs](https://laravel.com/docs/13.x/queues#unique-jobs) (note pointing to `WithoutOverlapping`)
- Laravel 13.x docs: [Rate Limiting, Cache Configuration](https://laravel.com/docs/13.x/rate-limiting#cache-configuration) (default cache store, `limiter` key)
- laravel/framework 13.45.0 source: `Illuminate/Queue/Middleware/RateLimited.php` (unregistered limiter runs the job, `release($this->releaseAfter ?: availableIn + 3)`, `dontRelease` returns without running), `Illuminate/Queue/Middleware/WithoutOverlapping.php` (lock per key, default release delay 0, `dontRelease`, lock key includes a hash of the job name unless `shared()`), `Illuminate/Cache/RateLimiting/Limit.php` (`perSecond`, `perMinute`), `Illuminate/Queue/Worker.php` (`markJobAsFailedIfAlreadyExceedsMaxAttempts`), `Illuminate/Queue/Console/WorkCommand.php` (`--tries=1` default)
