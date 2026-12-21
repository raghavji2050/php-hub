---
categories: [PHP, Laravel]
title: "Laravel Queue Workers After a Deploy: Stale Code, queue:restart, queue:listen and Worker Restarts"
seoTitle: "Laravel Queue Workers and Deployment: Why queue:work Runs Old Code After a Deploy, queue:restart, queue:listen, --max-jobs, --max-time and Maintenance Mode (Real Worker Logs)"
date: 2026-12-21
description: "Laravel queue:work workers are long-lived processes, so they keep running the code they booted with. Real Laravel 13.45 worker logs show a worker running old code after the job file changed, queue:restart finishing the current job before exiting, queue:listen picking up new code, --max-jobs and --max-time exits, and maintenance mode pausing workers."
summary: "A queue:work worker boots the application once and keeps it in memory, so code you deploy afterwards is not picked up until the worker restarts. In a Laravel 13.45 demo with a real queue:work process, a job file was changed from v1 to v2 while the worker ran, and the next job still ran v1. After queue:restart, the worker finished the job it was running, printed 'Worker STOPPED Received restart signal' and exited, leaving the next job in the queue until a new worker started, which then ran v2. queue:listen ran each job in a new PHP process and picked up v2 without a restart. --max-jobs=3 stopped the worker after 3 jobs, --max-time=3 stopped it after about 3 seconds, and php artisan down paused job processing until php artisan up, unless the worker was started with --force."
tags: ["php", "laravel", "queues", "queue-workers", "deployment", "queue-restart"]
hero: "posts/laravel-queue-workers-deployment-queue-restart-hero.webp"
heroAlt: "A long glowing teal conveyor carries small rounded job tiles from left to right on a dark background; near the middle a circular restart arrow glows amber above the belt, the tiles before it are teal and the tiles after it are brighter cyan"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues docs (Running the Queue Worker, Queue Workers and Deployment, Supervisor Configuration) and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database queue driver in a separate SQLite file, database cache store, SQLite 3.45.2) run on 21 Dec 2026 at about 5:55 PM IST. Each scenario starts a real `php artisan queue:work external --sleep=0.2 --tries=1` process (or `queue:listen`) and dispatches small jobs to it.*

Quick answer:

- **`queue:work` workers are long-lived processes.** They boot the application once and keep it in memory, so **they do not notice code changes** made after they started.
- **Run `php artisan queue:restart` during every deploy.** Each worker finishes the job it is running, then exits. A process monitor such as Supervisor starts a new worker, which boots the new code.
- **`queue:restart` does not start anything.** If nothing restarts the worker process, the queue stops being processed.
- **The restart signal is stored in the cache**, so the cache store must be configured and shared by the workers.
- **`queue:listen` runs a new PHP process for each job**, so it picks up new code without a restart, but the docs note it is significantly less efficient than `queue:work`.
- **`--max-jobs` and `--max-time`** make workers exit after a number of jobs or seconds, so a process monitor restarts them and releases memory they accumulated.
- **In maintenance mode (`php artisan down`), workers stop processing jobs** until `php artisan up`, unless the worker was started with `--force`.

This continues the queue series: [queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [job middleware](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping), [job batching](/lessons/2026-12-19-laravel-job-batching-bus-batch-allowfailures-callbacks-cancellation) and [job chaining](/lessons/2026-12-20-laravel-job-chaining-bus-chain-catch-delete-fail-retry). Those lessons are about what jobs do; this one is about the worker process that runs them.

## The setup

The example job has a constant that stands for "the code that is deployed". Changing `'v1'` to `'v2'` in the file simulates a deploy. The job also counts how many jobs the current process has run, using a static property, to show which jobs shared one process.

```php
// app/Jobs/VersionedJob.php
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\DB;

class VersionedJob implements ShouldQueue
{
    use Queueable;

    // Change this string in the file to simulate a deploy.
    public const CODE_VERSION = 'v1';

    // Static state lives for the life of the worker process.
    public static int $jobsInThisProcess = 0;

    public function __construct(
        public string $label,
        public float $seconds = 0.3,
    ) {}

    public function handle(): void
    {
        self::$jobsInThisProcess++;
        usleep((int) ($this->seconds * 1_000_000));
        DB::table('job_events')->insert([
            't' => microtime(true),
            'job' => 'VersionedJob '.$this->label,
            'event' => sprintf('ran code %s | worker pid %d | job #%d in this process',
                self::CODE_VERSION, getmypid(), self::$jobsInThisProcess),
            'attempt' => $this->attempts(),
        ]);
    }
}
```

Each job records the code version it ran, the process ID of the worker, and its position inside that process.

## 1) A running queue:work worker keeps the old code

A worker was started, job A ran, then the job file was changed from `v1` to `v2`, and job B was dispatched:

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1
 [+ 1.4s] -- edited app/Jobs/VersionedJob.php: CODE_VERSION 'v1' -> 'v2' (simulated deploy)
 [+ 2.1s] -- worker running: yes
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 304.45ms DONE
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 302.30ms DONE
 worker| Worker STOPPED Interrupted
 worker| (process exited, exit code 0)
 [+ 1.0s] VersionedJob A ran code v1 | worker pid 353379 | job #1 in this process
 [+ 1.7s] VersionedJob B ran code v1 | worker pid 353379 | job #2 in this process
 jobs still in queue: 0
 [+ 2.3s] -- a fresh artisan process reads the file now: v2
```

Job B ran **`v1`**, even though the file on disk said `v2`. A new artisan process started afterwards read `v2`, so the file really had changed. Both jobs ran in the same process (pid 353379), which had loaded the class before the edit. This is the deploy bug to watch for: the web requests use the new code, but queued jobs quietly keep using the old code, including old bug fixes.

The docs put it this way: "queue workers are long-lived processes and store the booted application state in memory. As a result, they will not notice changes in your code base after they have been started." They also note that static state is not reset between jobs, which the "job #2 in this process" counter shows.

## 2) queue:restart lets the current job finish, then the worker exits

Job A takes 2 seconds. `queue:restart` was run while A was running, and job B was queued after it:

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1
 [+ 1.5s] -- job A is running (it takes 2s)
 $ php artisan queue:restart
 [+ 1.5s] -- INFO Broadcasting queue restart signal.
 [+ 2.8s] -- worker exited after queue:restart: yes
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 2s DONE
 worker| Worker STOPPED Received restart signal
 worker| (process exited, exit code 0)
 [+ 2.7s] VersionedJob A ran code v1 | worker pid 353436 | job #1 in this process
 jobs still in queue: 1
 [+ 3.8s] -- edited app/Jobs/VersionedJob.php: CODE_VERSION 'v1' -> 'v2' (simulated deploy) before the new worker starts
 $ php artisan queue:work external --sleep=0.2 --tries=1
 [+ 4.8s] -- started a new worker (what Supervisor does automatically)
 worker2| App\Jobs\VersionedJob .. RUNNING
 worker2| App\Jobs\VersionedJob .. 304.51ms DONE
 worker2| Worker STOPPED Interrupted
 worker2| (process exited, exit code 0)
 [+ 2.7s] VersionedJob A ran code v1 | worker pid 353436 | job #1 in this process
 [+ 4.4s] VersionedJob B ran code v2 | worker pid 353484 | job #1 in this process
 jobs still in queue: 0
```

- Job A **finished** (2s DONE) before the worker stopped with `Worker STOPPED Received restart signal`. The restart is graceful: the current job is not cut off.
- Job B **stayed in the queue** after the worker exited. `queue:restart` only tells workers to exit. It does not start a new one.
- A new worker, started the way Supervisor would start it, ran B with the **`v2`** code in a new process (pid 353484).

In the framework source, `queue:restart` stores the current time in the cache under `illuminate:queue:restart`. The worker remembers the value it saw when it started and exits after a job when the value changes. The docs say: "The queue uses the cache to store restart signals, so you should verify that a cache driver is properly configured for your application before using this feature."

## 3) queue:listen picks up new code without a restart

```text
 $ php artisan queue:listen external --sleep=0.2 --tries=1
 [+ 1.8s] -- edited app/Jobs/VersionedJob.php: CODE_VERSION 'v1' -> 'v2' (simulated deploy)
 listener| App\Jobs\VersionedJob .. RUNNING
 listener| App\Jobs\VersionedJob .. 304.29ms DONE
 listener| App\Jobs\VersionedJob .. RUNNING
 listener| App\Jobs\VersionedJob .. 305.49ms DONE
 listener| (process exited, exit code 143)
 [+ 1.5s] VersionedJob A ran code v1 | worker pid 354253 | job #1 in this process
 [+ 2.2s] VersionedJob B ran code v2 | worker pid 355086 | job #1 in this process
 jobs still in queue: 0
```

With `queue:listen`, job B ran **`v2`**. The two jobs ran in different processes (pid 354253 and pid 355086), and each was "job #1 in this process", because the listener starts a fresh PHP process for each job. The docs say that with `queue:listen` "you don't have to manually restart the worker when you want to reload your updated code or reset the application state; however, this command is significantly less efficient than the queue:work command".

## 4) --max-jobs=3 stops the worker after 3 jobs

Five jobs were queued, and the worker was started with `--max-jobs=3`:

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1 --max-jobs=3
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 303.78ms DONE
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 304.10ms DONE
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 301.97ms DONE
 worker| Worker STOPPED Maximum jobs exceeded
 worker| (process exited, exit code 0)
 [+ 0.6s] VersionedJob A ran code v1 | worker pid 355187 | job #1 in this process
 [+ 0.9s] VersionedJob B ran code v1 | worker pid 355187 | job #2 in this process
 [+ 1.2s] VersionedJob C ran code v1 | worker pid 355187 | job #3 in this process
 jobs still in queue: 2
```

The worker processed A, B and C, printed `Worker STOPPED Maximum jobs exceeded` and exited with code 0. D and E stayed in the queue. The docs describe `--max-jobs` as useful "when combined with Supervisor so that your workers are automatically restarted after processing a given number of jobs, releasing any memory they may have accumulated". Without a process monitor, the remaining jobs wait.

## 5) --max-time=3 stops the worker after about 3 seconds

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1 --max-time=3
 [+ 3.4s] -- worker exited: yes (3.4s after it was started, including boot)
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 304.75ms DONE
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 302.72ms DONE
 worker| Worker STOPPED Maximum run time exceeded
 worker| (process exited, exit code 0)
 [+ 1.0s] VersionedJob A ran code v1 | worker pid 355249 | job #1 in this process
 [+ 1.7s] VersionedJob B ran code v1 | worker pid 355249 | job #2 in this process
 jobs still in queue: 1
```

The worker processed A and B, then exited with `Worker STOPPED Maximum run time exceeded`. Job C was dispatched after the exit and stayed in the queue. The worker checks the time limit after finishing a job, so a job that is already running is not cut off by `--max-time`. The Supervisor example in the docs uses `--max-time=3600`, so each worker exits after an hour and is restarted.

## 6) Maintenance mode pauses workers

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1
 [+ 0.7s] -- php artisan down: INFO Application is now in maintenance mode.
 [+ 3.7s] -- after 3s in maintenance mode, jobs processed: 0, jobs in queue: 1
 [+ 3.7s] -- php artisan up: INFO Application is now live.
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 303.93ms DONE
 worker| Worker STOPPED Interrupted
 worker| (process exited, exit code 0)
 [+ 4.0s] VersionedJob A ran code v1 | worker pid 355287 | job #1 in this process
 jobs still in queue: 0
```

While the app was down, the worker kept running but processed nothing: after 3 seconds, 0 jobs were processed and job A was still queued. After `php artisan up`, the same worker processed A.

## 7) --force processes jobs during maintenance mode

```text
 $ php artisan queue:work external --sleep=0.2 --tries=1 --force
 [+ 0.7s] -- php artisan down: INFO Application is now in maintenance mode.
 worker| App\Jobs\VersionedJob .. RUNNING
 worker| App\Jobs\VersionedJob .. 304.29ms DONE
 worker| Worker STOPPED Interrupted
 worker| (process exited, exit code 0)
 [+ 1.1s] VersionedJob A ran code v1 | worker pid 355739 | job #1 in this process
 jobs still in queue: 0
```

With `--force`, the job ran even though the application was in maintenance mode. This matches the docs: "To force your queue workers to process jobs even if maintenance mode is enabled, you may use --force option."

## Deploy checklist

- [ ] The deploy script runs `php artisan queue:restart` after the new code and dependencies are in place
- [ ] A process monitor (Supervisor, systemd, or a managed platform) restarts workers when they exit
- [ ] The cache store used for the restart signal is configured and shared by every worker
- [ ] Workers use `--max-time` or `--max-jobs` if long-running processes accumulate memory
- [ ] If a deploy uses `php artisan down`, queued jobs wait until `php artisan up`, unless workers run with `--force`
- [ ] Jobs avoid relying on static state from earlier jobs, because workers do not reset it between jobs

**Where it applies in real work:** bug fixes that "didn't work" because workers still run old code; deploys where queues silently stop because workers exited and nothing restarted them; memory growth in long-running workers; and maintenance windows where jobs pile up. If you'd like a review of a Laravel app's queue workers and deploy process, see [PHP Hub services](/services). Related: [Laravel queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [Laravel job middleware](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping) and [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit).

## Sources

- Laravel 13.x docs: [Running the Queue Worker](https://laravel.com/docs/13.x/queues#running-the-queue-worker) (long-lived processes, restart during deployment, `queue:listen` reloads code but is significantly less efficient), [Processing a Specified Number of Jobs](https://laravel.com/docs/13.x/queues#processing-a-specified-number-of-jobs) (`--max-jobs`), [Processing Jobs for a Given Number of Seconds](https://laravel.com/docs/13.x/queues#processing-jobs-for-a-given-number-of-seconds) (`--max-time`), [Maintenance Mode and Queues](https://laravel.com/docs/13.x/queues#maintenance-mode-queues) (`--force`)
- Laravel 13.x docs: [Queue Workers and Deployment](https://laravel.com/docs/13.x/queues#queue-workers-and-deployment) (`queue:restart` exits workers after their current job, process manager restarts them, restart signals stored in the cache), [Supervisor Configuration](https://laravel.com/docs/13.x/queues#supervisor-configuration) (workers stop for reasons such as `queue:restart`; a process monitor restarts them; example uses `--max-time=3600`)
- laravel/framework 13.45.0 source: `Illuminate/Queue/Console/RestartCommand.php` (stores the current time in the cache key `illuminate:queue:restart`), `Illuminate/Queue/Worker.php` (`stopIfNecessary` stops on a changed restart timestamp, exceeded memory, `--max-time` or `--max-jobs`; `daemonShouldRun` pauses while in maintenance mode unless `--force`)
