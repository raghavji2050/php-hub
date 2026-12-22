---
categories: [PHP, Laravel]
title: "Laravel Scheduler Stuck Task: withoutOverlapping, onOneServer and the 24 Hour Lock"
seoTitle: "Laravel Scheduled Task Not Running: withoutOverlapping Stuck Mutex, schedule:clear-cache, cache:clear --locks and onOneServer"
date: 2026-12-22
description: "A killed Laravel scheduled task can leave its withoutOverlapping lock behind, and by default it lasts 24 hours. Real Laravel 13.45 output shows the skipped run, why plain cache:clear did not help, what schedule:clear-cache does, and how onOneServer differs."
summary: "withoutOverlapping stores a lock in the cache and releases it when the task finishes. In a Laravel 13.45 demo, killing the scheduler with SIGKILL left the lock behind, the next schedule:run reported no commands ready, and plain cache:clear did not remove it on the database store. schedule:clear-cache did. Pass a short expiry such as withoutOverlapping(10), sized above the longest real run."
tags: ["php", "laravel", "scheduler", "cron", "cache-locks", "deployment"]
hero: "posts/laravel-scheduler-stuck-mutex-hero.webp"
heroAlt: "A large amber padlock sits on a glowing teal circular clock dial on a dark background, with small rounded task tiles waiting in a row beside it"
---

*This lesson was drafted with AI assistance and reviewed against the Laravel 13.x Task Scheduling docs and the laravel/framework 13.45.0 source. The output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database cache store on SQLite) run on 22 Dec 2026. PHP binary paths are trimmed.*

**Quick answer**

- `withoutOverlapping()` takes a **cache lock** before the task runs and releases it when the task finishes.
- The lock **expires after 24 hours by default**. `withoutOverlapping(10)` makes it 10 minutes.
- If the process is killed with no chance to clean up, **the lock stays** and later runs are skipped.
- `php artisan schedule:clear-cache` removes scheduler locks. In our demo, plain `cache:clear` did **not**.
- `onOneServer()` solves a different problem: the same minute's run being started on several servers.

## The setup

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:send')
    ->everyMinute()
    ->withoutOverlapping();
```

`report:send` is a demo command that writes "start" to a log, sleeps, then writes "end". The usual cron entry runs `php artisan schedule:run` every minute; here we ran it by hand.

## Normal case: the second run is skipped

While an 8 second run was still going, we started `schedule:run` again:

```text
lock laravel-cache-framework/schedule-36c693... ttl_seconds 86397
-- second run:
 INFO  No scheduled commands are ready to run.
```

The TTL is about 24 hours. When the first run finished, the lock was gone. It was also released when the command exited with code 1.

## The failure: a killed process leaves the lock

We started a 30 second run and sent `SIGKILL` to the whole process group, which a process cannot catch:

```text
-- processes left:
0
-- locks after kill:
lock laravel-cache-framework/schedule-36c693... ttl_seconds 86396
-- next run:
 INFO  No scheduled commands are ready to run.
```

Nothing is running, yet the task is skipped. No exception is thrown, so the only symptom may be a report that stops arriving.

By contrast, when we sent `SIGTERM` to the process group, the lock was released. The framework source traps `SIGTERM`, `SIGINT` and `SIGQUIT` for foreground tasks when the `pcntl` extension is loaded. Do not count on that for hard kills or a server that loses power.

## cache:clear did not fix it

On the database cache store, locks live in a separate `cache_locks` table:

```text
$ php artisan cache:clear
 INFO  Application cache cleared successfully.
lock laravel-cache-framework/schedule-36c693... ttl_seconds 86395

$ php artisan schedule:clear-cache
 INFO  Deleting mutex for ['php' 'artisan' report:send].
```

After that, the next `schedule:run` ran the task. `php artisan cache:clear --locks` also cleared it in our demo, but it clears **every** lock in that store, including ones your application code is holding. Prefer `schedule:clear-cache`, and first check that the task really is not running: it removes the mutex for scheduled tasks whether or not they are still working. Other cache stores can behave differently with `cache:clear`.

## Set an expiry that matches the job

```php
Schedule::command('report:send')
    ->everyMinute()
    ->withoutOverlapping(10); // minutes
```

In the demo, the lock left after `SIGKILL` then had about 596 seconds left instead of 86396, so a stuck task recovers by itself.

Choose a value safely above your longest real run. If the lock expires while the task is still working, another run can start next to it. Keep the task itself safe to repeat, for example with [idempotency keys](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) or [atomic locks](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing) around the critical step.

## onOneServer is a different lock

With `->onOneServer()` and two `schedule:run` calls in the same minute:

```text
 Running ['artisan' report:send] .. DONE
 INFO  Skipping ['php' 'artisan' report:send] because the command already ran on another server.
lock laravel-cache-framework/schedule-36c693...1232 ttl_seconds 3599
```

The lock name ends with the hour and minute (`1232`), and the source gives it 3600 seconds. It stops a second server from starting the **same minute's** run. It does not stop next minute's run from overlapping a slow one, so long tasks may need both:

```php
Schedule::command('report:send')
    ->everyMinute()
    ->onOneServer()
    ->withoutOverlapping(10);
```

The docs require all servers to use the same central cache server, with the `database`, `memcached`, `dynamodb` or `redis` driver as the default cache. Without either guard, our two calls in the same minute both ran the task.

## A detail that matters during deploys

In 13.45.0 the default mutex name is a hash of the cron expression and the command line. If a deploy changes the frequency or an argument, the new definition uses a new lock name, so an old run that is still working no longer blocks it.

## Checklist

- [ ] Every `withoutOverlapping` has an expiry based on the task's real duration
- [ ] Deploys and restarts stop tasks gracefully rather than with `SIGKILL`
- [ ] Multi-server apps use `onOneServer` with one shared cache
- [ ] Important tasks have an alert when they **do not** finish on time
- [ ] The runbook says: check the process first, then run `schedule:clear-cache`

Related: [queue workers after a deploy](/lessons/2026-12-21-laravel-queue-workers-deployment-queue-restart-stale-code). If scheduled jobs on your Laravel app fail silently, [ask for a review](/services).

## Sources

- Laravel 13.x docs: [Preventing Task Overlaps](https://laravel.com/docs/13.x/scheduling#preventing-task-overlaps), [Running Tasks on One Server](https://laravel.com/docs/13.x/scheduling#running-tasks-on-one-server), [Running the Scheduler](https://laravel.com/docs/13.x/scheduling#running-the-scheduler)
- laravel/framework 13.45.0 source: `Illuminate/Console/Scheduling/Event.php`, `CacheEventMutex.php`, `CacheSchedulingMutex.php`, `ScheduleClearCacheCommand.php`, and `Illuminate/Cache/Console/ClearCommand.php`
