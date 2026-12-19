---
categories: [PHP, Laravel]
title: "Laravel Job Batching: Bus::batch, allowFailures, then/catch/finally and Cancelled Batches That Keep Running"
seoTitle: "Laravel Job Batching: Bus::batch, the job_batches Table, then/catch/finally Callbacks, allowFailures, queue:retry-batch, Cancellation and SkipIfBatchCancelled (Real Worker Logs)"
date: 2026-12-19
description: "Laravel job batches run a group of jobs and call then, catch or finally when they are done. Real Laravel 13.45 worker logs show that one failed job cancels the batch but the remaining jobs still run unless they check cancelled(), that then() can run for a cancelled batch, and how allowFailures, queue:retry-batch and queue:prune-batches behave."
summary: "Bus::batch() queues a group of jobs and tracks them in the job_batches table, so you can run code when the whole group is done. In a Laravel 13.45 demo with real queue:work processes, a batch of 4 import jobs ran then() and finally() after the last job. When one job failed, the batch was marked cancelled and catch() ran, but the next job still imported its chunk because nothing removed it from the queue; checking $this->batch()?->cancelled() or adding SkipIfBatchCancelled skipped it. With allowFailures(), two failed jobs did not cancel the batch, catch() ran only for the first failure, finally() ran and then() did not, until queue:retry-batch re-ran the failed jobs successfully. A batch cancelled by hand before any worker started still ran all 4 jobs, and then() ran even when the jobs skipped themselves."
tags: ["php", "laravel", "queues", "job-batching", "bus-batch"]
hero: "posts/laravel-job-batching-bus-batch-allowfailures-callbacks-cancellation-hero.webp"
heroAlt: "Four rows of glowing teal orbs move left to right along parallel lanes toward an amber ring on the right, with one orb in the second lane glowing red; a thin amber arc curves from the ring down to a small glowing platform below"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues docs (Job Batching) and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database queue driver in a separate SQLite file, `job_batches` in the default SQLite database, SQLite 3.45.2) run on 19 Dec 2026 at about 5:59 PM IST. Each scenario dispatches a batch and then starts one or two real `php artisan queue:work` processes.*

Quick answer:

- **`Bus::batch([...])->then(...)->catch(...)->finally(...)->dispatch()`** runs a group of jobs and stores their progress in the **`job_batches`** table. Every job class in the batch must use the **`Batchable`** trait.
- **`then()`** runs when every job in the batch has succeeded. **`catch()`** runs when the **first** job fails. **`finally()`** runs when every job has been processed once, whether it succeeded or failed.
- **By default, the first failed job cancels the batch.** The jobs still waiting in the queue are **not** removed. They still run unless each job checks `$this->batch()?->cancelled()` or uses the **`SkipIfBatchCancelled`** middleware.
- **`allowFailures()`** stops a failure from cancelling the batch, so the other jobs keep going. A closure passed to `allowFailures()` runs for **every** failed job, while `catch()` still runs only for the first.
- **Cancelling a batch does not stop jobs by itself**, and **`then()` can still run for a cancelled batch** if all of its jobs end up "successful" (a skipped job counts as successful). Check `$batch->cancelled()` inside `then()`.

This continues the queue series: [jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [atomic locks and ShouldBeUnique](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing), [queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs) and [job middleware](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping). Batches build on retries: a batched job is only recorded as failed once it has used up its tries.

## The setup

The example is a CSV import split into 4 chunks, jobs `A`, `B`, `C` and `D`. Each job takes about 0.3 seconds. A job created with `fail = true` throws a `RuntimeException`.

```php
// app/Jobs/ImportChunk.php
use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportChunk implements ShouldQueue
{
    use Queueable, Batchable;

    public function __construct(public string $label, public bool $fail = false) {}

    public function handle(): void
    {
        // import this chunk of the CSV
        if ($this->fail) {
            throw new RuntimeException("Chunk {$this->label} could not be imported");
        }
    }
}
```

Every scenario:

1. clears the queue, `failed_jobs`, `job_batches` and the event log,
2. dispatches the batch with `then()`, `catch()` and `finally()` callbacks that log the batch state,
3. starts one real `php artisan queue:work external --sleep=0.2` process (two at the same time in scenario 7),
4. stops the workers once the jobs table is empty and no job is still running, then prints what each job and callback did, as `+seconds` since dispatch.

The demo command stops the workers itself, which is why the worker output ends with `Worker STOPPED Interrupted`. The `worker|` lines are the worker's own output. `external` is the demo's name for a database queue stored in a separate SQLite file. The batch state is printed as `total`, `pending`, `failed`, `progress`, `cancelled` and `finished`, read from the `Batch` object.

The `job_batches` table is already part of the default `create_jobs_table` migration in the Laravel 13 skeleton used here. The docs also show `php artisan make:queue-batches-table` for apps that don't have it yet.

## 1) A batch where every job succeeds

```php
use App\Jobs\ImportChunk;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

$batch = Bus::batch([
    new ImportChunk('A'),
    new ImportChunk('B'),
    new ImportChunk('C'),
    new ImportChunk('D'),
])->name('import-ok')
  ->then(function (Batch $batch) {
      // all jobs completed successfully
  })->catch(function (Batch $batch, Throwable $e) {
      // first job failure detected
  })->finally(function (Batch $batch) {
      // the batch has finished executing
  })->dispatch();
```

```text
1) Batch of 4 ImportChunk jobs, all succeed, one worker
 dispatched batch a37f93b3-9c6b-43a5-b61f-07bd5f502d6e | right after dispatch: total=4 pending=4 failed=0 progress=0% cancelled=no finished=no
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 306.65ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 302.98ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 303.17ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 304.67ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunk A START
 [+ 0.6s] ImportChunk A IMPORTED
 [+ 0.6s] ImportChunk B START
 [+ 0.9s] ImportChunk B IMPORTED
 [+ 0.9s] ImportChunk C START
 [+ 1.2s] ImportChunk C IMPORTED
 [+ 1.2s] ImportChunk D START
 [+ 1.5s] ImportChunk D IMPORTED
 [+ 1.5s] batch "import-ok" then() total=4 pending=0 failed=0 progress=100% cancelled=no finished=yes
 [+ 1.5s] batch "import-ok" finally() total=4 pending=0 failed=0 progress=100% cancelled=no finished=yes
 => job_batches:
 "import-ok" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=NULL finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

- Right after `dispatch()`, the batch row exists with `pending=4`.
- After the last job is imported, `then()` runs and then `finally()`. `catch()` does not run.
- The `job_batches` row ends with `pending_jobs=0` and `finished_at` set.

The callbacks are serialized and run later by a queue worker, so the docs warn not to use `$this` inside them.

## 2) One job fails: the batch is cancelled, but the next job still runs

Same batch, but chunk `C` throws.

```text
2) Same batch, chunk C throws, no allowFailures, one worker
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 306.66ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 303.59ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 304.99ms FAIL
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 303.88ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunk A START
 [+ 0.6s] ImportChunk A IMPORTED
 [+ 0.6s] ImportChunk B START
 [+ 0.9s] ImportChunk B IMPORTED
 [+ 0.9s] ImportChunk C START
 [+ 1.2s] ImportChunk C THREW RuntimeException
 [+ 1.2s] batch "import-fail" catch() RuntimeException: Chunk C could not be imported | total=4 pending=2 failed=1 progress=50% cancelled=yes finished=yes
 [+ 1.2s] ImportChunk C failed() called
 [+ 1.2s] ImportChunk D START
 [+ 1.5s] ImportChunk D IMPORTED
 [+ 1.5s] batch "import-fail" finally() total=4 pending=1 failed=1 progress=75% cancelled=yes finished=yes
 => job_batches:
 "import-fail" total_jobs=4 pending_jobs=1 failed_jobs=1 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

- When `C` fails for good, Laravel marks the batch as cancelled (`cancelled=yes`), as the docs describe, and `catch()` runs with the exception.
- **`D` still starts and imports its chunk** at +1.2s, after the batch was cancelled. Cancelling only sets `cancelled_at` (and `finished_at`) on the batch row. It does not delete the jobs that are still queued.
- `then()` never runs. `finally()` runs after `D`, because by then every job has been processed once.
- `pending=2` inside `catch()`: a failed job is still counted as pending. Only a successful job lowers `pending_jobs`, which is why the row ends at `pending_jobs=1`. `progress()` is based on the same count, so it shows 75% even though all 4 jobs were processed.
- `finished=yes` inside `catch()`: cancelling a batch also sets `finished_at`, so `finished()` is true for a cancelled batch even while jobs are still waiting.

## 3) Checking cancelled() inside the job

The docs' batchable job checks the batch before doing its work:

```php
public function handle(): void
{
    if ($this->batch()?->cancelled()) {
        return;
    }

    // import this chunk of the CSV
}
```

```text
3) Same as 2, but each job returns early if $this->batch()?->cancelled()
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 306.56ms DONE
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 303.47ms DONE
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 305.33ms FAIL
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 2.69ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunkCheck A START
 [+ 0.6s] ImportChunkCheck A IMPORTED
 [+ 0.6s] ImportChunkCheck B START
 [+ 0.9s] ImportChunkCheck B IMPORTED
 [+ 0.9s] ImportChunkCheck C START
 [+ 1.2s] ImportChunkCheck C THREW RuntimeException
 [+ 1.2s] batch "import-fail-check" catch() RuntimeException: Chunk C could not be imported | total=4 pending=2 failed=1 progress=50% cancelled=yes finished=yes
 [+ 1.2s] ImportChunkCheck C failed() called
 [+ 1.2s] ImportChunkCheck D SKIPPED (batch cancelled)
 [+ 1.2s] batch "import-fail-check" finally() total=4 pending=1 failed=1 progress=75% cancelled=yes finished=yes
 => job_batches:
 "import-fail-check" total_jobs=4 pending_jobs=1 failed_jobs=1 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

`D` is picked up, sees the cancelled batch and returns without importing. The worker still reports it as `DONE` (in 2.69ms), because returning early is a normal, successful run.

The check uses `?->` because `$this->batch()` returns `null` when the same job class is dispatched outside a batch.

## 4) SkipIfBatchCancelled middleware

Instead of the check in `handle()`, the docs offer the `SkipIfBatchCancelled` middleware:

```php
use Illuminate\Queue\Middleware\SkipIfBatchCancelled;

public function middleware(): array
{
    return [new SkipIfBatchCancelled];
}
```

```text
4) Same as 2, but jobs use SkipIfBatchCancelled middleware
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunkSkipMw .. RUNNING
 worker| App\Jobs\ImportChunkSkipMw .. 310.95ms DONE
 worker| App\Jobs\ImportChunkSkipMw .. RUNNING
 worker| App\Jobs\ImportChunkSkipMw .. 306.55ms DONE
 worker| App\Jobs\ImportChunkSkipMw .. RUNNING
 worker| App\Jobs\ImportChunkSkipMw .. 309.30ms FAIL
 worker| App\Jobs\ImportChunkSkipMw .. RUNNING
 worker| App\Jobs\ImportChunkSkipMw .. 2.61ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.4s] ImportChunkSkipMw A START
 [+ 0.7s] ImportChunkSkipMw A IMPORTED
 [+ 0.7s] ImportChunkSkipMw B START
 [+ 1.0s] ImportChunkSkipMw B IMPORTED
 [+ 1.0s] ImportChunkSkipMw C START
 [+ 1.3s] ImportChunkSkipMw C THREW RuntimeException
 [+ 1.3s] batch "import-fail-skipmw" catch() RuntimeException: Chunk C could not be imported | total=4 pending=2 failed=1 progress=50% cancelled=yes finished=yes
 [+ 1.3s] ImportChunkSkipMw C failed() called
 [+ 1.3s] batch "import-fail-skipmw" finally() total=4 pending=1 failed=1 progress=75% cancelled=yes finished=yes
 => job_batches:
 "import-fail-skipmw" total_jobs=4 pending_jobs=1 failed_jobs=1 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 1 row(s)
```

`D` never logs `START`, so `handle()` did not run. The middleware skipped it, and the batch ends in the same state as scenario 3.

## 5) allowFailures(): keep going after a failure

With `allowFailures()`, a failed job does not cancel the batch:

```php
$batch = Bus::batch([...])
    ->allowFailures()
    ->then(function (Batch $batch) { /* all jobs completed successfully */ })
    ->finally(function (Batch $batch) { /* the batch has finished executing */ })
    ->dispatch();
```

Chunks `B` and `C` throw here.

```text
5) Chunks B and C throw, allowFailures(), one worker
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 310.44ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 307.29ms FAIL
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 306.95ms FAIL
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 306.95ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.4s] ImportChunk A START
 [+ 0.7s] ImportChunk A IMPORTED
 [+ 0.7s] ImportChunk B START
 [+ 1.0s] ImportChunk B THREW RuntimeException
 [+ 1.0s] batch "import-allow" catch() RuntimeException: Chunk B could not be imported | total=4 pending=3 failed=1 progress=25% cancelled=no finished=no
 [+ 1.0s] ImportChunk B failed() called
 [+ 1.0s] ImportChunk C START
 [+ 1.3s] ImportChunk C THREW RuntimeException
 [+ 1.3s] ImportChunk C failed() called
 [+ 1.3s] ImportChunk D START
 [+ 1.6s] ImportChunk D IMPORTED
 [+ 1.6s] batch "import-allow" finally() total=4 pending=2 failed=2 progress=50% cancelled=no finished=no
 => job_batches:
 "import-allow" total_jobs=4 pending_jobs=2 failed_jobs=2 cancelled_at=NULL finished_at=NULL
 => jobs table: 0 row(s); failed_jobs: 2 row(s)
```

- `B` fails, but the batch stays `cancelled=no`, and `C` and `D` still run.
- `catch()` runs once, for `B`. The docs say it "is only invoked for the first job that fails within the batch", and `C`'s failure does not trigger it again.
- `finally()` runs after `D`. `then()` does not run, because not every job succeeded.
- The batch is **not finished**: `finished_at=NULL`, with `pending_jobs=2` for the two failed jobs. It waits for those jobs to be retried.

## 5b) queue:retry-batch: then() runs after the failed jobs succeed

```text
5b) queue:retry-batch on the batch from 5 (failed chunks now succeed), then one worker
 (the import problem is fixed before retrying)
 $ php artisan queue:retry-batch a37f941a-1319-431f-80f7-cba8f4af42c4
 retry| INFO Pushing failed batch jobs back onto the queue.
 retry| 
 retry| INFO Pushing failed queue jobs of the batch [a37f941a-1319-431f-80f7-cba8f4af42c4] back onto the queue.
 retry| 
 retry| 7e9a4f60-4669-4e4e-9fc9-6dd3e6dde0df .. 3.84ms DONE
 retry| 3abd7e0b-6b71-4c86-bdfc-88c5d92d1c3d .. 2.41ms DONE
 right after retry: total=4 pending=2 failed=2 progress=50% cancelled=no finished=no
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 311.20ms DONE
 worker| App\Jobs\ImportChunk .. 308.83ms DONE
 worker| Worker STOPPED Interrupted
 [+ 2.7s] ImportChunk B START
 [+ 3.0s] ImportChunk B IMPORTED
 [+ 3.0s] ImportChunk C START
 [+ 3.3s] ImportChunk C IMPORTED
 [+ 3.3s] batch "import-allow" then() total=4 pending=0 failed=2 progress=100% cancelled=no finished=yes
 => job_batches:
 "import-allow" total_jobs=4 pending_jobs=0 failed_jobs=2 cancelled_at=NULL finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

In the demo, the import problem was fixed before the retry, so `B` and `C` succeed this time.

- `queue:retry-batch <batch id>` puts the batch's failed jobs back on the queue and removes them from `failed_jobs`.
- When the last retried job succeeds, `then()` runs, and the batch is finished.
- `failed_jobs=2` stays on the batch row: it counts the jobs that failed at some point, not the jobs that are still failed.
- `finally()` does not run a second time.

## 6) allowFailures with a closure: one call per failed job

```php
$batch = Bus::batch([...])
    ->allowFailures(function (Batch $batch, $exception) {
        // handle each individual job failure
    })->dispatch();
```

```text
6) Chunks B and C throw, allowFailures(closure), one worker
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 308.63ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 305.63ms FAIL
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 305.05ms FAIL
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 304.04ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunk A START
 [+ 0.6s] ImportChunk A IMPORTED
 [+ 0.6s] ImportChunk B START
 [+ 0.9s] ImportChunk B THREW RuntimeException
 [+ 0.9s] batch "import-allow-cb" allowFailures(cb) chunk failed: RuntimeException | total=4 pending=3 failed=1 progress=25% cancelled=no finished=no
 [+ 0.9s] batch "import-allow-cb" catch() RuntimeException: Chunk B could not be imported | total=4 pending=3 failed=1 progress=25% cancelled=no finished=no
 [+ 0.9s] ImportChunk B failed() called
 [+ 0.9s] ImportChunk C START
 [+ 1.2s] ImportChunk C THREW RuntimeException
 [+ 1.3s] batch "import-allow-cb" allowFailures(cb) chunk failed: RuntimeException | total=4 pending=3 failed=2 progress=25% cancelled=no finished=no
 [+ 1.2s] ImportChunk C failed() called
 [+ 1.3s] ImportChunk D START
 [+ 1.6s] ImportChunk D IMPORTED
 [+ 1.6s] batch "import-allow-cb" finally() total=4 pending=2 failed=2 progress=50% cancelled=no finished=no
 => job_batches:
 "import-allow-cb" total_jobs=4 pending_jobs=2 failed_jobs=2 cancelled_at=NULL finished_at=NULL
 => jobs table: 0 row(s); failed_jobs: 2 row(s)
```

The closure runs for `B` and again for `C`. `catch()` still runs only for `B`. If you need to record every failed chunk, use the `allowFailures()` closure (or each job's `failed()` method), not `catch()`.

In the framework source, an exception thrown inside a batch callback is caught and passed to `report()`, so a broken callback does not fail the job that triggered it.

## 7) Cancelling from inside a job, with two workers

```php
public function handle(): void
{
    if ($this->label === 'A') {
        $this->batch()->cancel();
    }

    // import this chunk
}
```

Four 1-second chunks, two workers started together. The jobs do not check `cancelled()`.

```text
7) 4 chunks of 1.0s, two workers; chunk A cancels its batch from inside handle()
 $ php artisan queue:work external --sleep=0.2 (x2, started together)
 worker A| App\Jobs\ImportChunkCancelInside .. RUNNING
 worker A| App\Jobs\ImportChunkCancelInside .. 1s DONE
 worker A| App\Jobs\ImportChunkCancelInside .. RUNNING
 worker A| App\Jobs\ImportChunkCancelInside .. 1s DONE
 worker A| Worker STOPPED Interrupted
 worker B| App\Jobs\ImportChunkCancelInside .. RUNNING
 worker B| App\Jobs\ImportChunkCancelInside .. 1s DONE
 worker B| App\Jobs\ImportChunkCancelInside .. RUNNING
 worker B| App\Jobs\ImportChunkCancelInside .. 1s DONE
 worker B| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunkCancelInside A START
 [+ 0.3s] ImportChunkCancelInside B START
 [+ 0.3s] ImportChunkCancelInside A called $this->batch()->cancel()
 [+ 1.3s] ImportChunkCancelInside A IMPORTED
 [+ 1.3s] ImportChunkCancelInside B IMPORTED
 [+ 1.4s] ImportChunkCancelInside C START
 [+ 1.4s] ImportChunkCancelInside D START
 [+ 2.4s] ImportChunkCancelInside C IMPORTED
 [+ 2.4s] ImportChunkCancelInside D IMPORTED
 [+ 2.4s] batch "import-cancel-inside" then() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 [+ 2.4s] batch "import-cancel-inside" finally() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 => job_batches:
 "import-cancel-inside" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

- `B` was already running on the other worker when `A` cancelled the batch, and it finished normally.
- `C` and `D` started at +1.4s, after the cancel, and imported their chunks too.
- Because every job succeeded, **`then()` ran for a cancelled batch** (`cancelled=yes`). If `then()` sends the "import complete" email, it would send it for a batch someone cancelled.

## 8) Cancelling before any worker starts

```php
Bus::findBatch($batch->id)->cancel();
```

```text
8) Batch dispatched, then cancelled from outside before any worker starts (jobs do not check cancelled())
 after Bus::findBatch($id)->cancel(): total=4 pending=4 failed=0 progress=0% cancelled=yes finished=yes
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 306.74ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 303.15ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 303.46ms DONE
 worker| App\Jobs\ImportChunk .. RUNNING
 worker| App\Jobs\ImportChunk .. 305.02ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunk A START
 [+ 0.6s] ImportChunk A IMPORTED
 [+ 0.6s] ImportChunk B START
 [+ 0.9s] ImportChunk B IMPORTED
 [+ 0.9s] ImportChunk C START
 [+ 1.2s] ImportChunk C IMPORTED
 [+ 1.2s] ImportChunk D START
 [+ 1.5s] ImportChunk D IMPORTED
 [+ 1.5s] batch "import-cancel-outside" then() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 [+ 1.5s] batch "import-cancel-outside" finally() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 => job_batches:
 "import-cancel-outside" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

The batch was cancelled before a single job ran, yet all 4 jobs imported their chunks and `then()` ran.

Now the same thing with jobs that check `cancelled()`:

```text
8b) Same as 8, but the jobs return early if $this->batch()?->cancelled()
 after Bus::findBatch($id)->cancel(): total=4 pending=4 failed=0 progress=0% cancelled=yes finished=yes
 $ php artisan queue:work external --sleep=0.2
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 5.96ms DONE
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 3.09ms DONE
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 3.08ms DONE
 worker| App\Jobs\ImportChunkCheck .. RUNNING
 worker| App\Jobs\ImportChunkCheck .. 5.78ms DONE
 worker| Worker STOPPED Interrupted
 [+ 0.3s] ImportChunkCheck A SKIPPED (batch cancelled)
 [+ 0.3s] ImportChunkCheck B SKIPPED (batch cancelled)
 [+ 0.3s] ImportChunkCheck C SKIPPED (batch cancelled)
 [+ 0.3s] ImportChunkCheck D SKIPPED (batch cancelled)
 [+ 0.3s] batch "import-cancel-outside-check" then() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 [+ 0.3s] batch "import-cancel-outside-check" finally() total=4 pending=0 failed=0 progress=100% cancelled=yes finished=yes
 => job_batches:
 "import-cancel-outside-check" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

All 4 jobs skip their work, which is what cancelling was meant to do. But `then()` **still runs**, with `progress=100%`: a job that returns early is recorded as successful. So guard the callback as well:

```php
->then(function (Batch $batch) {
    if ($batch->cancelled()) {
        return;
    }

    // send the "import complete" email
})
```

## 9) Forgetting the Batchable trait

```text
9) Batching a job class that does not use the Batchable trait
 RuntimeException: Attempted to batch job [App\Jobs\ImportChunkPlain], but it does not use the Batchable trait.
 => job_batches:
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

`Bus::batch()` throws straight away if a job class does not use `Batchable`, and no batch row is left behind.

## 10) Pruning old batches

The docs recommend scheduling `queue:prune-batches` daily, and say that by default it removes finished batches more than 24 hours old. In the demo, one finished batch and one cancelled batch were set to 3 days old:

```text
10) queue:prune-batches on old finished / cancelled rows
 rows set to 3 days old. before prune:
 => job_batches:
 "prune-finished" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=NULL finished_at=set
 "prune-cancelled" total_jobs=4 pending_jobs=0 failed_jobs=0 cancelled_at=set finished_at=set
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
 $ php artisan queue:prune-batches
 INFO 2 entries deleted.
 => job_batches:
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
 $ php artisan queue:prune-batches --cancelled=48
 INFO 0 entries deleted. 
 INFO 0 cancelled entries deleted.
 => job_batches:
 => jobs table: 0 row(s); failed_jobs: 0 row(s)
```

The default prune removed **both** rows, including the cancelled one, because cancelling also sets `finished_at` and the default prune deletes rows by `finished_at`. The `--cancelled` option had nothing left to delete.

## Batching or chaining?

- Use **`Bus::batch()`** when jobs can run in parallel (and in any order) and you want to know when the whole group is done.
- Use **`Bus::chain()`** when jobs must run one after another, and stop if one fails. A chain can have its own `catch()` callback.
- The two can be combined: a batch can contain chains, and a chain can contain batches (docs: [Chains and Batches](https://laravel.com/docs/13.x/queues#chains-and-batches)).

## Checklist

- [ ] Every job class in a batch uses the `Batchable` trait
- [ ] Each batched job checks `$this->batch()?->cancelled()` at the start, or uses `SkipIfBatchCancelled`
- [ ] `then()` checks `$batch->cancelled()` before doing "all done" work such as emails or follow-up jobs
- [ ] `catch()` is treated as "first failure only"; per-failure handling goes in `allowFailures(closure)` or the job's `failed()` method
- [ ] `allowFailures()` is used on purpose, knowing failed jobs stay pending until retried with `queue:retry-batch`
- [ ] Batch callbacks don't use `$this` (they are serialized and run later on a worker)
- [ ] `queue:prune-batches` is scheduled, so `job_batches` doesn't grow forever
- [ ] Progress displays account for failed jobs, which still count as pending

**Where it applies in real work:** CSV and spreadsheet imports split into chunks, bulk email or notification sends, report generation across many accounts, data migrations and backfills, and sync jobs for many records against an external API. If you'd like a review of a Laravel app's queues for jobs that keep running after a failure or cancellation, see [PHP Hub services](/services). Related: [Laravel job middleware](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping), [Laravel queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit) and [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints).

## Sources

- Laravel 13.x docs: [Job Batching](https://laravel.com/docs/13.x/queues#job-batching) (`job_batches` table, `make:queue-batches-table`), [Defining Batchable Jobs](https://laravel.com/docs/13.x/queues#defining-batchable-jobs) (`Batchable`, `cancelled()` check)
- Laravel 13.x docs: [Dispatching Batches](https://laravel.com/docs/13.x/queues#dispatching-batches) (`then`, `catch`, `finally`, callbacks serialized, don't use `$this`), [Naming Batches](https://laravel.com/docs/13.x/queues#naming-batches), [Chains and Batches](https://laravel.com/docs/13.x/queues#chains-and-batches), [Inspecting Batches](https://laravel.com/docs/13.x/queues#inspecting-batches) (`pendingJobs`, `failedJobs`, `progress()`, `finished()`, `cancelled()`)
- Laravel 13.x docs: [Cancelling Batches](https://laravel.com/docs/13.x/queues#cancelling-batches) (`cancel()`, `SkipIfBatchCancelled`), [Batch Failures](https://laravel.com/docs/13.x/queues#batch-failures) (`catch` only for the first failed job), [Allowing Failures](https://laravel.com/docs/13.x/queues#allowing-failures) (failure cancels the batch by default), [Retrying Failed Batch Jobs](https://laravel.com/docs/13.x/queues#retrying-failed-batch-jobs) (`queue:retry-batch`), [Pruning Batches](https://laravel.com/docs/13.x/queues#pruning-batches)
- Laravel 13.x docs: [Job Chaining](https://laravel.com/docs/13.x/queues#job-chaining), [Chain Failures](https://laravel.com/docs/13.x/queues#chain-failures)
- laravel/framework 13.45.0 source: `Illuminate/Bus/Batch.php` (`recordSuccessfulJob` runs `then` when `pendingJobs === 0` and `finally` when `allJobsHaveRanExactlyOnce()`, `recordFailedJob` cancels on the first failure unless `allowsFailures()`, failure callbacks, `cancel`, `progress`), `Illuminate/Bus/UpdatedBatchJobCounts.php` (`allJobsHaveRanExactlyOnce`), `Illuminate/Bus/DatabaseBatchRepository.php` (`decrementPendingJobs`, `incrementFailedJobs` leaves `pending_jobs` unchanged, `cancel` sets `cancelled_at` and `finished_at`, `prune`, `pruneCancelled`), `Illuminate/Bus/PendingBatch.php` (`allowFailures`, `dispatch`), `Illuminate/Queue/CallQueuedHandler.php` (`ensureSuccessfulBatchJobIsRecorded`, `ensureFailedBatchJobIsRecorded`), `Illuminate/Queue/Middleware/SkipIfBatchCancelled.php`, `Illuminate/Queue/Console/PruneBatchesCommand.php`, `Illuminate/Bus/PendingBatch.php` (`ensureJobIsBatchable`)
