---
categories: [PHP, WordPress]
title: "WordPress REST API: A Missing permission_callback Leaves Your Route Public"
seoTitle: "WordPress register_rest_route permission_callback: Missing Callback, Capabilities and Nonces"
date: 2026-12-25
description: "In a WordPress 7.2 demo, an anonymous POST ran a route with no permission_callback. WordPress only logged a notice. Here is the fix and a short audit script."
summary: "In a WordPress 7.2 demo, a REST route registered without permission_callback ran for anonymous visitors, and WordPress only logged a developer notice. is_user_logged_in still let a subscriber through. A capability check, ideally on the specific object, blocked the wrong users."
tags: ["php", "wordpress", "security", "rest-api", "authorization"]
hero: "posts/wordpress-rest-permission-callback-hero.webp"
heroAlt: "Two teal server racks on a navy background: one has an open doorway with data streaming out, the other is covered by a shield"
---

*This lesson was drafted with AI assistance and checked against the WordPress developer docs and the WordPress 7.2 source. The results come from a local WordPress 7.2 demo (PHP 8.4.23, SQLite, PHP's built-in server) run on 25 Dec 2026.*

A custom REST route needs to answer one question before it runs: **who may call this?** That answer belongs in `permission_callback`. If you leave it out, the route is not blocked. It runs for everyone.

## Four routes, three visitors

Each route below accepts `POST` and simply returns `{"ran": true}`:

```php
add_action('rest_api_init', function () {
    $cb = function () { return ['ran' => true]; };

    // No permission_callback
    register_rest_route('demo/v1', '/missing', ['methods' => 'POST', 'callback' => $cb]);

    // Public on purpose
    register_rest_route('demo/v1', '/open', ['methods' => 'POST', 'callback' => $cb,
        'permission_callback' => '__return_true']);

    // Any logged-in user
    register_rest_route('demo/v1', '/logged-in', ['methods' => 'POST', 'callback' => $cb,
        'permission_callback' => 'is_user_logged_in']);

    // Administrators (by capability)
    register_rest_route('demo/v1', '/admin', ['methods' => 'POST', 'callback' => $cb,
        'permission_callback' => function () { return current_user_can('manage_options'); }]);
});
```

| Route | Anonymous | Subscriber | Administrator |
|---|---|---|---|
| `/missing` | **200** | 200 | 200 |
| `/open` | 200 | 200 | 200 |
| `/logged-in` | 401 | **200** | 200 |
| `/admin` | 401 | 403 | 200 |

The authenticated requests used application passwords.

With `WP_DEBUG` on, WordPress logged that `demo/v1/missing` "is missing the required `permission_callback` argument". That is a `_doing_it_wrong()` notice, added in 5.5.0. The request still ran.

## Logged in is not the same as allowed

`is_user_logged_in` only asks whether there is an account. On a site with open registration, a store or a membership site, many people can have one. Check what the user is allowed to **do**.

When the route changes one particular record, check that record:

```php
register_rest_route('demo/v1', '/posts/(?P<id>\d+)/note', [
    'methods' => 'POST',
    'callback' => function () { return ['ran' => true]; },
    'permission_callback' => function (WP_REST_Request $request) {
        return current_user_can('edit_post', (int) $request['id']);
    },
]);
```

In the demo, an Author got **200** for their own post and **403** for an administrator's post.

## Where nonces fit

For requests from your own JavaScript that rely on the login cookie, send a `wp_rest` nonce in the `X-WP-Nonce` header. Without one, WordPress treats the request as anonymous. In the demo, a logged-in administrator's cookie with no nonce got **401** on `/admin`, but **200** on `/missing`.

A nonce is CSRF protection. It does not decide what a user may do, so you still need the capability check.

## Find weak routes on your site

This script lists non-GET routes whose check is missing or is `__return_true`. Put it in the WordPress root on a local or staging copy and run it with `php audit.php`. Do not leave it on a public server.

```php
<?php
if (PHP_SAPI !== 'cli') exit;
$_SERVER['HTTP_HOST'] = 'localhost'; // use your site's host
require __DIR__ . '/wp-load.php';

foreach (rest_get_server()->get_routes() as $route => $handlers) {
    foreach ($handlers as $handler) {
        $check = $handler['permission_callback'] ?? null;
        if (empty($check) || $check === '__return_true') {
            $methods = implode(',', array_keys($handler['methods']));
            if ($methods !== 'GET') {
                echo $methods, ' ', $route, ' => ', $check ?: 'MISSING', PHP_EOL;
            }
        }
    }
}
```

On the demo site it printed:

```text
POST /batch/v1 => MISSING
POST /demo/v1/missing => MISSING
POST /demo/v1/open => __return_true
```

A line in this list is something to **review**, not proof of a hole. `/batch/v1` is a WordPress core route that passes work on to other routes, and some public endpoints verify a signature inside the callback. Also review GET routes that return private data, and custom checks that always return `true`: this script catches neither.

## Checklist

1. Give every route a `permission_callback`.
2. Use `__return_true` only when anonymous access is intended.
3. Check a capability, and the specific object where there is one.
4. Test each route logged out and as a low-privilege user.

Related: [WordPress nonces and current_user_can](/lessons/2026-11-19-wordpress-nonces-current-user-can).

## Sources

- [WordPress: Adding Custom Endpoints](https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/)
- [WordPress: REST API Authentication](https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/)
- [WordPress: register_rest_route()](https://developer.wordpress.org/reference/functions/register_rest_route/)
- [WordPress 7.2 source: class-wp-rest-server.php](https://github.com/WordPress/WordPress/blob/7.2/wp-includes/rest-api/class-wp-rest-server.php)
