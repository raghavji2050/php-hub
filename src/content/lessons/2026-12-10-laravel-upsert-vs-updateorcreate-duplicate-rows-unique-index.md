---
categories: [PHP, Laravel]
title: "Laravel upsert() vs updateOrCreate(): Duplicate Rows and the Unique Index You Need"
seoTitle: "Laravel upsert vs updateOrCreate: Duplicate Rows From Race Conditions, Unique Index Fix"
date: 2026-12-10
description: "Two processes calling Laravel's updateOrCreate() for the same new key can both insert it when the column has no unique index. In 20-trial Laravel 13 runs on SQLite that happened in 17 and 20 of 20 trials. upsert() needs the same unique index. Why it happens and how to fix it."
summary: "Neither upsert() nor updateOrCreate() protects you from duplicate rows on its own. Put a unique index on the column you match by first. Then use upsert() for bulk writes and updateOrCreate() for one row when you need the model or its events back."
tags: ["php", "laravel", "eloquent", "database", "concurrency", "best-practices"]
hero: "posts/laravel-upsert-race-duplicates-hero.webp"
heroAlt: "A dark wooden desk at night with one small upright brass tile alone on the left and a pair of identical upright brass tiles side by side on the right, with a thin flat brass bar lying in front of the pair and a glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13 docs, the laravel/framework 13.45.0 source, and the MySQL, SQLite and PostgreSQL manuals. Every count below comes from code run on Laravel 13.45.0, PHP 8.4.23 and SQLite 3.45.2, re-run on 10 Dec 2026. It is the PHP Hub companion to the Medium article [Laravel upsert vs updateOrCreate: Duplicate Rows Fix](https://medium.com/@raghavji2050/laravel-upsert-vs-updateorcreate-duplicate-rows-fix-22fc55368eb5).*

Quick answer: `updateOrCreate()` is a `SELECT` followed by an `INSERT` or `UPDATE`. If two requests or jobs run it for the same **new** key at the same time, and that column has **no unique index**, both can find nothing and both insert: two rows with the same key. `upsert()` does not fix that either, because it needs a unique index on the columns in `uniqueBy` to work at all. **Add the unique index first.** Then pick the method by what you need back.

## The race in one snippet

```php
// Two queue workers, webhooks or API requests can hit this for the same new sku
Product::updateOrCreate(
    ['sku' => $row['sku']],
    ['price_paise' => $row['price_paise'], 'stock' => $row['stock']]
);
```

Nothing here is wrong for a single caller. The problem is the gap between "does this `sku` exist?" and "insert it".

## What the test showed

Test setup: a `products` table with a UNIQUE index on `sku`, and a second table `products_no_unique` with the same columns but only the `id` primary key. Two PHP processes start at the same wall-clock time and both write the same new `sku` (`RACE-1`). Repeated 20 times. Evening re-run on 10 Dec 2026:

```text
PHP 8.4.23 | Laravel 13.45.0 | DB sqlite 3.45.2

sku has a UNIQUE index (20 trials each)
  updateOrCreate()   trials with duplicate rows = 0    trials with a worker error = 0
  upsert()           trials with duplicate rows = 0    trials with a worker error = 0

sku has NO unique index (20 trials each)
  updateOrCreate()   trials with duplicate rows = 17   trials with a worker error = 0
  upsert()           every call errored: ON CONFLICT clause does not match any
                     PRIMARY KEY or UNIQUE constraint
```

The no-unique `updateOrCreate()` result depends on timing. Earlier runs gave 17 of 20 (9 Dec) and 20 of 20 (10 Dec, morning). With a 300 ms delay injected after the `SELECT` to widen the gap, it was 5 of 5. With the unique index it was **0 of 20 in every run**.

### Why it happens

In the framework source, `updateOrCreate()` calls `firstOrCreate()`, which selects the row by the given attributes. If nothing is found, it calls `createOrFirst()`, which inserts and catches a `UniqueConstraintViolationException` to re-read the row:

```php
// Illuminate/Database/Eloquent/Builder.php (laravel/framework 13.45.0)
public function firstOrCreate(array $attributes = [], Closure|array $values = [])
{
    if (! is_null($instance = (clone $this)->where($attributes)->first())) {
        return $instance;
    }

    return $this->createOrFirst($attributes, $values);
}

public function createOrFirst(array $attributes = [], Closure|array $values = [])
{
    try {
        return $this->withSavepointIfNeeded(fn () => $this->create(array_merge($attributes, value($values))));
    } catch (UniqueConstraintViolationException $e) {
        return $this->useWritePdo()->where($attributes)->first() ?? throw $e;
    }
}
```

- **With a unique index:** the second process's `INSERT` hits the constraint, Laravel catches it and re-reads the row, and `updateOrCreate()` updates it. In those trials the losing worker's statement trace was `SELECT ; SELECT ; UPDATE`. One row every time.
- **Without a unique index:** there is no constraint to violate, so the exception never happens. Both processes ran `SELECT ; INSERT`. Two rows with `sku = RACE-1`.

## upsert() needs the unique index too

The Laravel docs put this warning on `upsert()`:

> All databases except SQL Server require the columns in the second argument of the `upsert` method to have a "primary" or "unique" index. In addition, the MariaDB and MySQL database drivers ignore the second argument of the `upsert` method and always use the "primary" and "unique" indexes of the table to detect existing records.

What happens without it depends on the database. The same 3-row feed, written twice:

```text
== Table products_no_unique (NO unique index on sku)
 pass 1: Illuminate\Database\QueryException: SQLSTATE[HY000]: General error: 1 ON CONFLICT
         clause does not match any PRIMARY KEY or UNIQUE constraint
 pass 2: same error
 table contents: (empty)

== Table products (UNIQUE index on sku)
 pass 1: upsert() returned 3 -> rows=3 distinct_sku=3
 pass 2: upsert() returned 3 -> rows=3 distinct_sku=3
```

On SQLite you get a loud error and nothing is written. **MySQL is different, and I did not run MySQL** (no MySQL server on the test machine). I asked Laravel's MySQL grammar to compile the statement with two different `uniqueBy` values:

```text
MySqlGrammar, uniqueBy: [sku]
  insert into `products` (`sku`, `name`, `price_paise`, `stock`) values (?, ?, ?, ?), (?, ?, ?, ?)
  on duplicate key update `price_paise` = values(`price_paise`)

MySqlGrammar, uniqueBy: [id]
  insert into `products` (`sku`, `name`, `price_paise`, `stock`) values (?, ?, ?, ?), (?, ?, ?, ?)
  on duplicate key update `price_paise` = values(`price_paise`)
```

Identical. The MySQL statement has no conflict target; it becomes `INSERT ... ON DUPLICATE KEY UPDATE`, and the MySQL manual says the `UPDATE` happens when "a row to be inserted would cause a duplicate value in a `UNIQUE` index or `PRIMARY KEY`". So on MySQL, if `sku` has no unique index, there is nothing to conflict with and each sync would insert the feed again, with no error. That follows from the docs and the compiled SQL; check it on a staging copy before relying on it. SQLite and PostgreSQL name the columns in `ON CONFLICT (sku)`, so the missing index shows up as an error.

### Old duplicates don't fix themselves

If the table already holds two rows with the same `sku` (inserted before the unique index existed), `updateOrCreate()` updates only the first one it finds:

```text
== updateOrCreate() when the table already has duplicate skus (products_no_unique)
 before: id 1: SKU-0001 price 11100 | id 2: SKU-0001 price 11100
 ProductNoUnique::updateOrCreate(["sku" => "SKU-0001"], ["price_paise" => 12100]) returned id 1
 after:  id 1: SKU-0001 price 12100 | id 2: SKU-0001 price 11100
```

No error, and the second copy keeps the old price.

## The fix: a unique index, then the right method

```php
// database/migrations/..._create_products_table.php
$table->string('sku')->unique();

// composite key, e.g. one price per product per store
$table->unique(['store_id', 'sku']);
```

Before adding a unique index to an existing table, find duplicates and decide which copy to keep:

```sql
SELECT sku, COUNT(*) AS copies
FROM products
GROUP BY sku
HAVING COUNT(*) > 1;
```

Then:

```php
// One row, and you want the model back
$product = Product::updateOrCreate(
    ['sku' => $row['sku']],
    ['price_paise' => $row['price_paise'], 'stock' => $row['stock']]
);

// Many rows in one statement (composite key: uniqueBy: ['store_id', 'sku'])
Product::upsert(
    $rows,
    uniqueBy: ['sku'],
    update: ['price_paise', 'stock']
);
```

## Speed: 2,000 queries vs 1

Same supplier feed: 1,000 incoming rows, 500 existing SKUs and 500 new ones, unique index on `sku`.

```text
A. updateOrCreate() in a loop   queries=2000   1221 ms
B. one upsert()                 queries=1        12 ms
   after both: rows=1000 distinct_sku=1000
   final table content identical to A: yes
```

Each `updateOrCreate()` costs one `SELECT` plus one `UPDATE` or `INSERT`. `upsert()` sends one `INSERT ... ON CONFLICT` with all 1,000 rows. The query count is the stable result; the timings are one local SQLite run and vary between runs, so treat them as "much faster", not a benchmark.

## What each method returns

```text
$ m = Product::updateOrCreate(["sku" => "SKU-0002"], ["price_paise" => 55500]); // exists
 get_class=App\Models\Product id=2508 price_paise=55500 wasRecentlyCreated=false

$ m = Product::updateOrCreate(["sku" => "SKU-0004"], [...]); // new
 get_class=App\Models\Product id=2510 wasRecentlyCreated=true

$ n = Product::upsert([SKU-0003 (exists), SKU-0005 (new)], uniqueBy: ["sku"], update: ["price_paise"]);
 gettype=integer  value=2

$ ids = Product::whereIn("sku", ["SKU-0003", "SKU-0005"])->pluck("id", "sku");
 {"SKU-0003":2509,"SKU-0005":2512}
```

`updateOrCreate()` returns the model; `wasRecentlyCreated` is `true` for an insert and `false` for an update. `upsert()` returns an integer, the database's affected-rows count, and no ids, so query the ids afterwards if you need them. On MySQL that integer is not a row count: the MySQL manual says the affected-rows value per row is 1 if inserted, 2 if an existing row is updated, and 0 if it is set to its current values.

## Model events and timestamps

```text
updateOrCreate() on a NEW sku (insert)        events: saving, creating, created, saved
updateOrCreate() on an EXISTING sku (update)  events: retrieved, saving, updating, updated, saved
upsert() with 2 rows (1 existing, 1 new)      events: (none)
```

`upsert()` never loads models, so it fires no model events. If an observer sends a notification or writes an audit row, moving an import to `upsert()` silently stops that.

Timestamps are handled by Eloquent's `upsert()`, which sets `created_at` and `updated_at` on new rows and refreshes `updated_at` on existing ones. The query builder's `DB::table('products')->upsert()` did not touch timestamps in the run, so set them yourself there.

## Which one should you use?

| Need | Use |
| --- | --- |
| Table has no unique index on the match column | Add the unique index first |
| One row, need the model or its id back | `updateOrCreate()` |
| One row, need model events or observers | `updateOrCreate()` |
| Many rows from a feed, file or API sync | `upsert()` |
| Know inserted vs updated for one row | `updateOrCreate()` + `wasRecentlyCreated` |
| Query builder, no model | `DB::table(...)->upsert(...)`, set timestamps yourself |

## Checklist

- [ ] The column(s) you match by have a unique index (single or composite)
- [ ] Existing duplicates cleaned up before the unique index is added
- [ ] Imports and syncs that write many rows use `upsert()`
- [ ] No observer or model-event logic depends on rows written by `upsert()`
- [ ] `upsert()` return value not read as a row count on MySQL
- [ ] Query builder `upsert()` sets timestamps explicitly

**How it's asked in interviews:** "Two requests call `updateOrCreate()` for the same new record at the same time. Can you get duplicates?" Yes, if the column has no unique index: both run the `SELECT`, find nothing, and both insert. A unique index makes the second insert fail, and Laravel catches that and re-reads the row.

**Where it applies in real work:** supplier and marketplace product feeds, webhook handlers that create records, queued jobs that sync from an external API, and CSV imports. Related: [Idempotency keys in Laravel](/lessons/2026-12-06-idempotency-keys-laravel-payment-webhook-endpoints) and [Laravel chunk() vs chunkById() vs lazyById()](/lessons/2026-12-09-laravel-chunk-vs-chunkbyid-lazybyid).

## Sources

- Laravel 13 docs: [Eloquent: Upserts](https://laravel.com/docs/13.x/eloquent#upserts)
- Laravel 13 docs: [Eloquent: Retrieving or Creating Models](https://laravel.com/docs/13.x/eloquent#retrieving-or-creating-models)
- Laravel 13 docs: [Query Builder: Upserts](https://laravel.com/docs/13.x/queries#upserts)
- laravel/framework 13.45.0 source: `Illuminate/Database/Eloquent/Builder.php` (`updateOrCreate`, `firstOrCreate`, `createOrFirst`, `upsert`), `Illuminate/Database/Query/Grammars/MySqlGrammar.php` (`compileUpsert`)
- MySQL 8.4 manual: [INSERT ... ON DUPLICATE KEY UPDATE](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html)
- SQLite: [UPSERT](https://www.sqlite.org/lang_upsert.html)
- PostgreSQL: [INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
- Medium: [Laravel upsert vs updateOrCreate: Duplicate Rows Fix](https://medium.com/@raghavji2050/laravel-upsert-vs-updateorcreate-duplicate-rows-fix-22fc55368eb5)
