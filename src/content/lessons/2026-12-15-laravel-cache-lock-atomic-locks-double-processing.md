---
categories: [PHP, Laravel]
title: "Laravel Atomic Locks: Cache::lock, block() and ShouldBeUnique to Stop Double Processing"
seoTitle: "Laravel Cache::lock Atomic Locks: Stop Double Payouts and Duplicate Jobs (get, block, refresh, restoreLock, ShouldBeUnique, Real Demo)"
date: 2026-12-15
description: "Two workers handle the same payout at the same time and the money goes out twice. Real Laravel 13.45 logs from two separate PHP processes: no lock, Cache::lock()->get(), block(), the check outside the lock mistake, a TTL shorter than the work, refresh(), restoreLock(), forceRelease() and ShouldBeUnique jobs."
summary: "A check-then-act like 'if the payout is pending, send the money' is not safe when two processes run it at once. In a Laravel 13.45 demo with two real PHP processes, the unlocked version paid one payout twice. Cache::lock() fixed it on the database and file stores, but not on the array store, not when the status was checked before taking the lock, and not when the lock expired before the work was done. refresh() fixed the expiry, restoreLock() released a lock from another process, and ShouldBeUnique kept one copy of a job on the queue."
tags: ["php", "laravel", "cache", "queues", "concurrency", "best-practices"]
hero: "posts/laravel-cache-lock-atomic-locks-double-processing-hero.webp"
heroAlt: "A solid amber cube on a dark slate surface inside a glowing amber ring; one glowing teal orb has entered the ring along the left track while a second teal orb waits on the right track behind a glowing vertical bar"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Cache and Queues docs and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, SQLite 3.45.2) run on 15 Dec 2026 at about 6:03 PM IST, with two separate `php artisan` processes started 0.1 seconds apart in each scenario.*

Quick answer: code like "if the payout is still pending, send the money and mark it paid" breaks when two processes run it at the same moment, because both read `pending` before either writes `paid`. Wrap it in `Cache::lock("payout:{$id}", $seconds)` on a cache store that every server shares (`redis`, `memcached`, `dynamodb` or `database`), **check the status again inside the lock**, give the lock a TTL longer than the work (or `refresh()` it), and use `ShouldBeUnique` when the rule is "only one copy of this job on the queue".

This follows the last two lessons: [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) stops the same request being processed twice, and [jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit) stops a job running before its row exists. Locks cover the gap between them: two workers, a scheduled command and a retry, or two admin clicks that hit the same record at once.

## The setup

A payouts table and a worker that does the classic check-then-act:

```php
$payout = DB::table('payouts')->find($id);

if ($payout->status !== 'pending') {
    return; // already handled
}

$bank->transfer($payout);            // the slow part (1 second in the demo)
DB::table('payouts')->where('id', $id)->update(['status' => 'paid']);
```

The demo records every "transfer" in a `payout_transfers` table, so two rows for one payout means the money went out twice. The demo command starts two worker processes (`A`, then `B` 0.1 seconds later) with Symfony Process and prints their output by time. The cache store is `database` (the `cache_locks` table) on SQLite. For the demo, SQLite runs with WAL mode and a busy timeout so both processes can write.

## The bug: two workers, one payout, two transfers

```text
1) No lock: check status, call bank API (1s), mark paid
 [ 0.32s] A: payout #1 is 'pending', calling the bank API
 [ 0.44s] B: payout #1 is 'pending', calling the bank API
 [ 1.32s] A: TRANSFER SENT for payout #1, marked paid
 [ 1.44s] B: TRANSFER SENT for payout #1, marked paid
 => transfers recorded for payout #1: 2 (DOUBLE PAYOUT)
```

B read the status 0.12 seconds after A, while A was still waiting for the bank. Both saw `pending`, both paid. The status check only works when nothing else runs between the read and the write, and with queue workers, cron and web requests running side by side, that is not something you can count on.

## Fix: Cache::lock()->get()

```php
use Illuminate\Support\Facades\Cache;

$lock = Cache::lock("payout:{$payout->id}", 10);

if (! $lock->get()) {
    return; // someone else is working on this payout
}

try {
    // re-read the status, call the bank, mark paid
} finally {
    $lock->release();
}
```

```text
2) Cache::lock('payout:1', 10)->get() on the database store
 [ 0.29s] A: got lock payout:1 (store=database, ttl=10s)
 [ 0.29s] A: payout #1 is 'pending', calling the bank API
 [ 0.40s] B: Cache::lock('payout:1')->get() returned false, SKIPPED
 [ 1.30s] A: TRANSFER SENT for payout #1, marked paid
 [ 1.30s] A: release() returned true
 => transfers recorded for payout #1: 1 (OK)
```

`get()` does not wait: it returns `true` if this process now holds the lock and `false` if another owner holds it. The `10` is how many seconds the lock lives if it is never released. The docs also show a closure form, `Cache::lock('foo', 10)->get(function () { ... })`, which releases the lock for you when the closure ends (in the source, inside a `finally`).

Lock the thing being changed, not the code path: `payout:1`, `invoice:42:pdf`, `user:7:wallet`. One global lock name makes every payout wait for every other payout.

## The store matters: file is one server, array is one process

The docs list the drivers that support atomic locks (`memcached`, `redis`, `dynamodb`, `database`, `file`, `array`) and add: "all servers must be communicating with the same central cache server". The demo ran the same two workers on the other two stores:

```text
3) Same with the file store (one server only)
 [ 0.29s] A: got lock payout:1 (store=file, ttl=10s)
 [ 0.30s] A: payout #1 is 'pending', calling the bank API
 [ 0.39s] B: Cache::lock('payout:1')->get() returned false, SKIPPED
 ...
 => transfers recorded for payout #1: 1 (OK)

4) Same with the array store (memory of each process)
 [ 0.31s] A: got lock payout:1 (store=array, ttl=10s)
 [ 0.32s] A: payout #1 is 'pending', calling the bank API
 [ 0.42s] B: got lock payout:1 (store=array, ttl=10s)
 [ 0.43s] B: payout #1 is 'pending', calling the bank API
 [ 1.32s] A: TRANSFER SENT for payout #1, marked paid
 [ 1.32s] A: release() returned true
 [ 1.43s] B: TRANSFER SENT for payout #1, marked paid
 [ 1.43s] B: release() returned true
 => transfers recorded for payout #1: 2 (DOUBLE PAYOUT)
```

The file store worked because both processes were on the same machine and used the same cache folder (its `add()` takes an exclusive file lock). On two servers, each has its own folder, so it would not protect you. The array store keeps locks in the PHP process's memory, so each process got its "lock" and both paid. Use `array` for tests only. Use `redis`, `memcached`, `dynamodb` or `database` when more than one server or container runs your workers.

## Mistake 1: checking the status before taking the lock

`block()` waits for the lock instead of giving up:

```text
5) block(5) but status checked BEFORE taking the lock
 [ 0.30s] A: checked status BEFORE the lock: 'pending'
 [ 0.30s] A: got lock payout:1 via block()
 [ 0.30s] A: sending money for payout #1 (no status re-check)
 [ 0.40s] B: checked status BEFORE the lock: 'pending'
 [ 1.30s] A: TRANSFER SENT for payout #1, marked paid
 [ 1.31s] A: release() returned true
 [ 1.41s] B: got lock payout:1 via block()
 [ 1.41s] B: sending money for payout #1 (no status re-check)
 [ 2.41s] B: TRANSFER SENT for payout #1, marked paid
 [ 2.41s] B: release() returned true
 => transfers recorded for payout #1: 2 (DOUBLE PAYOUT)
```

The lock worked: B waited until A released it. But B had already decided to pay, using a status it read before it waited. A lock only makes the steps inside it run one at a time. The read has to be inside:

```php
Cache::lock("payout:{$id}", 10)->block(5, function () use ($id, $bank) {
    $payout = DB::table('payouts')->find($id);   // read INSIDE the lock

    if ($payout->status !== 'pending') {
        return;
    }

    $bank->transfer($payout);
    DB::table('payouts')->where('id', $id)->update(['status' => 'paid']);
});
```

```text
6) block(5) with the status check INSIDE the lock
 [ 0.30s] A: got lock payout:1 via block() (ttl=10s)
 [ 0.30s] A: payout #1 is 'pending', calling the bank API
 [ 1.30s] A: TRANSFER SENT for payout #1, marked paid
 [ 1.30s] A: release() returned true
 [ 1.40s] B: got lock payout:1 via block() (ttl=10s)
 [ 1.40s] B: payout #1 is already 'paid', nothing to do
 [ 1.40s] B: release() returned true
 => transfers recorded for payout #1: 1 (OK)
```

The same goes for Eloquent: if you loaded `$payout` before the lock, call `$payout->refresh()` (the model method) inside it.

If the lock is still taken after the wait, `block()` throws `Illuminate\Contracts\Cache\LockTimeoutException`. Catch it and retry later (for a job, `$this->release(10)`), or let it fail:

```text
8) block(1) while A holds the lock for 3s
 [ 0.31s] A: got lock payout:1 via block() (ttl=10s)
 [ 0.31s] A: payout #1 is 'pending', calling the bank API
 [ 1.14s] B: block(1) threw LockTimeoutException, SKIPPED
 [ 3.31s] A: TRANSFER SENT for payout #1, marked paid
 [ 3.31s] A: release() returned true
 => transfers recorded for payout #1: 1 (OK)
```

B gave up before its full 1 second wait was over. In the source, `block()` retries every 250 ms by default and stops once one more sleep would go past the limit.

## Mistake 2: a lock TTL shorter than the work

The TTL is a safety net for a process that dies while holding the lock. If the work runs longer than the TTL, the lock expires in the middle of it:

```text
7) Lock TTL (2s) shorter than the work (4s), B uses block(10), check inside the lock
 [ 0.29s] A: got lock payout:1 via block() (ttl=2s)
 [ 0.29s] A: payout #1 is 'pending', calling the bank API
 [ 1.90s] B: got lock payout:1 via block() (ttl=2s)
 [ 1.90s] B: payout #1 is 'pending', calling the bank API
 [ 4.29s] A: TRANSFER SENT for payout #1, marked paid
 [ 4.30s] A: release() returned false
 [ 5.91s] B: TRANSFER SENT for payout #1, marked paid
 [ 5.91s] B: release() returned true
 => transfers recorded for payout #1: 2 (DOUBLE PAYOUT)
```

Even with the check inside the lock, B took the expired lock, still saw `pending` (A had not finished), and paid again. B got in after 1.6 seconds, not 2: the database store stores the expiry as a whole Unix second (`currentTime() + seconds`), so a short TTL can end almost a second early. A's `release()` returned `false`, because the lock row now belonged to B and `release()` only deletes a lock owned by the caller. **If `release()` returns `false`, your lock expired while you were working.** That is worth a log line.

Either set the TTL well above the slowest run, including timeouts on the external call, or keep a short TTL and extend it as you go with `refresh()`, as the docs show for long-running work:

```php
$lock = Cache::lock("payout:{$id}", 2);
$lock->block(10);

try {
    foreach ($steps as $step) {
        $step->run();
        $lock->refresh(); // back to 2 seconds from now; false if we no longer own it
    }
} finally {
    $lock->release();
}
```

```text
7b) Same TTL (2s) and work (4s), but A calls refresh() after every 1s step
 [ 0.32s] A: got lock payout:1 via block() (ttl=2s), work in 1s steps with refresh()
 [ 0.32s] A: payout #1 is 'pending', calling the bank API
 [ 1.32s] A: step 1 done, refresh() returned true
 [ 2.32s] A: step 2 done, refresh() returned true
 [ 3.32s] A: step 3 done, refresh() returned true
 [ 4.32s] A: step 4 done, refresh() returned true
 [ 4.33s] A: TRANSFER SENT for payout #1, marked paid
 [ 4.33s] A: release() returned true
 [ 4.41s] B: got lock payout:1 via block() (ttl=2s)
 [ 4.41s] B: payout #1 is already 'paid', nothing to do
 [ 4.41s] B: release() returned true
 => transfers recorded for payout #1: 1 (OK)
```

## Owners: release(), restoreLock() and forceRelease()

Every lock has a random owner token. Only that owner can release it:

```text
9) Owners: release() from another lock instance, restoreLock(), forceRelease()
 $a->get(): true, owner oWJzQYgXlTES06iT
 Cache::lock('payout:1')->release() (new random owner): false
 still locked? true
 Cache::restoreLock('payout:1', $a->owner())->release(): true
 still locked? false
 [ 0.01s] C: acquired lock payout:1 and exiting WITHOUT release; owner=EsXtcg4iEm4cNvNW
 in this process, Cache::lock('payout:1', 60)->get(): false
 Cache::restoreLock('payout:1', <owner from C>)->isOwnedByCurrentProcess(): true
 Cache::restoreLock('payout:1', <owner from C>)->release(): true
 locked again by someone; Cache::lock('payout:1')->forceRelease(), then locked? false
```

So `Cache::lock('payout:1')->release()` in some cleanup code does nothing: it is a new lock object with a new owner. To take a lock in a web request and release it at the end of a queued job, pass `$lock->owner()` to the job and call `Cache::restoreLock('payout:1', $this->owner)->release()` there, as in the docs (process C above). `forceRelease()` ignores the owner. Keep it for an admin "unstick" command, not normal code.

## One job on the queue: ShouldBeUnique

When the rule is "never more than one of this job waiting or running", you do not need to write the lock yourself:

```php
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\UniqueFor;

#[UniqueFor(3600)]
class RecalculateReport implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public function __construct(public int $reportId) {}

    public function uniqueId(): string
    {
        return (string) $this->reportId;
    }
}
```

```text
10) ShouldBeUnique job (uniqueId = report id, uniqueFor 3600), database queue
 dispatched report 7 three times + report 8 once; jobs waiting: 2
 unique lock rows: 2
 after queue:work --stop-when-empty: jobs waiting 0, handled 2, unique lock rows 0
 dispatch report 7 again after it ran: jobs waiting 1
```

Four dispatches, two jobs: the second and third dispatch of report 7 were dropped because a lock named after the job and its `uniqueId` was already held. After the worker ran them, the locks were gone and report 7 could be queued again. The docs say the lock is released when the job completes or fails all its retries, `uniqueFor` (here `#[UniqueFor(3600)]`) releases it after that many seconds if the job never runs, and `ShouldBeUniqueUntilProcessing` releases it just before the job starts. It uses the same cache locks, so the same store rule applies.

`ShouldBeUnique` stops duplicate *dispatches*. It does not make the job safe to run twice. A retry after a timeout is the same job running again. Keep the status check (or an [idempotency key](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints)) inside the job too.

## What to use

| Situation | Use |
| --- | --- |
| Skip if someone else is already doing it | `Cache::lock($key, $ttl)->get()` |
| Wait a little, then do it (or not) | `->block($seconds)` + re-check inside, catch `LockTimeoutException` |
| Long work | TTL above the slowest run, or a short TTL + `refresh()` |
| Lock in a request, release in a job | pass `$lock->owner()`, then `Cache::restoreLock($key, $owner)->release()` |
| Only one copy of a job queued | `ShouldBeUnique` + `uniqueId()` + `#[UniqueFor]` |
| Same request sent twice | [Idempotency key](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) with a unique index |
| Duplicate rows from a race | [Unique index + upsert()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index) |

## Checklist

- [ ] Find check-then-act code on money, stock, emails and webhooks: `if (status === 'pending') { ... }` in jobs, commands and controllers
- [ ] Lock name includes the record id (`payout:{$id}`), not one global name
- [ ] The status is read (or the model refreshed) **inside** the lock
- [ ] Production cache store is shared by every server: `redis`, `memcached`, `dynamodb` or `database`, not `file` on several servers and never `array`
- [ ] Lock TTL is longer than the slowest run, or the work calls `refresh()`
- [ ] A `false` from `release()` is logged (it means the lock expired during the work)
- [ ] `block()` callers handle `LockTimeoutException`
- [ ] Jobs that must not pile up implement `ShouldBeUnique` with a `uniqueId()`, and are still safe to run twice

**Where it applies in real work:** payouts and refunds, wallet top-ups, stock reservation, coupon redemption, invoice and PDF generation, "sync this customer" jobs that a webhook and a cron both start, and admin buttons that people double-click. If you'd like a review of a Laravel app's queues, locks and payment flows, see [PHP Hub services](/services). Related: [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) and [Laravel upsert() vs updateOrCreate()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index).

## Sources

- Laravel 13.x docs: [Cache, Atomic Locks](https://laravel.com/docs/13.x/cache#atomic-locks) (supported drivers and the central cache server warning, `get`, `block`, `LockTimeoutException`, Managing Locks Across Processes with `owner` / `restoreLock` / `forceRelease`, Refreshing Locks)
- Laravel 13.x docs: [Queues, Unique Jobs](https://laravel.com/docs/13.x/queues#unique-jobs) (`ShouldBeUnique`, `uniqueId`, `UniqueFor`, `ShouldBeUniqueUntilProcessing`, Unique Job Locks)
- laravel/framework 13.45.0 source: `Illuminate/Cache/Lock.php` (`get`, `block`, 250 ms sleep, `isOwnedByCurrentProcess`), `Illuminate/Cache/DatabaseLock.php` (`acquire`, `refresh`, owner-checked `release`, `forceRelease`), `Illuminate/Support/InteractsWithTime.php` (`currentTime` in whole seconds), `Illuminate/Cache/FileStore.php` (`add` with an exclusive file lock), `Illuminate/Cache/ArrayStore.php` (`lock`), `Illuminate/Bus/UniqueLock.php` (`acquire`, `release`, `getKey`)
