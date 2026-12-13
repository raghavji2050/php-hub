---
categories: [PHP, Laravel]
title: "Laravel N+1 Queries: Count Them, Fix Them with with() and withCount(), Catch Them with preventLazyLoading"
seoTitle: "Laravel N+1 Query Problem: with(), withCount(), preventLazyLoading and Automatic Eager Loading (Real Query Counts)"
date: 2026-12-13
description: "A loop over 20 posts that prints each author runs 21 queries. Nested comments make it 62. Real Laravel 13.45 query logs for lazy loading, with(), withCount(), API Resources, preventLazyLoading (and the two cases it does not catch), automatic eager loading and loadMissing."
summary: "Accessing a relationship as a property inside a loop runs one query per row. In a Laravel 13.45 demo, 20 posts with their author took 21 queries, and 60 nested comment authors took 62. with('author') cut it to 2, with('comments.author') to 3, withCount('comments') to 1. Turn on Model::preventLazyLoading outside production to catch the next one, and know that it ignores single models and freshly created ones."
tags: ["php", "laravel", "eloquent", "performance", "database", "best-practices"]
hero: "posts/laravel-n-plus-one-queries-hero.webp"
heroAlt: "Two groups of ten small amber cubes on a dark slate surface: on the left each small cube has its own thin teal thread up to a large amber cube, on the right the ten threads meet at one point and continue as a single thick teal thread to a second large cube"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Eloquent Relationships and API Resources docs and the laravel/framework 13.45.0 source. Every query count and SQL statement below comes from a Laravel 13.45.0 demo (PHP 8.4.23, SQLite 3.45.2) run on 13 Dec 2026 at about 5:56 PM IST, with 5 users, 20 posts and 3 comments per post.*

Quick answer: when you read a relationship as a property (`$post->author`) and it was not loaded yet, Eloquent runs a query for that one model. Do it inside a loop over 20 posts and you get **1 query for the posts plus 20 for the authors**. Fix it at the query: `Post::with('author')` (2 queries), `with('comments.author')` for nested data, and `withCount('comments')` when you only need a number. Then add `Model::preventLazyLoading(! $this->app->isProduction())` so the next N+1 throws an exception in development instead of slowing down production.

## Count it first: 21 queries for 20 posts

The models are ordinary: `Post` belongs to an `author` (`User`) and has many `comments`; `Comment` belongs to a `post` and an `author`. The demo wraps each snippet in `DB::enableQueryLog()` and prints the count.

```php
$posts = Post::all();

foreach ($posts as $post) {
    $names[] = $post->author->name;
}
```

```text
== 1. Lazy loading in a loop (belongsTo)
  queries: 21
   1. select * from "posts"  []
   2. select * from "users" where "users"."id" = ? limit 1  [1]
   3. select * from "users" where "users"."id" = ? limit 1  [2]
   ... 18 more
  result: 20 author names
```

Only 5 different users wrote those 20 posts, but Eloquent does not know that: each post loads its own author. The Laravel docs describe the same thing with 25 books: "the code above would run 26 queries: one for the original book, and 25 additional queries to retrieve the author of each book."

The page still works, which is why N+1 ships. With 20 rows on a local SQLite file it is fast. With 500 rows per page and a database across the network, it is 501 round trips.

## Fix 1: eager load with with()

```php
$posts = Post::with('author')->get();
```

```text
== 2. Eager loading with with()
  queries: 2
   1. select * from "posts"  []
   2. select * from "users" where "users"."id" in (1, 2, 3, 4, 5)  []
  result: 20 author names
```

Same loop, same output, 2 queries. The second query collects the distinct `user_id` values and loads all authors at once.

## Fix 2: withCount() when you only need a number

Three ways to show "3 comments" next to each post:

| Code in the loop | Queries | What it loads |
|---|---|---|
| `$post->comments->count()` | 21 | every comment row, then counts in PHP |
| `$post->comments()->count()` | 21 | one `select count(*)` per post |
| `Post::withCount('comments')` then `$post->comments_count` | 1 | a subquery count in the posts query |

The `withCount()` query from the log:

```sql
select "posts".*, (select count(*) from "comments" where "posts"."id" = "comments"."post_id") as "comments_count" from "posts"
```

Note the difference between `comments` (the property, which loads the collection) and `comments()` (the method, which returns a query builder). Both are N+1 inside a loop. All three versions counted the same 60 comments.

## Nested relationships multiply it: 62 queries

Eager loading `comments` is not enough if the template also prints each comment's author:

```php
foreach (Post::with('comments')->get() as $post) {
    foreach ($post->comments as $comment) {
        $names[] = $comment->author->name;   // lazy, once per comment
    }
}
```

```text
== 4a. Nested: eager comments, lazy comment author
  queries: 62
   1. select * from "posts"  []
   2. select * from "comments" where "comments"."post_id" in (1, 2, 3, ..., 20)  []
   3. select * from "users" where "users"."id" = ? limit 1  [1]
   ... 59 more

== 4b. Nested: with('comments.author')
  queries: 3
   1. select * from "posts"  []
   2. select * from "comments" where "comments"."post_id" in (1, 2, 3, ..., 20)  []
   3. select * from "users" where "users"."id" in (1, 2, 3, 4, 5)  []
```

(The `...` shortens the 20 IDs; the full SQL is in the demo log.) Dot syntax eager loads the relation of the relation. One query per level, no matter how many rows.

## The N+1 hiding in your API Resource

The query is in the controller, but the lazy load is in the resource class, so it is easy to miss in review:

```php
class PostListResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'author' => new UserResource($this->author),   // lazy loads if not eager loaded
        ];
    }
}
```

| Route | Queries | Response |
|---|---|---|
| `PostListResource::collection(Post::all())` | 21 | HTTP 200, 1196 bytes, author included |
| `PostListResource::collection(Post::with('author')->get())` | 2 | HTTP 200, 1196 bytes, same JSON |
| `PostListSafeResource::collection(Post::all())`, using `new UserResource($this->whenLoaded('author'))` | 1 | HTTP 200, 552 bytes, no `author` key |

(The demo switched the session store to `array` for these requests so only the route's own queries were counted.) `whenLoaded()` never runs a query: if the controller eager loaded `author`, it is included; if not, the key is left out. That moves the decision to the controller, where the query is. It also helps with [JSON responses that leak columns](/lessons/2026-12-12-laravel-hidden-visible-api-resources-json-leaks), since the nested user goes through its own resource.

## Catch the next one: preventLazyLoading

From the docs, in `AppServiceProvider::boot()`:

```php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

With it on, the loop from the start fails on the first post:

```text
== 6a. Model::preventLazyLoading() then the loop from 1
  queries: 1
   1. select * from "posts"  []
  EXCEPTION Illuminate\Database\LazyLoadingViolationException: Attempted to lazy load [author] on model [App\Models\Post] but lazy loading is disabled.
```

The same loop with `with('author')` ran its 2 queries and threw nothing. Passing `! $this->app->isProduction()` means development and CI throw, while production keeps working if one slips through. Your tests then fail on N+1 before users feel it, provided the tests render lists with more than one row.

That last point matters, because **preventLazyLoading does not flag every lazy load**:

```text
== 6b. preventLazyLoading, but a single model (find)
  queries: 2      // Post::find(1)->author->name
  result: no exception, author=Alice

== 6c. preventLazyLoading, but a model you just created
  queries: 3      // Post::create([...])->author->name (insert, select user, cleanup delete)
  result: no exception, author=Alice
```

In the 13.45 source, `Builder::hydrate()` only marks models with `preventsLazyLoading` when the query returned **more than one row** (a single model on its own cannot be an N+1 loop). And `HasAttributes::handleLazyLoadingViolation()` returns without throwing when the model does not exist yet or `wasRecentlyCreated` is true. So a test that seeds one post will never trip the check. Seed at least two.

### In production: log instead of throw

If you want to know about violations in production without breaking pages, register a handler (the docs show the same pattern with `info()`):

```php
Model::preventLazyLoading();

Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
    info('Attempted to lazy load ['.$relation.'] on model ['.$model::class.'].');
});
```

```text
== 6d. preventLazyLoading + handleLazyLoadingViolationUsing (log, keep going)
  queries: 21
  result: 20 violations reported, first: App\Models\Post::author
```

The page still runs all 21 queries, but you get one log line per lazy load to fix. Expect noisy logs on a busy page until you do.

`Model::shouldBeStrict()` turns on three checks at once. In the 13.45 source it calls `preventLazyLoading()`, `preventSilentlyDiscardingAttributes()` and `preventAccessingMissingAttributes()`. Use it in development only if you also want the other two exceptions.

## Automatic eager loading (and why it is not a replacement)

Laravel 13.x also has `Model::automaticallyEagerLoadRelationships()`. The docs: "Laravel will attempt to automatically load any relationships you access that have not been previously loaded." The first time you read `$post->author` on any model in a collection, it loads `author` for the whole collection.

```text
== 7a. Model::automaticallyEagerLoadRelationships() then the loop from 1
  queries: 2      // Post::all(), no with()

== 7b. automaticallyEagerLoadRelationships, nested loop from 4a (no with() at all)
  queries: 3

== 7c. Per collection: Post::all()->withRelationshipAutoloading()
  queries: 2
```

Same counts as hand-written `with()`. It is a good safety net for templates you do not control. Two reasons to still write `with()`: the query list is visible in the controller (and in review), and auto-loading works on relation properties only. The `$post->comments()->count()` loop calls a query method, so it stayed at 21 queries with automatic eager loading on:

```text
== 7d. automaticallyEagerLoadRelationships does not help the comments() query method
  queries: 21
   1. select * from "posts"  []
   2. select count(*) as "aggregate" from "comments" where "comments"."post_id" = ? and "comments"."post_id" is not null  [1]
   ... 19 more
```

Use `withCount()` for that. If you only want it in one place, `withRelationshipAutoloading()` turns it on for a single collection.

## Already have the collection? loadMissing()

When a collection arrives from somewhere else (a helper, an event), load what you need in one query:

```php
$posts->loadMissing('author');   // 1 query for all 20 authors
$posts->loadMissing('author');   // already loaded: 0 queries
```

The demo ran 2 queries in total (posts, then authors) for both calls. `load()` would query again every time; `loadMissing()` skips relations that are already loaded.

## Checklist

- [ ] Every list page and API index endpoint eager loads what its template or resource reads (`with()`, dot syntax for nested relations)
- [ ] Counts use `withCount()` (or `withSum()`/`withExists()` style aggregates), not `->comments->count()` or `->comments()->count()` in a loop
- [ ] API Resources use `$this->whenLoaded('relation')` for relations, not `$this->relation`
- [ ] `Model::preventLazyLoading(! $this->app->isProduction())` is in `AppServiceProvider::boot()`
- [ ] Feature tests for list endpoints seed **at least two rows**, or the lazy-loading check never fires
- [ ] Production either logs violations with `handleLazyLoadingViolationUsing()` or you check query counts some other way (for example `DB::enableQueryLog()` in a test, as in this demo)
- [ ] Large exports use chunked queries as well ([chunkById and lazyById](/lessons/2026-12-09-laravel-chunk-vs-chunkbyid-lazybyid)), and eager load inside each chunk

**How it's asked in interviews:** "This endpoint returns 50 orders with the customer name and it takes 51 queries. Why, and how do you fix it?" Each `$order->customer` is a lazy load, one query per order: the N+1 problem. Fix with `Order::with('customer')`, which is 2 queries. Follow-ups: "How would you stop this from coming back?" `Model::preventLazyLoading()` outside production, plus tests with more than one row, because it ignores single models. "What if you only need the number of items per order?" `withCount('items')`, one query with a subquery.

**Where it applies in real work:** admin tables, dashboards, API index endpoints, CSV exports, email digests and Blade views that loop over models. N+1 is one of the most common causes of a Laravel page that is fast in development and slow in production. If you'd like a review of a slow Laravel app, see [PHP Hub services](/services). Related: [Laravel chunk() vs chunkById() vs lazyById()](/lessons/2026-12-09-laravel-chunk-vs-chunkbyid-lazybyid) and [Laravel JSON Responses That Leak Columns](/lessons/2026-12-12-laravel-hidden-visible-api-resources-json-leaks).

## Sources

- Laravel 13.x docs: [Eloquent: Relationships](https://laravel.com/docs/13.x/eloquent-relationships) (Eager Loading; Lazy Eager Loading, `loadMissing`; Automatic Eager Loading; Preventing Lazy Loading, `handleLazyLoadingViolationUsing`; Counting Related Models, `withCount`)
- Laravel 13.x docs: [Eloquent: API Resources](https://laravel.com/docs/13.x/eloquent-resources) (Conditional Relationships, `whenLoaded`)
- laravel/framework 13.45.0 source: `Illuminate/Database/Eloquent/Model.php` (`shouldBeStrict`, `preventLazyLoading`, `automaticallyEagerLoadRelationships`, `handleLazyLoadingViolationUsing`), `Illuminate/Database/Eloquent/Builder.php` (`hydrate`), `Illuminate/Database/Eloquent/Concerns/HasAttributes.php` (`getRelationValue`, `handleLazyLoadingViolation`), `Illuminate/Database/LazyLoadingViolationException.php`, `Illuminate/Database/Eloquent/Collection.php` (`loadMissing`, `withRelationshipAutoloading`)
