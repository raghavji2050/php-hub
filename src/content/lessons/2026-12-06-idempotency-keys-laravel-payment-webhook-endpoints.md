---
categories: [PHP, Laravel]
title: "Idempotency Keys in Laravel: Stop Double Charges on Payment and Webhook Endpoints"
seoTitle: "How to Add Idempotency Keys to Laravel APIs and Payment Endpoints (Middleware, Unique Index, Stripe)"
date: 2026-12-06
description: "A user double-clicks Pay, a mobile app retries after a timeout, a gateway resends a webhook. Learn how to make Laravel POST endpoints safe to retry with an Idempotency-Key header, a unique database index and a small middleware, plus how to send idempotency keys to Stripe from PHP."
summary: "Make the client send one Idempotency-Key per logical action, claim it with a unique database index before doing any work, store the response, and replay it on retries. Reject a key reused with a different payload (422) or retried while still running (409), and pass your own key to payment APIs like Stripe."
tags: ["php", "laravel", "payments", "api", "idempotency", "webhooks", "best-practices"]
hero: "posts/idempotency-keys-hero.webp"
heroAlt: "A brass door key on a dark slate desk next to one paper receipt marked with a plain circle, with a faded ghost copy of the same receipt behind it, and a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against Stripe's API docs, the stripe-php source, the IETF Idempotency-Key draft and the Laravel 12 docs. The claim/replay logic below was run on PHP 8.4.23 with SQLite.*

Quick answer: a `POST` that creates an order or charges a card is **not** safe to repeat. Make the client send an `Idempotency-Key` header (a random UUID per action), store that key behind a **unique database index** before you do any work, save the response, and return the saved response when the same key comes back.

## Where duplicates come from

- A user double-clicks **Pay** or refreshes the page after submitting.
- A mobile app or queue job times out and retries, but the first request actually finished on the server.
- A payment gateway resends a webhook because your endpoint answered slowly.

`GET`, `PUT` and `DELETE` are idempotent by definition in HTTP; `POST` and `PATCH` are not. The [IETF Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) (still an Internet-Draft, not an RFC) describes exactly this header for making `POST` and `PATCH` fault-tolerant, and it is based on the patterns Stripe and PayPal already use.

## Step 1: a table with a unique index

The unique index does the real work: two requests with the same key can arrive at the same moment, and only one `INSERT` can win.

```php
// database/migrations/xxxx_create_idempotency_keys_table.php
Schema::create('idempotency_keys', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('key', 255);
    $table->char('fingerprint', 64);           // sha256 of the request
    $table->unsignedSmallInteger('status_code')->nullable(); // null = still running
    $table->longText('response_body')->nullable();
    $table->timestamps();

    $table->unique(['user_id', 'key']);        // keys are scoped per user
});
```

Scope keys per user (or per API client) so one customer can never replay another customer's response.

## Step 2: the middleware

```php
// app/Http/Middleware/EnsureIdempotency.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Symfony\Component\HttpFoundation\Response;
use Throwable;

class EnsureIdempotency
{
    public function handle(Request $request, Closure $next): Response
    {
        $key = (string) $request->header('Idempotency-Key', '');
        if ($key === '' || strlen($key) > 255) {
            return response()->json(['message' => 'A valid Idempotency-Key header is required.'], 400);
        }

        $userId = $request->user()->id;
        $fingerprint = hash('sha256', $request->method().' '.$request->path().' '.$request->getContent());
        $where = ['user_id' => $userId, 'key' => $key];

        try {
            DB::table('idempotency_keys')->insert($where + [
                'fingerprint' => $fingerprint,
                'created_at' => now(),
                'updated_at' => now(),
            ]);
        } catch (UniqueConstraintViolationException) {
            $row = DB::table('idempotency_keys')->where($where)->first();

            if (! hash_equals($row->fingerprint, $fingerprint)) {
                return response()->json(['message' => 'Idempotency-Key was already used with a different request.'], 422);
            }
            if ($row->status_code === null) {
                return response()->json(['message' => 'The original request is still being processed.'], 409);
            }

            return response($row->response_body, $row->status_code)
                ->header('Content-Type', 'application/json')
                ->header('Idempotent-Replayed', 'true');
        }

        try {
            $response = $next($request);
        } catch (Throwable $e) {
            DB::table('idempotency_keys')->where($where)->delete(); // let the client retry
            throw $e;
        }

        if ($response->getStatusCode() >= 500) {
            DB::table('idempotency_keys')->where($where)->delete();
        } else {
            DB::table('idempotency_keys')->where($where)->update([
                'status_code' => $response->getStatusCode(),
                'response_body' => $response->getContent(),
                'updated_at' => now(),
            ]);
        }

        return $response;
    }
}
```

Attach it only to the routes that create or charge something:

```php
Route::post('/orders', [OrderController::class, 'store'])
    ->middleware(['auth:sanctum', EnsureIdempotency::class]);
```

What the client sees, in the same order as the logic above (this is the output of the same claim/replay logic run against SQLite):

```text
first request, key k1          -> fresh (runs the controller)
same key while still running   -> 409 still processing
same key after it finished     -> replay 201 {"id":42}
same key, different amount     -> 422 key reused with different payload
another user, same key         -> fresh
```

The 400 / 422 / 409 choices follow the error handling section of the IETF draft. `UniqueConstraintViolationException` exists in Laravel 10 and later; on older versions catch `QueryException` and check the SQLSTATE code instead. `Idempotent-Replayed` is just a header name we chose so clients can log replays.

**Design notes:**

- **Don't cache 5xx.** Deleting the row on an exception or a 5xx lets the client retry. This is a choice: Stripe's v1 API does the opposite and replays saved 500s too, so document whichever you pick.
- **Fingerprint the payload.** Without it, a buggy client that reuses one key for two different orders gets the first order's response back silently.
- **Do the real work in a DB transaction** inside the controller, so a crash can't leave a half-created order with no stored response.
- **Expire old keys.** Stripe says keys can be pruned once they're at least 24 hours old. In Laravel 11+ `routes/console.php`:

```php
Schedule::call(fn () => DB::table('idempotency_keys')
    ->where('created_at', '<', now()->subDay())
    ->delete()
)->daily();
```

You can build the same thing with `Cache::lock()` instead of a table, but atomic locks need a lock-capable cache driver (`memcached`, `redis`, `dynamodb`, `database`, `file` or `array`) and every server must share the same cache ([Laravel 12 cache docs](https://laravel.com/docs/12.x/cache#atomic-locks)). The unique index is simpler and survives a cache flush.

## Step 3: the client sends one key per action

Generate the key when the user starts the action, not on every retry:

```js
// browser / mobile: one key per checkout attempt, reused for retries
const key = crypto.randomUUID();
await fetch('/api/orders', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'Idempotency-Key': key },
  body: JSON.stringify({ cart_id: 7 }),
});
```

Disabling the button after the first click is still worth doing, but it doesn't help with network retries. The key does.

## Step 4: pass your own keys to Stripe

Your server calling a payment API has the same problem: a timeout doesn't tell you whether the charge happened. Stripe accepts an `Idempotency-Key` on every v1 `POST`; in stripe-php you pass it as the `idempotency_key` request option, which the library sends as that header:

```php
$stripe = new \Stripe\StripeClient(config('services.stripe.secret'));

$intent = $stripe->paymentIntents->create(
    ['amount' => 1999, 'currency' => 'inr', 'metadata' => ['order_id' => $order->id]],
    ['idempotency_key' => 'order-'.$order->id.'-pi'],
);
```

From [Stripe's idempotent requests docs](https://docs.stripe.com/api/idempotent_requests): keys can be up to 255 characters, Stripe suggests V4 UUIDs or another high-entropy string, you shouldn't put emails or personal data in them, and reusing a key with **different** parameters returns an error. So if the order total can change, include something that changes with it in the key (or generate a fresh UUID per payment attempt and store it on the order). The stripe-php client can also retry network failures itself with `\Stripe\Stripe::setMaxNetworkRetries(2)`, and it adds idempotency keys to those retries.

## Webhooks: dedupe by event ID

Incoming webhooks don't carry your header, but each event has its own ID. After [verifying the signature](/lessons/2026-11-26-verify-webhook-signatures-php-laravel), record the event ID in a table with a unique index and skip events you've already processed:

```php
try {
    DB::table('processed_webhook_events')->insert([
        'event_id' => $event->id, 'created_at' => now(),
    ]);
} catch (UniqueConstraintViolationException) {
    return response()->noContent(); // already handled, still answer 2xx
}

ProcessStripeEvent::dispatch($event->id);
```

Answer duplicates with a 2xx so the gateway stops retrying.

## Checklist

- [ ] Every create/charge `POST` route requires an `Idempotency-Key` (400 if missing)
- [ ] Keys are claimed with a unique index, scoped per user or API client
- [ ] Same key + same payload replays the stored response; different payload gets 422; in-flight gets 409
- [ ] Old keys are pruned on a schedule
- [ ] Outgoing payment API calls send your own idempotency key
- [ ] Webhook handlers dedupe by event ID and still return 2xx for duplicates

**How it's asked in interviews:** "How do you stop a payment API from charging twice when the client retries?" Client sends a unique idempotency key per action; the server claims it atomically (unique constraint), stores the result and replays it for retries, and rejects the same key with a different payload.

**Where it applies in real work:** checkout and order creation, wallet top-ups and transfers, Razorpay/Stripe webhook handlers, mobile APIs on flaky networks, and queue jobs that call external APIs. If you'd like a second pair of eyes on a payments flow, see [PHP Hub services](/services). Related lessons: [Verify webhook signatures](/lessons/2026-11-26-verify-webhook-signatures-php-laravel) and [Money in PHP](/lessons/2026-12-05-money-in-php-integer-cents-bcmath-brick-money).

## Sources

- Stripe: [Idempotent requests (API reference)](https://docs.stripe.com/api/idempotent_requests)
- [stripe-php on GitHub](https://github.com/stripe/stripe-php) (README "Configuring Automatic Retries"; `idempotency_key` request option in `lib/Util/RequestOptions.php`)
- IETF: [The Idempotency-Key HTTP Header Field, draft-ietf-httpapi-idempotency-key-header-09](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) (Internet-Draft, work in progress)
- Laravel 12: [Atomic locks](https://laravel.com/docs/12.x/cache#atomic-locks), [Migrations: indexes](https://laravel.com/docs/12.x/migrations#creating-indexes), [Middleware](https://laravel.com/docs/12.x/middleware), [Task scheduling](https://laravel.com/docs/12.x/scheduling)
- MDN: [Idempotent HTTP methods](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
