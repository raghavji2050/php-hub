---
categories: [PHP, Laravel]
title: "Laravel JSON Responses That Leak Columns: Hidden, Visible and API Resources"
seoTitle: "Laravel Hidden Attributes and API Resources: Stop JSON Responses Leaking Tokens and Secrets"
date: 2026-12-12
description: "Return an Eloquent model from a Laravel route and every column goes into the JSON except the ones listed in Hidden. Add api_token or two_factor_secret later and they leak, through relationships, pagination and the default make:resource stub too. Real Laravel 13.45 runs showing what each approach sends."
summary: "A fresh Laravel 13 User model hides only password and remember_token. Any column you add later goes into the JSON when you return the model, eager-load it as a relation, paginate it or wrap it in an unedited make:resource class. List the public fields in an API Resource, or use a Visible allowlist on the model. Never return DB::table() rows straight to the client."
tags: ["php", "laravel", "eloquent", "api", "security", "best-practices"]
hero: "posts/laravel-json-hidden-fields-hero.webp"
heroAlt: "A dark wooden desk at night with two upright brass tiles standing in front of a frosted glass panel, behind which five more brass tiles show only as blurred shapes, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x Eloquent Serialization and API Resources docs and the laravel/framework 13.45.0 source. Every HTTP status, byte count and JSON body below comes from a Laravel 13.45.0 demo (PHP 8.4.23, SQLite 3.45.2) run on 12 Dec 2026 at about 5:53 PM IST. Token values in the demo are fake placeholders.*

Quick answer: when a route or controller returns an Eloquent model, Laravel turns it into JSON with `toArray()`, and that includes **every column except the ones in `Hidden`**. A fresh Laravel 13 `User` model hides only `password` and `remember_token`. Columns you add later (`api_token`, `two_factor_secret`, `stripe_id`, `is_admin`) are sent to the client. The safest fix is an **API Resource that lists the public fields by hand**. A `Visible` allowlist on the model is the next best thing. A longer `Hidden` list works only until someone adds the next column.

## The leak: return the model

The `User` model in a new Laravel 13 app (as in our demo app):

```php
#[Fillable(['name', 'email', 'password'])]
#[Hidden(['password', 'remember_token'])]
class User extends Authenticatable
```

Then the app grows. A migration adds `api_token`, `two_factor_secret`, `stripe_id` and `is_admin` to `users`. Nobody touches `Hidden`. A route returns the model, which the docs show as normal usage ("you can return Eloquent objects directly from your application's routes or controllers"):

```php
Route::get('/demo/users/{id}', fn ($id) => User::findOrFail($id));
```

```text
GET /demo/users/1
 HTTP 200  bytes=277
 body: {"id":1,"name":"Alice","email":"alice@example.com","email_verified_at":null,"created_at":"2026-12-12T10:00:00.000000Z","updated_at":"2026-12-12T10:00:00.000000Z","api_token":"tok_live_DEMO_alice","two_factor_secret":"JBSWY3DPEHPK3PXP","stripe_id":"cus_DEMO_alice","is_admin":1}
 sensitive keys in body: api_token, two_factor_secret, stripe_id, is_admin, email
```

`password` and `remember_token` are gone, as promised. Everything else, including the 2FA secret and the API token, is in the response. The source shows why: `Model::toArray()` merges `attributesToArray()` and `relationsToArray()`, and `getArrayableItems()` only removes keys when the model has a `Visible` or `Hidden` list. Nothing else filters.

Whether `email` and `is_admin` are "sensitive" depends on who calls the endpoint. On a public profile or a comment list, they usually are.

## Three more places the same columns leak

All three use the same `User` model, unchanged.

**1. As an eager-loaded relationship.** The post list never mentions users, but `toArray()` is recursive. The docs: "all attributes and all relations (including the relations of relations) will be converted to arrays".

```text
GET /demo/posts            // return Post::with('author')->get()
 HTTP 200  bytes=411
 body: [{"id":1,"user_id":1,"title":"Hello","created_at":"2026-12-12T10:05:00.000000Z","updated_at":"2026-12-12T10:05:00.000000Z","author":{"id":1,"name":"Alice","email":"alice@example.com","email_verified_at":null,"created_at":"2026-12-12T10:00:00.000000Z","updated_at":"2026-12-12T10:00:00.000000Z","api_token":"tok_live_DEMO_alice","two_factor_secret":"JBSWY3DPEHPK3PXP","stripe_id":"cus_DEMO_alice","is_admin":1}}]
 sensitive keys in body: api_token, two_factor_secret, stripe_id, is_admin, email
```

**2. Paginated.** `User::paginate(1)` (HTTP 200, 969 bytes) puts the same user object inside `"data":[...]`, with the same five sensitive keys.

**3. Through a resource you generated but never edited.** `php artisan make:resource` creates a `toArray()` that returns `parent::toArray($request)`. In `JsonResource::toArray()` that is `$this->resource->toArray()`, the model's own output:

```text
GET /demo/resource-default/1   // return new UserDefaultResource($user), stub body unchanged
 HTTP 200  bytes=286
 body: {"data":{"id":1,"name":"Alice","email":"alice@example.com","email_verified_at":null,"created_at":"2026-12-12T10:00:00.000000Z","updated_at":"2026-12-12T10:00:00.000000Z","api_token":"tok_live_DEMO_alice","two_factor_secret":"JBSWY3DPEHPK3PXP","stripe_id":"cus_DEMO_alice","is_admin":1}}
 sensitive keys in body: api_token, two_factor_secret, stripe_id, is_admin, email
```

Wrapping a model in a resource class does not filter anything until you write the field list.

## Two ways to leak even the password hash

`Hidden` only applies to Eloquent models. The query builder returns plain `stdClass` rows, which know nothing about your model:

```text
GET /demo/users-db/1   // return DB::table('users')->where('id', $id)->first()
 HTTP 200  bytes=369
 body: {"id":1,"name":"Alice","email":"alice@example.com","email_verified_at":null,"password":"$2y$12$DEMOxDEMOxDEMOxDEMOxDOplaceholderplaceholderplaceholde","remember_token":"rememberDEMO1",...,"api_token":"tok_live_DEMO_alice","two_factor_secret":"JBSWY3DPEHPK3PXP","stripe_id":"cus_DEMO_alice","is_admin":1}
 sensitive keys in body: password, remember_token, api_token, two_factor_secret, stripe_id, is_admin, email
```

(The `...` replaces the two timestamps; the full body is in the demo log.) And `makeVisible()` removes a key from `Hidden` for that instance. That is what it is for, so a debugging `->makeVisible('password')` left in a controller ships the hash: the response (352 bytes) contains `"password":"$2y$12$..."`.

## Fix 1: add the columns to Hidden (a denylist)

```php
#[Hidden(['password', 'remember_token', 'api_token', 'two_factor_secret', 'stripe_id'])]
```

```text
GET /demo/fixed-hidden/1
 HTTP 200  bytes=175
 body: {"id":1,"name":"Alice","email":"alice@example.com","email_verified_at":null,"created_at":"2026-12-12T10:00:00.000000Z","updated_at":"2026-12-12T10:00:00.000000Z","is_admin":1}
 sensitive keys in body: is_admin, email
```

The listed columns are gone. `is_admin` was not listed, so it is still there. That is the weakness of a denylist: it is only as current as the last migration someone remembered to pair with it. Use it as a safety net, not as the API contract.

## Fix 2: a Visible allowlist on the model

The docs: "All attributes that are not present in the Visible attribute will be hidden when the model is converted to an array or JSON".

```php
#[Visible(['id', 'name'])]
```

```text
GET /demo/fixed-visible/1
 HTTP 200  bytes=23
 body: {"id":1,"name":"Alice"}
 sensitive keys in body: (none)
```

New columns are hidden by default. One catch: `makeVisible()` also adds to the allowlist (in `HidesAttributes::makeVisible()`, the attribute is merged into `visible` when that list is not empty). `->makeVisible('email')` gave `{"id":1,"name":"Alice","email":"alice@example.com"}`. Fine for an admin screen, but it is per-request code you have to review.

The catch with `Visible` on `User`: it applies everywhere the model is turned into an array or JSON, including admin endpoints that need more fields. Many apps prefer to keep the model alone and shape each response instead.

## Fix 3: an API Resource with an explicit field list (recommended)

```php
class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
        ];
    }
}

class PostResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'author' => new UserResource($this->whenLoaded('author')),
        ];
    }
}
```

```text
GET /demo/resource/1                  // new UserResource($user)
 HTTP 200  bytes=32
 body: {"data":{"id":1,"name":"Alice"}}

GET /demo/posts-resource              // PostResource::collection(Post::with('author')->get())
 HTTP 200  bytes=68
 body: {"data":[{"id":1,"title":"Hello","author":{"id":1,"name":"Alice"}}]}

GET /demo/posts-resource-nolazy       // PostResource::collection(Post::all())
 HTTP 200  bytes=35
 body: {"data":[{"id":1,"title":"Hello"}]}
```

The nested author goes through `UserResource` too, so the relationship no longer leaks. `whenLoaded('author')` leaves the key out when the relation was not eager-loaded, instead of running an extra query per post. A new column on `users` changes nothing here until someone adds it to the array on purpose, which is what OWASP recommends: "Avoid using generic methods such as to_json() and to_string(). Instead, cherry-pick specific object properties you specifically want to return."

For the same user, the response went from 277 bytes (model returned directly) to 32 bytes (resource).

## Checklist

- [ ] No route or controller returns a raw Eloquent model, collection or paginator to untrusted clients; responses go through an API Resource with a hand-written field list
- [ ] No resource class still has the unedited `return parent::toArray($request);` stub body
- [ ] Nested relations are wrapped in their own resources (`new UserResource($this->whenLoaded('author'))`)
- [ ] `Hidden` on `User` (and other models with secrets) covers every token, secret and billing column, as a safety net
- [ ] Migrations that add a sensitive column also update `Hidden` (add it to your PR review checklist)
- [ ] No `DB::table(...)` results are returned straight to the client
- [ ] `makeVisible()` calls are reviewed and limited to authorized admin paths
- [ ] An API test asserts that responses do not contain `password`, `api_token` or `two_factor_secret` keys

**How it's asked in interviews:** "We added an `api_token` column to `users`. Our `/api/posts` endpoint never touches users, but security says it leaks tokens. How?" The endpoint returns `Post::with('author')->get()`. Eloquent serialization is recursive, so the author model is serialized too, with every column except those in `Hidden`. Fix: return API Resources with explicit fields and wrap the relation in a `UserResource`; add `api_token` to `Hidden` as a backstop. Follow-up: "Does `$hidden` protect `DB::table('users')->get()`?" No. Query builder rows are plain objects, so the model's `Hidden` list does not apply.

**Where it applies in real work:** mobile and SPA backends, public profile and comment endpoints, admin panels that later get a public API, and any app where columns are added to `users` over time (2FA, billing, API tokens, feature flags). This is OWASP API3:2023 Broken Object Property Level Authorization (previously "Excessive Data Exposure"). If you'd like a second pair of eyes on what your API returns, see [PHP Hub services](/services). Related: [Laravel Mass Assignment](/lessons/2026-11-04-laravel-mass-assignment-fillable-guarded-validated) (the input side of the same OWASP category), [Stop IDOR in Laravel](/lessons/2026-11-25-laravel-idor-policies-authorization) and [Logging Without Leaking Secrets or PII](/lessons/2026-11-22-php-laravel-logging-without-leaking-pii).

## Sources

- Laravel 13.x docs: [Eloquent: Serialization](https://laravel.com/docs/13.x/eloquent-serialization) (Serializing to Arrays; Serializing to JSON; Hiding Attributes From JSON; Temporarily Modifying Attribute Visibility)
- Laravel 13.x docs: [Eloquent: API Resources](https://laravel.com/docs/13.x/eloquent-resources) (Generating Resources; Conditional Relationships, `whenLoaded`)
- laravel/framework 13.45.0 source: `Illuminate/Database/Eloquent/Model.php` (`toArray`, `jsonSerialize`), `Illuminate/Database/Eloquent/Concerns/HasAttributes.php` (`getArrayableItems`), `Illuminate/Database/Eloquent/Concerns/HidesAttributes.php` (`Hidden`/`Visible` attributes, `makeVisible`), `Illuminate/Http/Resources/Json/JsonResource.php` (`toArray`), `Illuminate/Foundation/Console/stubs/resource.stub`
- OWASP: [API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
