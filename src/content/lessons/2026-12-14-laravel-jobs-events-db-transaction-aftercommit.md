---
categories: [PHP, Laravel]
title: "Laravel Jobs and Events Inside DB::transaction: afterCommit, ShouldDispatchAfterCommit and the Missing Row"
seoTitle: "Laravel Job Dispatched Inside a Transaction Can't Find the Model: afterCommit, ShouldQueueAfterCommit, ShouldDispatchAfterCommit (Real Demo)"
date: 2026-12-14
description: "A job dispatched inside DB::transaction can run before the commit and find nothing: Order::find() returns null, or the job fails with ModelNotFoundException. Real Laravel 13.45 worker logs for afterCommit(), ShouldQueueAfterCommit, after_commit, rollbacks, nested transactions, events and queued listeners."
summary: "When you dispatch a job inside a database transaction, a queue like Redis or SQS can hand it to a worker before the transaction commits. In a Laravel 13.45 demo with a real worker process, the job could not find the order it was told about, a job that took the model failed with ModelNotFoundException, and after a rollback a job still ran for an order that never existed. afterCommit(), ShouldQueueAfterCommit, the after_commit option, ShouldDispatchAfterCommit and ShouldHandleEventsAfterCommit fix it, and the default database queue hides the bug in development."
tags: ["php", "laravel", "queues", "events", "database", "best-practices"]
hero: "posts/laravel-jobs-events-db-transaction-aftercommit-hero.webp"
heroAlt: "Two scenes on a dark slate surface: on the left a hollow amber cube drawn with dashed edges while a glowing teal orb has already raced along a track into a ring, on the right a solid amber cube behind a glowing vertical bar with the teal orb only now travelling along the track toward its ring"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Queues, Events and Eloquent docs and the laravel/framework 13.45.0 source. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, SQLite 3.45.2) run on 14 Dec 2026 at about 6:02 PM IST, with a real `php artisan queue:work` process started in the middle of each transaction.*

Quick answer: `DB::transaction()` only hides your new rows from other connections until it commits. A job you dispatch inside it goes to the queue straight away, so a worker can pick it up before the commit and find nothing. Dispatch with `->afterCommit()`, make the job implement `ShouldQueueAfterCommit`, or set `'after_commit' => true` on the queue connection. For events, use `ShouldDispatchAfterCommit` on the event, `ShouldHandleEventsAfterCommit` on a synchronous listener, or `ShouldQueueAfterCommit` on a queued listener. As a bonus, jobs that wait for the commit are thrown away if the transaction rolls back.

## The setup

An ordinary checkout:

```php
DB::transaction(function () use ($request) {
    $order = Order::create([...]);
    // ... order items, stock, payment record ...
    SendOrderConfirmation::dispatch($order->id);
});
```

The job looks the order up again:

```php
class SendOrderConfirmation implements ShouldQueue
{
    use Queueable;

    public function __construct(public int $orderId) {}

    public function handle(): void
    {
        $order = Order::find($this->orderId);
        // send the email ...
    }
}
```

To reproduce a production queue like Redis or SQS, the demo pushes jobs to a separate SQLite file (its own connection, so a pushed job is visible right away, outside the app's transaction). While the transaction is still open, it starts `php artisan queue:work --stop-when-empty` as a **separate process**, the way a real worker runs. Jobs write what they saw to a log file.

## The bug: the job runs before the commit

```text
== 1. dispatch() inside DB::transaction, plain ShouldQueue job (the bug)
 [inside tx] order #1 created, job dispatched
 [inside tx] jobs waiting in external queue: 1
 [inside tx] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #1 NOT FOUND (Order::find returned null)
 [inside tx] (pretend the rest of the request takes a few ms more, then commit)
 [after commit] order #1 exists: yes
```

The job was in the queue while the transaction was still open. The worker took it, ran `Order::find(1)`, got `null`, and the job finished as **DONE**: no exception, no failed job, just no email. A moment later the order existed. In production the gap is whatever the rest of your transaction does after `dispatch()`: more inserts, a payment API call, a slow query. An idle worker with a fast queue can take the job inside that gap.

The Laravel docs warn about exactly this: "When dispatching a job within a transaction, it is possible that the job will be processed by a worker before the parent transaction has committed."

If the job takes the model instead of the id, it fails loudly instead of silently:

```text
== 2. Same, but the job takes the Order model (SerializesModels)
 [inside tx] order #2 created, job dispatched with the model
 [inside tx] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmationModel FAIL
 -> failed_jobs: Illuminate\Database\Eloquent\ModelNotFoundException: No query results for model [App\Models\Order]. in vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:829
 [after commit] order #2 exists: yes
```

A queued model is stored as its class and key and fetched again when the job runs. The row was not committed, so the fetch threw `ModelNotFoundException` and the job went to `failed_jobs`, even though the order exists by the time anyone looks. That is the classic "it fails in production but when I retry it, it works" report.

Do not reach for `#[DeleteWhenMissingModels]` here. The docs describe it for models deleted while the job waits; it makes Laravel "quietly discard the job". With this bug, it would quietly drop the confirmation email of an order that does exist.

## Fix 1: ->afterCommit() on the dispatch

```php
SendOrderConfirmation::dispatch($order->id)->afterCommit();
```

```text
== 3. ->afterCommit() on the dispatch
 [inside tx] order #3 created, job dispatched ->afterCommit()
 [inside tx] jobs waiting in external queue: 0
 [inside tx] separate worker process (queue:work external --stop-when-empty): no jobs processed
 [after commit] jobs waiting in external queue: 1
 [after commit] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #3 found, email to c@example.com
```

Nothing reaches the queue until the commit, so there is nothing for a worker to take early. In the source, `Queue::enqueueUsing()` hands the push to the transaction manager (`db.transactions`) as a callback instead of pushing it, when `shouldDispatchAfterCommit()` is true.

## Fix 2: implement ShouldQueueAfterCommit on the job

When a job should never run before the commit, put it on the class so nobody forgets the chained call:

```php
use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;

class SendOrderConfirmationAfterCommit implements ShouldQueueAfterCommit
{
    use Queueable;
    // ...
}
```

```text
== 4. Job class implements ShouldQueueAfterCommit
 [inside tx] order #4 created, ShouldQueueAfterCommit job dispatched
 [inside tx] jobs waiting in external queue: 0
 [after commit] jobs waiting in external queue: 1
 [after commit] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmationAfterCommit DONE
 -> job SendOrderConfirmationAfterCommit: order #4 found, email to d@example.com
```

`ShouldQueueAfterCommit` extends `ShouldQueue`, so the job is still queued as normal. `shouldDispatchAfterCommit()` treats it as after-commit unless the job's `afterCommit` property is set to `false`.

## Fix 3: 'after_commit' => true on the queue connection

Every connection in the default `config/queue.php` of a new Laravel 13 app ships with `'after_commit' => false`. Turn it on for the connection you use in production:

```php
'redis' => [
    'driver' => 'redis',
    // ...
    'after_commit' => true,
],
```

Then a single job can opt out with `->beforeCommit()`:

```text
== 5. Queue connection with 'after_commit' => true, and ->beforeCommit() opting out
 [inside tx] order #5, plain job on external_after_commit connection
 [inside tx] jobs waiting in external queue: 0
 [inside tx] second job on the same connection with ->beforeCommit()
 [inside tx] jobs waiting in external queue: 1
 [after commit] jobs waiting in external queue: 2
 [after commit] separate worker process (queue:work external_after_commit --stop-when-empty): 2 job(s): App\Jobs\SendOrderConfirmation DONE; App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #5 found, email to e@example.com
 -> job SendOrderConfirmation: order #5 found, email to e@example.com
```

Both jobs found the order only because the worker ran after the commit. The `->beforeCommit()` job was in the queue while the transaction was open, so it had the same race as section 1. Per the docs, the connection option also covers queued event listeners, mailables, notifications and broadcast events.

## Rollbacks: the job for an order that never existed

```text
== 6. Transaction rolls back after dispatching
 [inside tx] order #6, one plain job + one ShouldQueueAfterCommit job dispatched
 [inside tx] jobs waiting in external queue: 1
 [rolled back] exception: payment declined
 [rolled back] order #6 exists: no
 [rolled back] jobs waiting in external queue: 1
 [rolled back] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #6 NOT FOUND (Order::find returned null)
```

The payment failed, the order was rolled back, and the plain job stayed in the queue anyway and ran for an order that does not exist. The `ShouldQueueAfterCommit` job never reached the queue: the docs say jobs dispatched during a rolled-back transaction "will be discarded", and that is what happened.

Look at the next section's log too: after the rollback, SQLite gave id #6 to the next order. A stale job that runs later can end up loading a different row than the one it was dispatched for. A job that only exists after a commit can't do that.

## Nested transactions and no transaction

```text
== 7. Nested transactions: afterCommit waits for the outermost commit
 [inner tx] order #6, job dispatched ->afterCommit(), DB::transactionLevel() = 2
 [inner tx committed, outer still open] DB::transactionLevel() = 1
 [outer still open] jobs waiting in external queue: 0
 [outer committed] jobs waiting in external queue: 1
 [outer committed] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #6 found, email to g@example.com

== 8. afterCommit() with no transaction open
 [no tx] order #7, job dispatched ->afterCommit(), DB::transactionLevel() = 0
 [no tx] jobs waiting in external queue: 1
```

Committing an inner transaction (a savepoint) is not enough: the job waits for the outermost commit, because only then is the row visible to other connections. With no transaction open, `afterCommit()` dispatches immediately (`DatabaseTransactionsManager::addCallback()` runs the callback straight away when there is no transaction). So it is safe to add `afterCommit()` to code that is sometimes called inside a transaction and sometimes not.

## Why it "works on my machine": the database queue

A new Laravel 13 app's `.env.example` has `DB_CONNECTION=sqlite` and `QUEUE_CONNECTION=database`, and the `database` queue connection uses the default DB connection unless you set `DB_QUEUE_CONNECTION`. Then the job row is written **inside your own transaction**:

```text
== 9. Why it 'works on my machine': database queue on the SAME connection
 [inside tx] order #8, plain job on the 'database' queue (same SQLite connection as orders)
 [inside tx] jobs table, read on our own connection: 1
 [inside tx] separate worker process (queue:work database --stop-when-empty): no jobs processed
 [after commit] jobs table: 1
 [after commit] separate worker process (queue:work database --stop-when-empty): 1 job(s): App\Jobs\SendOrderConfirmation DONE
 -> job SendOrderConfirmation: order #8 found, email to i@example.com
 [second tx] order #9, plain job on 'database' queue, jobs table: 1, now throwing
 [rolled back] jobs table: 0 (the job row was rolled back with the order)
```

The worker could not see the uncommitted job, and on rollback the job row disappeared with the order. So locally, with this setup, the code without `afterCommit()` behaves correctly by accident. Switch production to Redis or SQS (or a different database connection for the queue) and the race from section 1 appears. Write the code as if the queue were external.

## Events: listeners that run before the commit

A normal synchronous listener runs the moment you dispatch the event, inside the transaction. If the transaction then rolls back, whatever the listener did (sent an email, called a webhook) already happened. The demo registers `RecordOrderPlaced` (plain) and `RecordOrderPlacedAfterCommit` (implements `ShouldHandleEventsAfterCommit`) on `OrderPlaced`, and `RecordOrderPlaced` on `OrderPlacedAfterCommit` (implements `ShouldDispatchAfterCommit`):

```php
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;

class OrderPlacedAfterCommit implements ShouldDispatchAfterCommit
{
    use Dispatchable, SerializesModels;

    public function __construct(public Order $order) {}
}
```

```text
== 10. Events: plain event vs ShouldDispatchAfterCommit vs ShouldHandleEventsAfterCommit listener
 [inside tx] order #9, dispatching OrderPlaced and OrderPlacedAfterCommit
 -> sync listener for OrderPlaced ran for order #9 (DB::transactionLevel() = 1)
 [rolled back] order #9 exists: no; listeners that ran after rollback:
 (none above = nothing ran after the rollback)
 [inside tx, will commit] order #9, dispatching both events
 -> sync listener for OrderPlaced ran for order #9 (DB::transactionLevel() = 1)
 [inside tx] committing
 [after commit]
 -> sync ShouldHandleEventsAfterCommit listener ran for order #9 (DB::transactionLevel() = 0)
 -> sync listener for OrderPlacedAfterCommit ran for order #9 (DB::transactionLevel() = 0)
```

On rollback, the plain listener had already run for an order that no longer exists. The other two never ran. On commit they ran after it (`transactionLevel() = 0`). The two tools work at different levels:

- **`ShouldDispatchAfterCommit` on the event**: the whole event waits for the commit, for every listener. The docs: "If the transaction fails, the event will be discarded."
- **`ShouldHandleEventsAfterCommit` on a listener**: only that listener waits. The Eloquent docs show it on observers. In the source, `Dispatcher::createClassCallable()` applies it to any non-queued class listener, but skips it for the `creating`, `updating`, `saving`, `deleting`, `restoring` and `forceDeleting` methods, which have to run before the write.

## Queued listeners have the job problem

A queued listener is a job, so it has the race from section 2:

```text
== 11. Queued listeners: ShouldQueue vs ShouldQueueAfterCommit
 [inside tx] order #10, OrderPlaced -> QueuedOrderListener (ShouldQueue)
 [inside tx] jobs waiting in external queue: 1
 [inside tx] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Listeners\QueuedOrderListener FAIL
 -> failed_jobs: Illuminate\Database\Eloquent\ModelNotFoundException: No query results for model [App\Models\Order]. in vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:829
 [inside tx] order #11, OrderPlaced -> QueuedOrderListenerAfterCommit (ShouldQueueAfterCommit)
 [inside tx] jobs waiting in external queue: 0
 [after commit] jobs waiting in external queue: 1
 [after commit] separate worker process (queue:work external --stop-when-empty): 1 job(s): App\Listeners\QueuedOrderListenerAfterCommit DONE
 -> queued listener (ShouldQueueAfterCommit): order #11 found
```

For queued listeners, use `ShouldQueueAfterCommit` (that is what the Events docs show), not `ShouldHandleEventsAfterCommit`. In the source, `propagateListenerOptions()` sets `afterCommit = true` on the queued job for `ShouldQueueAfterCommit` listeners, or copies the listener's `$afterCommit` property if it has one.

## DB::afterCommit() for everything else

Cache busting, a search index update, an HTTP call: anything that should only happen once the data is real.

```php
DB::transaction(function () use ($order) {
    // ...
    DB::afterCommit(fn () => Cache::forget("order:{$order->id}"));
});
```

```text
== 12. DB::afterCommit() for anything that is not a job or event
 [inside tx] order #12, DB::afterCommit registered; ran so far:
 [after commit]
 -> DB::afterCommit callback ran for order #12 (DB::transactionLevel() = 0)
```

`Connection::afterCommit()` (in `ManagesTransactions`) registers the callback with the same transaction manager the queue and event dispatcher use.

## Which one to use

| Situation | Use |
| --- | --- |
| One job, one place | `->afterCommit()` on the dispatch |
| A job that should never run before a commit | `implements ShouldQueueAfterCommit` |
| Make it the default for a whole queue | `'after_commit' => true` on the connection, `->beforeCommit()` for exceptions |
| An event whose listeners all depend on the commit | `implements ShouldDispatchAfterCommit` on the event |
| One synchronous listener or observer | `implements ShouldHandleEventsAfterCommit` |
| One queued listener | `implements ShouldQueueAfterCommit` |
| Any other side effect | `DB::afterCommit(fn () => ...)` |

## Checklist

- [ ] Search for `dispatch(`, `event(`, `::dispatch(`, `Mail::` and `Notification::` calls inside `DB::transaction` closures and `beginTransaction()` blocks
- [ ] Production queue connection has `'after_commit' => true`, or each of those jobs uses `afterCommit()` / `ShouldQueueAfterCommit`
- [ ] Events that trigger emails, webhooks or payments implement `ShouldDispatchAfterCommit`
- [ ] Queued listeners that load models implement `ShouldQueueAfterCommit`
- [ ] `#[DeleteWhenMissingModels]` is only on jobs where a missing model really means "deleted, skip it"
- [ ] Test with a queue outside the app database (Redis, or a separate `DB_QUEUE_CONNECTION`), not just the default database queue
- [ ] Jobs are still safe to run twice ([idempotency keys](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints)), because waiting for the commit does not stop retries

**Where it applies in real work:** checkout and order flows, sign-up with a welcome email, invoice and PDF generation, webhook fan-out, search indexing, and any service class that wraps several writes in a transaction and then "notifies" something. Failed jobs that pass on retry and emails sent for orders that were rolled back usually come from this. If you'd like a review of a Laravel app's queues and transactions, see [PHP Hub services](/services). Related: [Laravel upsert() vs updateOrCreate()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index), [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) and [Laravel N+1 Queries](/lessons/2026-12-13-laravel-n-plus-one-queries-prevent-lazy-loading).

## Sources

- Laravel 13.x docs: [Queues](https://laravel.com/docs/13.x/queues) (Jobs & Database Transactions, `after_commit`, `afterCommit` / `beforeCommit`; Ignoring Missing Models, `DeleteWhenMissingModels`)
- Laravel 13.x docs: [Events](https://laravel.com/docs/13.x/events) (Queued Event Listeners and Database Transactions, `ShouldQueueAfterCommit`; Dispatching Events After Database Transactions, `ShouldDispatchAfterCommit`)
- Laravel 13.x docs: [Eloquent](https://laravel.com/docs/13.x/eloquent) (Observers and Database Transactions, `ShouldHandleEventsAfterCommit`)
- laravel/laravel 13.x skeleton: `.env.example` (`QUEUE_CONNECTION=database`), `config/queue.php` (`'after_commit' => false`)
- laravel/framework 13.45.0 source: `Illuminate/Queue/Queue.php` (`enqueueUsing`, `shouldDispatchAfterCommit`), `Illuminate/Contracts/Queue/ShouldQueueAfterCommit.php`, `Illuminate/Foundation/Bus/PendingDispatch.php` (`afterCommit`, `beforeCommit`), `Illuminate/Database/DatabaseTransactionsManager.php` (`addCallback`), `Illuminate/Database/Concerns/ManagesTransactions.php` (`afterCommit`), `Illuminate/Events/Dispatcher.php` (`ShouldDispatchAfterCommit` handling in `dispatch`, `createClassCallable`, `handlerShouldBeDispatchedAfterDatabaseTransactions`, `propagateListenerOptions`)
