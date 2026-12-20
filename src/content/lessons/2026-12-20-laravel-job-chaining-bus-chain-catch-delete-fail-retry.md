---
categories: [PHP, Laravel]
title: "Laravel Job Chaining: Bus::chain, catch, delete() vs fail(), Retries and queue:retry"
seoTitle: "Laravel Job Chaining: Bus::chain, Chain catch() Callbacks, Why $this->delete() Keeps the Chain Going, $this->fail() and release(), prependToChain, appendToChain and Retrying a Failed Chain (Real Worker Logs)"
date: 2026-12-20
description: "Laravel job chains run queued jobs one after another and stop when one fails. Real Laravel 13.45 worker logs show that $this->delete() does not stop a chain, $this->fail() does, retries and release() pause the chain until the job succeeds, and queue:retry on the failed job continues the rest of the chain."
summary: "Bus::chain() runs a list of queued jobs in order and only pushes the first job; each job pushes the next one after it finishes successfully. In a Laravel 13.45 demo with a real queue:work process, a step that threw with tries = 1 stopped the chain, ran the chain's catch() callback and landed in failed_jobs with the remaining steps still attached. A step that threw once and then succeeded on its second attempt let the chain continue, and catch() did not run. $this->delete() inside a step did not stop the chain, while $this->fail() did. prependToChain() ran its job right after the current step, and appendToChain() ran its job at the end. After the cause was fixed, queue:retry on the failed step ran that step and then the remaining steps."
tags: ["php", "laravel", "queues", "job-chaining", "bus-chain"]
hero: "posts/laravel-job-chaining-bus-chain-catch-delete-fail-retry-hero.webp"
heroAlt: "A chain of six rounded links joined by short lines runs left to right on a dark background; the first two links glow teal, the third glows red with a small amber marker hanging below it, and the three links after it are dim grey"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues docs (Job Chaining) and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, database queue driver in a separate SQLite file, `failed_jobs` in the default SQLite database, SQLite 3.45.2) run on 20 Dec 2026 at about 6:00 PM IST. Each scenario dispatches a chain and then starts one real `php artisan queue:work external --sleep=0.2 --tries=1` process.*

Quick answer:

- **`Bus::chain([new A, new B, new C])->dispatch()`** runs queued jobs **in order**. Only the first job is pushed to the queue. Each job pushes the next one **after it finishes without failing or being released**.
- **If a job in the chain fails for good, the rest of the chain does not run.** The chain's **`catch()`** callback runs, and the failed job is stored in `failed_jobs` with the remaining jobs still serialized on it.
- **Retries don't break the chain.** If a job throws but succeeds on a later attempt, the next job runs afterwards, and `catch()` does not run.
- **`$this->delete()` does not stop a chain.** The next job still runs. To stop the chain from inside a job, use **`$this->fail()`**.
- **`queue:retry` on the failed job continues the chain** if that job then succeeds, because the remaining jobs are stored on the failed job.

This continues the queue series: [queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [job middleware](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping) and [job batching](/lessons/2026-12-19-laravel-job-batching-bus-batch-allowfailures-callbacks-cancellation). The batching lesson compares batches and chains in short; this one looks at chains in detail.

## The setup

The example is a small report pipeline. Each step is a `ChainStep` job that takes about 0.2 seconds. The `mode` decides what the step does.

```php
// app/Jobs/ChainStep.php
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ChainStep implements ShouldQueue
{
    use Queueable;

    public function __construct(
        public string $label,
        public string $mode = 'ok',   // ok | throw | throw-once | delete | fail | release-once | prepend | append
        public int $tries = 1,
    ) {}

    public function handle(): void
    {
        // logs START, does the work for $this->mode, logs DONE
    }

    public function failed(?\Throwable $e): void
    {
        // logs "failed() called"
    }
}
```

Each chain gets a `catch()` callback that logs the exception:

```php
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ChainStep('A'),
    new ChainStep('B'),
    new ChainStep('C'),
])->catch(function (\Throwable $e) {
    // A job within the chain has failed...
})->dispatch();
```

The log lines below are written by the jobs themselves, with the seconds since the scenario started.

## 1) A chain where every step succeeds

```php
Bus::chain([new ChainStep('A'), new ChainStep('B'), new ChainStep('C')])->dispatch();
```

```text
 queued right after dispatch: 1 (only the first job of the chain is pushed)
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B DONE (attempt 1)
 [+ 0.7s] ChainStep C START (attempt 1)
 [+ 0.9s] ChainStep C DONE (attempt 1)
 failed_jobs rows: 0
```

Right after `dispatch()`, only **one** job was in the queue. B was pushed when A finished, and C was pushed when B finished. The rest of the chain is carried along inside the current job (the `$chained` property on the `Queueable` trait), not stored as separate queue rows.

## 2) A step fails: the chain stops and catch() runs

```php
Bus::chain([
    new ChainStep('A'),
    new ChainStep('B', 'throw'),   // throws RuntimeException, tries = 1
    new ChainStep('C'),
    new ChainStep('D'),
])->catch(/* logs the exception */)->dispatch();
```

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B THREW RuntimeException (attempt 1)
 [+ 0.7s] chain "2" catch() RuntimeException: Step B failed
 [+ 0.7s] ChainStep B failed() called: RuntimeException (attempt 1)
 failed_jobs rows: 1
 uuid=f02fb464 job=ChainStep B chained jobs still attached=2 exception=RuntimeException: Step B failed
 jobs still in queue: 0
```

- A finished, B failed, and **C and D never ran**. Nothing was left in the queue.
- The chain's `catch()` ran, then B's own `failed()` method.
- The `failed_jobs` row for B still had **2 chained jobs attached** (C and D). They are not lost; they wait with the failed job. Scenario 8 uses this.

In the framework source, `CallQueuedHandler::call()` only dispatches the next job when the current job has **not failed and not been released**. The chain `catch()` callbacks are invoked from `CallQueuedHandler::failed()`, before the job's own `failed()` method.

## 3) A step throws, then succeeds on retry: the chain continues

```php
Bus::chain([
    new ChainStep('A'),
    new ChainStep('B', 'throw-once', tries: 2),   // throws on attempt 1, succeeds on attempt 2
    new ChainStep('C'),
])->catch(/* ... */)->dispatch();
```

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B THREW RuntimeException (attempt 1)
 [+ 0.7s] ChainStep B START (attempt 2)
 [+ 0.9s] ChainStep B DONE (attempt 2)
 [+ 0.9s] ChainStep C START (attempt 1)
 [+ 1.1s] ChainStep C DONE (attempt 1)
 failed_jobs rows: 0
```

B's first attempt threw, but B still had an attempt left, so it was released back to the queue. C was **not** pushed after the failed attempt. After B succeeded on attempt 2, C ran. The chain's `catch()` did not run, because B never failed for good.

The worker printed `FAIL` for B's first attempt. In Laravel 13.45 that word is also used for an attempt that threw and was released for another try (`released_after_exception`), so a `FAIL` line in the worker output does not always mean the job is in `failed_jobs`.

## 4) $this->delete() does not stop the chain

```php
public function handle(): void
{
    $this->delete();   // "stop here"? Not for a chain.
    return;
}
```

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B called $this->delete() and returned (attempt 1)
 [+ 0.7s] ChainStep C START (attempt 1)
 [+ 0.9s] ChainStep C DONE (attempt 1)
 failed_jobs rows: 0
```

B deleted itself and returned early, but **C still ran**. The docs say the same: "Deleting jobs using the `$this->delete()` method within the job will not prevent chained jobs from being processed. The chain will only stop executing if a job in the chain fails."

## 5) $this->fail() stops the chain

```php
public function handle(): void
{
    $this->fail(new \RuntimeException('Step B was failed manually'));
    return;
}
```

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.6s] ChainStep B START (attempt 1)
 [+ 0.8s] ChainStep B called $this->fail() (attempt 1)
 [+ 0.8s] chain "5" catch() RuntimeException: Step B was failed manually
 [+ 0.8s] ChainStep B failed() called: RuntimeException (attempt 1)
 failed_jobs rows: 1
 uuid=7ce95150 job=ChainStep B chained jobs still attached=1 exception=RuntimeException: Step B was failed manually
```

`$this->fail()` marks the job as failed, so C did not run, the chain's `catch()` ran and B went to `failed_jobs`. If a step decides that the rest of the pipeline should not run, `fail()` is the way to stop the chain, not `delete()`.

## 6) $this->release() pauses the chain until the step succeeds

```php
public function handle(): void
{
    if ($this->attempts() === 1) {
        $this->release(1);   // try again in 1 second
        return;
    }
    // ...
}
```

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B called $this->release(1) and returned (attempt 1)
 [+ 1.7s] ChainStep B START (attempt 2)
 [+ 1.9s] ChainStep B DONE (attempt 2)
 [+ 1.9s] ChainStep C START (attempt 1)
 [+ 2.1s] ChainStep C DONE (attempt 1)
 failed_jobs rows: 0
```

B released itself on attempt 1. C did not start until B came back about a second later and finished. A released job keeps its place in the chain: the next job waits for it.

This matters with job middleware. `WithoutOverlapping` and `RateLimited` release a job when they cannot let it run, so in a chain they delay the rest of the chain rather than skip the job. Those middleware also use up attempts, so give such jobs enough tries (see the [job middleware lesson](/lessons/2026-12-18-laravel-job-middleware-ratelimited-withoutoverlapping)).

## 7) prependToChain() and appendToChain()

```php
// Inside step B
$this->prependToChain(new ChainStep('B-prepended'));   // runs right after this job

// Inside step C
$this->appendToChain(new ChainStep('C-appended'));     // runs at the end of the chain
```

The chain was dispatched as A, B, C, D.

```text
 [+ 0.3s] ChainStep A START (attempt 1)
 [+ 0.5s] ChainStep A DONE (attempt 1)
 [+ 0.5s] ChainStep B START (attempt 1)
 [+ 0.7s] ChainStep B prependToChain(prepended step) (attempt 1)
 [+ 0.7s] ChainStep B DONE (attempt 1)
 [+ 0.7s] ChainStep B-prepended START (attempt 1)
 [+ 0.9s] ChainStep B-prepended DONE (attempt 1)
 [+ 0.9s] ChainStep C START (attempt 1)
 [+ 1.1s] ChainStep C appendToChain(appended step) (attempt 1)
 [+ 1.1s] ChainStep C DONE (attempt 1)
 [+ 1.2s] ChainStep D START (attempt 1)
 [+ 1.4s] ChainStep D DONE (attempt 1)
 [+ 1.4s] ChainStep C-appended START (attempt 1)
 [+ 1.6s] ChainStep C-appended DONE (attempt 1)
```

The order was **A, B, B-prepended, C, D, C-appended**. `prependToChain()` put the new job directly after B. `appendToChain()` put the new job after D, at the end.

## 8) queue:retry on the failed step continues the chain

First the same chain as scenario 2 failed at B. Then the cause of B's failure was fixed, and the failed job was retried:

```text
 [+ 0.6s] ChainStep B START (attempt 1)
 [+ 0.8s] ChainStep B THREW RuntimeException (attempt 1)
 [+ 0.8s] chain "8" catch() RuntimeException: Step B failed
 [+ 0.8s] ChainStep B failed() called: RuntimeException (attempt 1)
 failed_jobs rows: 1
 uuid=92f8790f job=ChainStep B chained jobs still attached=2
 (the cause of the failure in B is fixed before the retry)
 $ php artisan queue:retry 92f8790f..
 [+ 2.7s] ChainStep B START (attempt 1)
 [+ 2.9s] ChainStep B DONE (attempt 1)
 [+ 3.0s] ChainStep C START (attempt 1)
 [+ 3.2s] ChainStep C DONE (attempt 1)
 [+ 3.2s] ChainStep D START (attempt 1)
 [+ 3.4s] ChainStep D DONE (attempt 1)
 failed_jobs rows: 0
```

After the retry, B succeeded, and then **C and D ran**. A did not run again. Because the remaining steps are stored on the failed job, retrying the failed step picks the chain up from there. Fix the cause first: if B fails again, the chain stops again.

## Chain checklist

- [ ] Jobs that must run in order, and stop when one fails, are dispatched with `Bus::chain()`
- [ ] A chain's `catch()` callback handles the failure of the whole chain (it is serialized and runs later on a worker, so it should not use `$this`)
- [ ] Jobs don't call `$this->delete()` expecting the chain to stop; `$this->fail()` stops it
- [ ] Steps that may be released (manual `release()`, `WithoutOverlapping`, `RateLimited`) have enough tries, and the delay they add to later steps is acceptable
- [ ] Steps are safe to run again, because a failed chain can be continued with `queue:retry`
- [ ] `failed_jobs` is monitored, so a stopped chain is noticed

**Where it applies in real work:** multi-step pipelines such as import, then transform, then notify; order processing where payment, invoice and email must happen in order; media processing steps; and provisioning steps against an external API. If you'd like a review of a Laravel app's queues for chains that stop silently or steps that run out of order, see [PHP Hub services](/services). Related: [Laravel job batching](/lessons/2026-12-19-laravel-job-batching-bus-batch-allowfailures-callbacks-cancellation), [Laravel queue retries](/lessons/2026-12-17-laravel-queue-job-retries-tries-backoff-failed-jobs), [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit) and [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints).

## Sources

- Laravel 13.x docs: [Job Chaining](https://laravel.com/docs/13.x/queues#job-chaining) (sequence, "If one job in the sequence fails, the rest of the jobs will not be run", `$this->delete()` does not prevent chained jobs), [Chain Connection and Queue](https://laravel.com/docs/13.x/queues#chain-connection-queue), [Adding Jobs to the Chain](https://laravel.com/docs/13.x/queues#adding-jobs-to-the-chain) (`prependToChain`, `appendToChain`), [Chain Failures](https://laravel.com/docs/13.x/queues#chain-failures) (`catch`, callbacks serialized, don't use `$this`)
- Laravel 13.x docs: [Chains and Batches](https://laravel.com/docs/13.x/queues#chains-and-batches), [Manually Failing a Job](https://laravel.com/docs/13.x/queues#manually-failing-a-job) (`$this->fail()`), [Manually Releasing a Job](https://laravel.com/docs/13.x/queues#manually-releasing-a-job) (`$this->release()`), [Max Attempts](https://laravel.com/docs/13.x/queues#max-attempts) (default one attempt; release and middleware consume attempts), [Retrying Failed Jobs](https://laravel.com/docs/13.x/queues#retrying-failed-jobs) (`queue:retry`)
- laravel/framework 13.45.0 source: `Illuminate/Queue/CallQueuedHandler.php` (`call()` dispatches the next chained job only if the job has not failed and was not released; `failed()` invokes chain catch callbacks, then the job's `failed()`), `Illuminate/Bus/Queueable.php` (`$chained`, `chain`, `prependToChain`, `appendToChain`, `dispatchNextJobInChain`, `invokeChainCatchCallbacks`), `Illuminate/Foundation/Bus/PendingChain.php` (`catch`, `dispatch` puts the chain and catch callbacks on the first job), `Illuminate/Queue/Console/WorkCommand.php` (prints `FAIL` for `released_after_exception`)
