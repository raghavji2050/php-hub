---
categories: [PHP, Laravel]
title: "CORS in Laravel: Safe allowed_origins and supports_credentials in config/cors.php"
seoTitle: "Laravel CORS Configuration: allowed_origins, supports_credentials and Origin Pattern Mistakes"
date: 2026-12-07
description: "Laravel's HandleCors middleware answers cross-origin requests from config/cors.php. Learn which settings are safe for a public API, why allowed_origins '*' plus supports_credentials true lets any website read logged-in users' data, and how to write origin lists and patterns that can't be bypassed."
summary: "Keep '*' only for public, cookie-free APIs. The moment you turn on supports_credentials (Sanctum SPA auth), list exact origins, avoid loose wildcards like https://*example.com, anchor every regex in allowed_origins_patterns, and remember CORS is not authentication."
tags: ["php", "laravel", "cors", "api", "sanctum", "security", "best-practices"]
hero: "posts/laravel-cors-hero.webp"
heroAlt: "A small wooden gatehouse model with a raised barrier arm on a dark desk at night, three brass name plates lined up on a guest list card in front of it and one stray plate lying outside the card, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 12 docs, the `config/cors.php` file shipped in laravel/framework 12.x, the fruitcake/php-cors source and MDN. Every header result below was produced by running fruitcake/php-cors v1.4.0 (the library behind Laravel's `HandleCors` middleware) on PHP 8.4.23.*

Quick answer: CORS decides which **other websites** may read your API's responses in a browser. Allowing every origin (`'*'`) is fine for a public API that uses no cookies. It becomes dangerous the moment you also set `supports_credentials` to `true`: then any site can make a logged-in user's browser call your API **and read the answer**.

## How Laravel handles CORS

Laravel includes the `HandleCors` middleware in the global middleware stack and answers `OPTIONS` preflight requests automatically. To change the defaults, publish the config file:

```bash
php artisan config:publish cors
```

The file Laravel 12 ships looks like this:

```php
// config/cors.php (framework default)
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['*'],
    'allowed_origins' => ['*'],
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => 0,
    'supports_credentials' => false,
];
```

Only requests whose path matches `paths` get CORS headers. Under the hood the middleware uses the [fruitcake/php-cors](https://github.com/fruitcake/php-cors) package.

## What the settings actually send

Here is what php-cors returns for a request from `https://evil.example` (an attacker's site) with different configs:

| Config | Response headers |
|---|---|
| `allowed_origins => ['*']`, credentials `false` | `Access-Control-Allow-Origin: *`, no credentials header |
| `allowed_origins => ['*']`, credentials `true` | `Access-Control-Allow-Origin: https://evil.example` **and** `Access-Control-Allow-Credentials: true` |
| explicit list, credentials `true` | no CORS headers, so the browser blocks the read |

The first row is safe for public data: browsers refuse to send cookies to a `*` response ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS#credentialed_requests_and_wildcards)). The second row is the trap. Because the spec forbids `*` with credentials, the library **echoes back whatever Origin the request sent**, so every website on the internet is now trusted with your users' cookies. The same config also answers `Origin: null` (sent by sandboxed iframes and some redirects) with `null` plus credentials.

## When you need credentials (Sanctum SPA)

Sanctum's SPA authentication uses cookies, and its docs tell you to set `supports_credentials` to `true` and turn on `withCredentials` in Axios. That is fine, as long as you also replace the `'*'`:

```php
// config/cors.php
'paths' => ['api/*', 'sanctum/csrf-cookie', 'login', 'logout'],

'allowed_origins' => array_filter(explode(',', env('CORS_ALLOWED_ORIGINS', ''))),
// .env: CORS_ALLOWED_ORIGINS=https://app.example.com,https://admin.example.com

'supports_credentials' => true,
```

Use full origins: scheme, host and port if it isn't the default (`http://localhost:5173` for a Vite dev server). No trailing slash or path, because the browser's `Origin` header never has one. After changing config in production, rebuild the cache with `php artisan config:cache`.

## Mistake 1: a loose wildcard

php-cors turns a `*` inside an origin into "match anything". So:

- `https://*example.com` matches `https://evilexample.com` (tested: allowed, with credentials)
- `https://*.example.com` does not match `https://evilexample.com`, but does match `https://shop.example.com`

Always keep the dot: `https://*.example.com`. And only use it if you really control every subdomain. A forgotten subdomain pointing at a third-party service you no longer use is then trusted too.

## Mistake 2: an unanchored regex

Entries in `allowed_origins_patterns` are passed straight to `preg_match()`. A pattern without `^` and `\z` matches anywhere in the string:

```php
// BAD: matches https://example.com.evil.net (tested: allowed, with credentials)
'allowed_origins_patterns' => ['#example\.com#'],

// GOOD: whole origin, https only, one subdomain label
'allowed_origins_patterns' => ['#^https://[a-z0-9-]+\.example\.com\z#'],
```

Escape every dot, anchor both ends, and prefer an explicit list over a pattern whenever the list is short.

## Mistake 3: treating CORS as security for the API

CORS only controls what a **browser** lets JavaScript read. `curl`, Postman, mobile apps and server-side scripts ignore it completely. It does not replace:

- authentication and authorization on every route (see [Stop IDOR in Laravel](/lessons/2026-11-25-laravel-idor-policies-authorization))
- CSRF protection for cookie-based requests (see [Laravel CSRF protection](/lessons/2026-11-05-laravel-csrf-protection-tokens-exceptions-spa))
- rate limiting (see [Rate limiting login in Laravel](/lessons/2026-11-12-laravel-login-rate-limiting-throttle-fortify))

## Quick test from the terminal

Send a fake Origin and look at what comes back:

```bash
curl -s -o /dev/null -D - https://your-app.test/api/user \
  -H "Origin: https://evil.example" | grep -i '^access-control'
```

If you see `Access-Control-Allow-Origin: https://evil.example` together with `Access-Control-Allow-Credentials: true`, fix `config/cors.php` before anything else.

## Checklist

- [ ] `config/cors.php` is published and reviewed (not left at defaults by accident)
- [ ] `'*'` origins only on public, cookie-free APIs
- [ ] With `supports_credentials => true`, origins are an explicit list from env
- [ ] No wildcard without the dot (`https://*.example.com`, never `https://*example.com`)
- [ ] Every `allowed_origins_patterns` regex is anchored with `^` and `\z` and escapes dots
- [ ] `paths` covers only the routes that need cross-origin access
- [ ] A curl with a fake `Origin` does not get echoed back with credentials

**How it's asked in interviews:** "Why can't you use `Access-Control-Allow-Origin: *` with cookies, and what goes wrong if you reflect the Origin header?" Browsers forbid `*` with credentials; reflecting any Origin with `Allow-Credentials: true` lets any site read authenticated responses, so you must allow-list exact origins.

**Where it applies in real work:** Laravel APIs behind React/Vue/Next SPAs, Sanctum cookie auth, admin panels on a separate subdomain, and mobile-plus-web backends. If you'd like a second pair of eyes on your API config, see [PHP Hub services](/services). Related: [Security headers middleware in Laravel](/lessons/2026-11-24-laravel-security-headers-middleware).

## Sources

- Laravel 12: [Routing: Cross-Origin Resource Sharing (CORS)](https://laravel.com/docs/12.x/routing#cors), [Sanctum: SPA authentication, CORS and cookies](https://laravel.com/docs/12.x/sanctum#cors-and-cookies), [Configuration caching](https://laravel.com/docs/12.x/configuration#configuration-caching)
- laravel/framework 12.x: [config/cors.php](https://github.com/laravel/framework/blob/12.x/config/cors.php), [HandleCors middleware](https://github.com/laravel/framework/blob/12.x/src/Illuminate/Http/Middleware/HandleCors.php)
- [fruitcake/php-cors CorsService.php](https://github.com/fruitcake/php-cors/blob/master/src/CorsService.php) (v1.4.0)
- MDN: [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), [Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin)
- PortSwigger Web Security Academy: [CORS vulnerabilities](https://portswigger.net/web-security/cors)
