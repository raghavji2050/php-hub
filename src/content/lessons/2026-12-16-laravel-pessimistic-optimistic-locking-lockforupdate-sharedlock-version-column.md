---
categories: [PHP, Laravel]
title: "Laravel Pessimistic vs Optimistic Locking: lockForUpdate(), sharedLock() and a Version Column"
seoTitle: "Laravel lockForUpdate vs sharedLock vs Optimistic Locking with a Version Column (Real MariaDB Demo, Deadlocks, Lock Wait Timeout)"
date: 2026-12-16
description: "Two buyers, one ticket left, and both get it. Real Laravel 13.45 logs on MariaDB 11.8 from two separate PHP processes: no lock, lockForUpdate() inside and outside a transaction, sharedLock() deadlocks, DB::transaction attempts, lock wait timeout, a version column and a single conditional UPDATE."
summary: "Reading a row, thinking for a second and writing it back is a lost update waiting to happen. In a Laravel 13.45 demo on MariaDB 11.8 with two real PHP processes, the unlocked version sold one ticket twice. lockForUpdate() inside DB::transaction() fixed it; the same call without a transaction did nothing. sharedLock() let both buyers read and then deadlocked one of them, which DB::transaction(..., attempts: 3) retried. A version column and a where(stock > 0)->decrement() fixed it without holding any lock."
tags: ["php", "laravel", "database", "mysql", "concurrency", "best-practices"]
hero: "posts/laravel-pessimistic-optimistic-locking-lockforupdate-sharedlock-version-hero.webp"
heroAlt: "A solid amber cube on a dark slate surface held inside a glowing teal clamp, with one teal orb inside the clamp and a second orb waiting outside on the track; to the right, three thin translucent amber plates are stacked and offset, the top one outlined in teal"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Query Builder and Database docs, the laravel/framework 13.45.0 source, the MySQL 8.4 manual and the MariaDB docs. Every line of output below comes from a Laravel 13.45.0 demo (PHP 8.4.23, MariaDB 11.8.9 with default settings: REPEATABLE READ, `innodb_lock_wait_timeout` 50) run on 16 Dec 2026 at about 6:03 PM IST, with two separate `php artisan` processes started 0.1 seconds apart in each scenario.*

Quick answer: if your code reads a row, decides something and then writes it back ("1 ticket left, so reserve it"), two requests can both read the old value and both write. Pick one of three fixes:

- **Pessimistic:** `DB::transaction(fn () => Product::whereKey($id)->lockForUpdate()->first() ...)`. The second request waits until the first commits, then sees the new value. It only works **inside a transaction**.
- **Optimistic:** add a `version` column, read without a lock, and write with `->where('version', $read->version)->update([... 'version' => $read->version + 1])`. If 0 rows changed, someone got there first: re-read and decide again.
- **No read at all:** `Product::whereKey($id)->where('stock', '>', 0)->decrement('stock')` and check the returned row count.

Don't use `sharedLock()` for read-then-update on the same row. In the demo it caused a deadlock.

This follows [yesterday's atomic locks lesson](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing). `Cache::lock` guards a piece of *work*, even when no database row is involved. Row locks and version columns guard the *row itself*, in the same database and transaction that change it.

## The setup

One product with `stock = 1`, a `reservations` table, and two buyer processes (`A`, then `B` 0.1 seconds later). Between reading the row and writing it, each buyer waits 1 second for a "payment check". The demo counts reservations at the end: two reservations for one ticket means it was oversold.

First, what Laravel actually sends to each database (`toSql()` from the demo):

```text
0) SQL Laravel generates for the same query on each grammar (toSql only)
 mariadb lockForUpdate(): select * from `products` where `id` = ? for update
 mariadb sharedLock(): select * from `products` where `id` = ? lock in share mode
 mysql lockForUpdate(): select * from `products` where `id` = ? for update
 mysql sharedLock(): select * from `products` where `id` = ? lock in share mode
 pgsql lockForUpdate(): select * from "products" where "id" = ? for update
 pgsql sharedLock(): select * from "products" where "id" = ? for share
 sqlite lockForUpdate(): select * from "products" where "id" = ?
 sqlite sharedLock(): select * from "products" where "id" = ?
```

`lockForUpdate()` adds `for update`. `sharedLock()` adds `lock in share mode` on MySQL/MariaDB and `for share` on PostgreSQL. On SQLite, Laravel's grammar adds **nothing** (its `compileLock()` returns an empty string), so a test suite that runs on SQLite can't tell you whether your locking works.

## The bug: lost update

```php
$product = Product::find($id);

if ($product->stock < 1) {
    return 'sold out';
}

// payment check, API call, anything slow (1 second in the demo)

Reservation::create([...]);
$product->stock = $product->stock - 1;
$product->save();
```

```text
1) No lock: find(), check stock, payment check (1s), save()
 [ 0.31s] A: read stock = 1
 [ 0.40s] B: read stock = 1
 [ 1.32s] A: RESERVED, saved stock = 0
 [ 1.41s] B: RESERVED, saved stock = 0
 => reservations: 2, stock now: 0, version: 0 (OVERSOLD: 1 ticket, 2 buyers)
```

Both buyers read `stock = 1` before either one saved. Both reserved, and both saved `stock = 0`, so the stock number looks fine. Only the reservations count shows the oversell. That's why lost updates are hard to spot in production.

## Fix 1: lockForUpdate() inside a transaction

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () use ($id) {
    $product = Product::whereKey($id)->lockForUpdate()->first();

    if ($product->stock < 1) {
        return 'sold out';
    }

    // payment check ...
    Reservation::create([...]);
    $product->decrement('stock');
});
```

```text
2) lockForUpdate() inside DB::transaction()
 [ 0.29s] A: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 0.30s] A: .. got the row, stock = 1
 [ 0.38s] B: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 1.30s] A: RESERVED, saved stock = 0 (commit next)
 [ 1.30s] B: .. got the row, stock = 0
 [ 1.30s] B: sold out, nothing to do
 => reservations: 1, stock now: 0, version: 0 (OK)
```

B's `SELECT ... FOR UPDATE` was sent at 0.38s and did not return until A's transaction committed at 1.30s. Then it read the committed value, `stock = 0`. That wait is the whole point: the second request queues behind the first one, on that row only.

## Mistake: lockForUpdate() without a transaction

Same code, no `DB::transaction()`:

```text
3) lockForUpdate() WITHOUT a transaction (autocommit)
 [ 0.31s] A: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 0.33s] A: .. got the row, stock = 1
 [ 0.39s] B: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 0.41s] B: .. got the row, stock = 1
 [ 1.33s] A: RESERVED, saved stock = 0
 [ 1.41s] B: RESERVED, saved stock = 0
 => reservations: 2, stock now: 0, version: 0 (OVERSOLD: 1 ticket, 2 buyers)
```

B got the row 0.02 seconds after asking, while A was still in its payment check. Outside a transaction, every statement commits on its own (autocommit), so the lock is released as soon as the `SELECT` finishes. The MySQL manual says: "Locking reads are only possible when autocommit is disabled (either by beginning transaction with START TRANSACTION or by setting autocommit to 0." The MariaDB docs say that with `autocommit` set to 1, `LOCK IN SHARE MODE` and `FOR UPDATE` "have no effect in InnoDB". Laravel's docs call the transaction "not obligatory" but recommended. For read-then-write code like this, treat it as required.

## sharedLock() is not for read-then-update

The docs describe `sharedLock()` this way: "A shared lock prevents the selected rows from being modified until your transaction is committed". Two transactions can hold a shared lock on the same row at once, so both buyers got in:

```text
4) sharedLock() inside DB::transaction() (attempts = 1), then both try to write
 [ 0.31s] A: Product::whereKey(1)->sharedLock()->first() ..
 [ 0.32s] A: .. got the row, stock = 1
 [ 0.41s] B: Product::whereKey(1)->sharedLock()->first() ..
 [ 0.42s] B: .. got the row, stock = 1
 [ 1.42s] A: RESERVED, saved stock = 0 (commit next)
 [ 1.42s] B: EXCEPTION QueryException: SQLSTATE[40001]: Serialization failure: 1213 Deadlock found when trying to get lock; try restarting transaction
 => reservations: 1, stock now: 0, version: 0 (OK)
```

Both held a shared lock and both wanted to write, so each was waiting for the other. InnoDB detected the deadlock and rolled back B's transaction (error 1213, SQLSTATE 40001), and A went ahead. The MySQL manual uses this exact case as its warning: "if two users read the counter at the same time, at least one of them ends up in deadlock when it attempts to update the counter."

`DB::transaction()` takes a second argument, the number of attempts when a deadlock occurs:

```text
5) Same sharedLock() race with DB::transaction(.., attempts: 3)
 [ 0.28s] A: Product::whereKey(1)->sharedLock()->first() ..
 [ 0.29s] A: .. got the row, stock = 1
 [ 0.38s] B: Product::whereKey(1)->sharedLock()->first() ..
 [ 0.39s] B: .. got the row, stock = 1
 [ 1.39s] B: attempt 2: Product::whereKey(1)->sharedLock()->first() ..
 [ 1.40s] A: RESERVED, saved stock = 0 (commit next)
 [ 1.40s] B: .. got the row, stock = 0
 [ 1.40s] B: sold out, nothing to do
 => reservations: 1, stock now: 0, version: 0 (OK)
```

B's second attempt ran from the start, waited for A's commit and saw `stock = 0`. Retries are fine as a safety net. Only use them when the whole closure is safe to run twice: no emails or HTTP calls inside it (dispatch those [after commit](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit)).

Use `sharedLock()` when you read a row that you will *not* change but that must not change under you while you write *other* rows. The MySQL manual's example is checking that a parent row exists before inserting a child row.

## Long locks make other requests wait (or fail)

`lockForUpdate()` makes other requests wait, and the wait has a limit (`innodb_lock_wait_timeout`, default 50 seconds). Here A held the row for 3 seconds and B's session limit was set to 1 second:

```text
6) lockForUpdate(): A holds the row for 3s, B has innodb_lock_wait_timeout = 1
 [ 0.28s] A: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 0.30s] A: .. got the row, stock = 1
 [ 0.42s] B: SET SESSION innodb_lock_wait_timeout = 1
 [ 0.42s] B: Product::whereKey(1)->lockForUpdate()->first() ..
 [ 1.44s] B: EXCEPTION QueryException: SQLSTATE[HY000]: General error: 1205 Lock wait timeout exceeded; try restarting transaction
 [ 3.30s] A: RESERVED, saved stock = 0 (commit next)
 => reservations: 1, stock now: 0, version: 0 (OK)
```

B failed after about 1 second with error 1205. Keep locked transactions short. Do the slow work (payment provider calls, PDF rendering) **before** taking the lock or **after** committing, not while holding it. In the laravel/framework 13.45.0 source, `DB::transaction(..., attempts: N)` also retries this "Lock wait timeout exceeded" message, not only deadlocks (see `ConcurrencyErrorDetector`).

## Fix 2: optimistic locking with a version column

Laravel has no built-in optimistic locking, but it's one column and one `where`:

```php
// migration
$table->unsignedInteger('version')->default(0);

// write
for ($try = 1; $try <= 3; $try++) {
    $product = Product::find($id);              // no lock

    if ($product->stock < 1) {
        return 'sold out';
    }

    // payment check ...

    $changed = Product::whereKey($id)
        ->where('version', $product->version)    // only if nobody changed it
        ->update([
            'stock'   => $product->stock - 1,
            'version' => $product->version + 1,
        ]);

    if ($changed === 1) {
        Reservation::create([...]);
        return 'reserved';
    }
    // 0 rows: someone else wrote first, read again
}
```

```text
7) Optimistic: version column, UPDATE .. WHERE version = ?, re-read on conflict
 [ 0.31s] A: try 1: read stock = 1, version = 0
 [ 0.42s] B: try 1: read stock = 1, version = 0
 [ 1.31s] A: UPDATE .. WHERE version = 0 -> affected rows: 1
 [ 1.31s] A: RESERVED
 [ 1.42s] B: UPDATE .. WHERE version = 0 -> affected rows: 0
 [ 1.42s] B: CONFLICT: someone changed the row, re-reading
 [ 1.42s] B: try 2: read stock = 0, version = 1
 [ 1.42s] B: sold out, nothing to do
 => reservations: 1, stock now: 0, version: 1 (OK)
```

Nobody waited. B lost the race and found out from `affected rows: 0`, re-read the row and saw `stock = 0`. Optimistic locking fits rows that rarely conflict but are read and edited over a long time, such as an admin editing a product form for two minutes. You can't hold a database lock across two HTTP requests, but you can send `version` in a hidden field and reject the save with "this record was changed by someone else, reload" when 0 rows match.

## Fix 3: skip the read, let one UPDATE decide

When the rule fits in a `WHERE`, you don't need a lock or a version:

```php
$changed = Product::whereKey($id)->where('stock', '>', 0)->decrement('stock');

if ($changed === 1) {
    Reservation::create([...]);
}
```

```text
8) No read at all: where(stock > 0)->decrement(stock)
 [ 1.30s] A: UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock > 0 -> affected rows: 1
 [ 1.30s] A: RESERVED
 [ 1.41s] B: UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock > 0 -> affected rows: 0
 [ 1.41s] B: sold out, nothing to do
 => reservations: 1, stock now: 0, version: 0 (OK)
```

The check and the write are one statement, so the database runs them one after the other on that row. This is the simplest fix for counters, stock, wallet balances (`where('balance', '>=', $amount)`) and "claim this row" status changes (`where('status', 'pending')->update(['status' => 'processing'])`). Put the `decrement()` and the `Reservation::create()` in one transaction if a reservation must never exist without the stock change.

## What to use

| Situation | Use |
| --- | --- |
| Rule fits in one `WHERE` (stock > 0, balance >= amount, status = pending) | Conditional `update()` / `decrement()`, check the row count |
| Read, decide with PHP logic, write, all within one request | `DB::transaction()` + `lockForUpdate()`, keep it short, `attempts:` for deadlocks |
| Edit forms and long "read now, save later" flows | `version` column, `where('version', ...)`, handle 0 rows |
| Rows you read but don't change, while writing related rows | `sharedLock()` inside a transaction |
| Work that isn't one row (an API call, a report, a job) | [Cache::lock / ShouldBeUnique](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing) |
| Same request sent twice | [Idempotency key](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) |
| Duplicate inserts | [Unique index + upsert()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index) |

## Checklist

- [ ] Search for read-modify-write on money, stock, seats and counters: `find()` ... `$model->x = $model->x - 1` ... `save()`
- [ ] Every `lockForUpdate()` / `sharedLock()` runs inside `DB::transaction()`
- [ ] No HTTP calls, emails or sleeps while a row lock is held
- [ ] Locked rows are read in the same order everywhere (always lower id first), to reduce deadlocks
- [ ] `DB::transaction(..., attempts: 3)` only around closures that are safe to repeat
- [ ] Optimistic updates check the returned row count, and the UI handles a conflict
- [ ] Locking tests run on MySQL/MariaDB/PostgreSQL, not only SQLite (no `FOR UPDATE` there)

**Where it applies in real work:** ticket and seat booking, stock reservation at checkout, wallet and credit balances, coupon usage limits, invoice number counters, and admin screens where two people edit the same record. If you'd like a review of a Laravel app's checkout, wallet or booking flow for race conditions, see [PHP Hub services](/services). Related: [Laravel atomic locks](/lessons/2026-12-15-laravel-cache-lock-atomic-locks-double-processing), [Laravel jobs inside DB::transaction](/lessons/2026-12-14-laravel-jobs-events-db-transaction-aftercommit), [Idempotency Keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) and [Laravel upsert() vs updateOrCreate()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index).

## Sources

- Laravel 13.x docs: [Query Builder, Pessimistic Locking](https://laravel.com/docs/13.x/queries#pessimistic-locking) (`sharedLock`, `lockForUpdate`, "While not obligatory, it is recommended to wrap pessimistic locks within a transaction")
- Laravel 13.x docs: [Database, Handling Deadlocks](https://laravel.com/docs/13.x/database#handling-deadlocks) (`DB::transaction(..., attempts: 5)`)
- laravel/framework 13.45.0 source: `Illuminate/Database/Query/Builder.php` (`lock`, `lockForUpdate`, `sharedLock`), `Query/Grammars/MySqlGrammar.php`, `PostgresGrammar.php`, `SQLiteGrammar.php` (`compileLock`), `Concerns/ManagesTransactions.php` (`transaction`, `handleTransactionException`), `ConcurrencyErrorDetector.php`
- MySQL 8.4 Reference Manual: [Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) (`FOR SHARE` / `LOCK IN SHARE MODE`, `FOR UPDATE`, the autocommit note, the counter deadlock example)
- MySQL 8.4 Reference Manual: [How to Minimize and Handle Deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html) (re-issue on deadlock, short transactions, consistent order)
- MariaDB docs: [FOR UPDATE](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/for-update) (no effect in InnoDB with autocommit = 1) and [InnoDB system variables](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables) (`innodb_lock_wait_timeout`, default 50, error 1205)
