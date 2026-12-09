---
categories: [PHP, Laravel]
title: "Laravel chunk() vs chunkById() vs lazyById(): Why OFFSET Paging Skips Rows You Update"
seoTitle: "Laravel chunk vs chunkById vs lazy vs lazyById: Skipped Rows, Memory and Bulk Updates"
date: 2026-12-09
description: "Laravel's chunk(), lazy() and each() page through a table with LIMIT and OFFSET. If the callback updates the column your query filters on, the result set shrinks while the offset keeps growing, and rows are skipped without any error. chunkById() and lazyById() page by id instead. Real runs on Laravel 13 show the difference."
summary: "If a batch job updates or deletes rows that its own query filters on (for example status = 'pending' to 'processed'), use chunkById() or lazyById(), not chunk(), lazy() or each(). In a 10,000-row test, the OFFSET-based methods processed only 5,000 rows; the id-based methods processed all 10,000."
tags: ["php", "laravel", "eloquent", "database", "performance", "best-practices"]
hero: "posts/laravel-chunk-chunkbyid-hero.webp"
heroAlt: "A row of small upright brass tiles on a dark wooden desk at night, arranged in blocks of three with empty gaps between the blocks, receding into the dark, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13 docs and the laravel/framework 13.45.0 source. Every count below comes from code run on Laravel 13.45.0, PHP 8.4.23 and SQLite on 9 Dec 2026. It is the PHP Hub companion to the Medium article [Laravel chunk vs chunkById: Why chunk() Skipped Half My Rows](https://medium.com/@raghavji2050/laravel-chunk-vs-chunkbyid-why-chunk-skipped-half-my-rows-fed6e21454e2).*

Quick answer: `chunk()`, `lazy()` and `each()` walk a table with `LIMIT ... OFFSET ...`. That works while you only **read**. If your callback **updates or deletes** rows that the query filters on, the matching rows move up into positions you already passed, so each new page starts too far ahead and skips rows. Nothing throws an error. Switch to `chunkById()` or `lazyById()`, which ask for "rows with an `id` greater than the last one I saw".

## The bug in one snippet

```php
// Looks right, silently skips rows
Order::where('status', 'pending')->chunk(1000, function ($orders) {
    foreach ($orders as $order) {
        $order->update(['status' => 'processed', 'processed_at' => now()]);
    }
});
```

The query filters on `status = 'pending'`, and the callback changes `status`. That is exactly the case the Laravel docs warn about: "If you are filtering the results of the `chunk` method based on a column that you will also be updating while iterating over the results, you should use the `chunkById` method."

## What actually happens

Test setup: 10,000 orders, all `status = 'pending'`, chunk size 1,000. Each run resets the table first.

```text
PHP 8.4.23 | Laravel 13.45.0 | DB sqlite
orders=10000 all pending, chunk size 1000

   where(pending)->chunk(1000) + update status      processed=5000  pending=5000  queries=5006
   processed id ranges: 1-1000, 2001-3000, 4001-5000, 6001-7000, 8001-9000
   where(pending)->chunkById(1000) + update status  processed=10000 pending=0     queries=10011
   where(pending)->lazy(1000) + update status       processed=5000  pending=5000
   where(pending)->lazyById(1000) + update status   processed=10000 pending=0
   where(pending)->each(1000) + update status       processed=5000  pending=5000
```

Exactly half the rows, and always the same half: every other block of 1,000 ids.

### Why OFFSET skips

In the framework source (`BuildsQueries::chunk`), the offset for each page is `(page - 1) × chunk size`. With 1,000-row pages:

1. Page 1 (`offset 0`) reads pending ids 1–1000 and marks them processed. Pending rows now start at id 1001.
2. Page 2 asks for pending rows at `offset 1000`. The first pending row is now 1001, so skipping 1,000 pending rows lands on id 2001. Ids 1001–2000 are never seen.
3. Each later page jumps over another block, until a page comes back empty and the loop stops.

The SQL shows the difference:

```sql
-- chunk(): offset grows every page
select * from "orders" where "status" = ? order by "orders"."id" asc limit 1000 offset 1000

-- chunkById(), first page
select * from "orders" where "status" = ? and "id" is not null order by "id" asc limit 1000
-- chunkById(), later pages: continues after the last id it saw
select * from "orders" where "status" = ? and "id" > ? order by "id" asc limit 1000
```

Whether row 1001 is still pending or not, "`id` greater than the last id" does not move past it.

`lazy()` and `each()` are built on the same offset logic (`each()` calls `chunk()` internally), so they skip rows in the same way.

## The fix

```php
Order::where('status', 'pending')->chunkById(1000, function ($orders) {
    foreach ($orders as $order) {
        $order->update(['status' => 'processed', 'processed_at' => now()]);
    }
});

// Lazy collection version
foreach (Order::where('status', 'pending')->lazyById(1000) as $order) {
    $order->update(['status' => 'processed', 'processed_at' => now()]);
}
```

Both processed all 10,000 rows in the test.

## When plain chunk() is fine

`chunk()` is not broken. It only goes wrong when the callback changes **which rows match the query**. In this run the query was still `where('status', 'pending')`, but the callback only set `processed_at`:

```text
   chunk(1000) + update a column NOT in the where   queries=10011
   rows with processed_at set: 10000
```

All 10,000 rows were touched. A good code-review rule: if the callback updates or deletes rows the query filters on, or changes primary or foreign keys (the query builder docs note that this can also drop records from chunked results), use `chunkById()` or `lazyById()`.

## Faster: one bulk update per chunk

Updating one model at a time costs one `UPDATE` per row:

```php
Order::where('status', 'pending')->chunkById(1000, function ($orders) {
    Order::whereIn('id', $orders->modelKeys())
        ->update(['status' => 'processed', 'processed_at' => now()]);
});
```

```text
   chunkById(1000) + one bulk update per chunk   processed=10000 pending=0  queries=21
   chunkById(1000) + per-row update              processed=10000 pending=0  queries=10011
```

21 queries instead of 10,011. The catch: a bulk `update()` does not load the models, so Eloquent does not fire the `saving`, `saved`, `updating` and `updated` events for those rows. Keep the per-row version if you depend on observers.

## Gotcha: orWhere with chunkById

`chunkById()` and `lazyById()` add their own `where` on the id. An ungrouped `orWhere` can let rows slip past that id condition, so group your conditions in a closure (as the docs recommend):

```php
Order::where(function ($q) {
    $q->where('status', 'pending')->orWhere('status', 'retry');
})->chunkById(1000, function ($orders) {
    // ...
});
```

## Memory: get() vs chunk vs lazy vs cursor

Second test: 100,000 orders, read-only, summing one column. "Peak extra" is `memory_get_peak_usage()` minus the usage before the run.

```text
$ ONLY="get()" php artisan chunk:demo memory   # memory_limit=128M
PHP Fatal error:  Allowed memory size of 134217728 bytes exhausted ...
exit code: 255

method            queries   peak extra memory
get() (1G limit)        1          179.4 MB
chunk(1000)           101            2.0 MB
chunkById(1000)       101            2.0 MB
lazy(1000)            101            2.0 MB
lazyById(1000)        101            2.0 MB
cursor()                1            0.3 MB
```

`Order::all()` died at the default 128M CLI limit. Every chunked method stayed around 2 MB, using 101 queries (100 full pages plus the empty page that ends the loop). `cursor()` runs one query and hydrates one model at a time, but the Laravel docs warn it "will still eventually run out of memory" because PHP's PDO driver buffers raw results, and they suggest `lazy()` for very large tables. This run used SQLite, so don't read 0.3 MB as a MySQL figure. `cursor()` also cannot eager load relationships; the docs point to `lazy()` if you need `with()`.

## Which one should you use?

| Need | Use |
| --- | --- |
| Read many rows, no changes | `lazy()` or `chunk()` |
| Update/delete the column you filter on | `chunkById()` / `lazyById()` |
| Fast bulk change, no model events needed | `chunkById()` + `whereIn()->update()` |
| Newest rows first | `chunkByIdDesc()` / `lazyByIdDesc()` |
| Eager loading with `with()` | `lazy()` / `chunk()`, not `cursor()` |
| Pages a user clicks through | `paginate()` / `cursorPaginate()` |

## Checklist

- [ ] Batch jobs that change the filter column use `chunkById()` / `lazyById()`
- [ ] Conditions with `orWhere` are grouped in a closure before `chunkById()`
- [ ] Bulk `whereIn()->update()` only where observers/model events are not needed
- [ ] No `all()` / `get()` on unbounded tables in jobs and commands
- [ ] After a batch run, count the rows still matching the old filter (here: `pending`) to catch silent skips

**How it's asked in interviews:** "Your scheduled job updates `status` inside `chunk()` and some rows stay pending. Why?" `chunk()` uses `LIMIT/OFFSET`; updating the filter column shrinks the result set while the offset keeps growing, so rows are skipped. Use `chunkById()`.

**Where it applies in real work:** nightly cleanup and archive jobs, backfills after a migration, sending reminders to pending orders, and queued jobs that process large tables. If you'd like your jobs and batch commands reviewed, see [PHP Hub services](/services). Related: [Idempotency keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints).

## Sources

- Laravel 13 docs: [Eloquent: Chunking Results, Lazy Collections and Cursors](https://laravel.com/docs/13.x/eloquent#chunking-results)
- Laravel 13 docs: [Query Builder: Chunking Results and Streaming Results Lazily](https://laravel.com/docs/13.x/queries#chunking-results)
- Laravel 13 docs: [Eloquent events, mass updates](https://laravel.com/docs/13.x/eloquent#events)
- laravel/framework 13.45.0 source: `Illuminate/Database/Concerns/BuildsQueries.php` (`chunk`, `each`, `orderedChunkById`, `lazy`)
- Medium: [Laravel chunk vs chunkById: Why chunk() Skipped Half My Rows](https://medium.com/@raghavji2050/laravel-chunk-vs-chunkbyid-why-chunk-skipped-half-my-rows-fed6e21454e2)
