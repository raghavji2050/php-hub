---
categories: [PHP, Laravel]
title: "Laravel Password Reset Poisoning: The Host Header, trustHosts and APP_URL"
seoTitle: "Laravel Host Header Injection: Password Reset Link Poisoning, trustHosts, trustProxies and URL::useOrigin"
date: 2026-12-23
description: "Laravel builds the password reset link from the incoming request's host unless you restrict it. A Laravel 13.49 demo shows a poisoned link, what trustHosts and URL::useOrigin change, and two settings that quietly undo your protection."
summary: "In a Laravel 13.49.0 demo, a request with Host: evil.example produced a reset email linking to evil.example. trustHosts() answered that request with HTTP 400, but it does nothing when APP_ENV is local. Trusting every proxy let X-Forwarded-Host poison the link too. Restrict hosts at the web server and in Laravel, or pin the link origin with URL::useOrigin."
tags: ["php", "laravel", "security", "password-reset", "host-header"]
hero: "posts/laravel-password-reset-host-header-hero.webp"
heroAlt: "A glowing amber envelope at a fork between two paths on a dark background, one path leading to a teal shield gate and the other fading into shadow"
---

*This lesson was drafted with AI assistance and checked against the Laravel 13.x docs and the laravel/framework 13.49.0 source. The results below come from a local Laravel 13.49.0 demo (PHP 8.4.23, PHP's built-in server, log mailer) run on 23 Dec 2026. All domains are example names.*

**Quick answer**

- By default Laravel uses the request's `Host` header when it builds absolute URLs, including the password reset link.
- An attacker can request a reset **for someone else's email** with their own host. The real user receives a real token inside a link to the attacker's domain.
- `$middleware->trustHosts()` rejects unknown hosts. It is **skipped when `APP_ENV=local`** and in unit tests.
- `trustProxies(at: '*')` also trusts `X-Forwarded-Host` from anyone who can reach the app.

## Why the link follows the request

The default `ResetPassword` notification builds the link like this:

```php
return url(route('password.reset', [
    'token' => $this->token,
    'email' => $notifiable->getEmailForPasswordReset(),
], false));
```

`route(..., false)` gives a relative path, and `url()` puts the current request's root in front of it. The Laravel docs say it directly: Laravel responds to all requests whatever the `Host` header says, and uses that value when generating absolute URLs during a web request.

## The demo

The app had `APP_ENV=production` and `APP_URL=https://shop.example`. A demo route called `Password::sendResetLink()` for one user. It was a GET route only to keep the curl command short; do not ship that.

```bash
curl -H 'Host: evil.example' http://127.0.0.1:8765/demo/forgot
```

The mail log contained (token trimmed):

```text
http://evil.example/reset-password/87ce27791cee...
```

If the user clicks it, the token goes to `evil.example`. Whether an outside request with a fake host reaches your app depends on your web server and proxy setup, so test your own.

## Fix 1: trust only your hosts

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: false);
})
```

With no `at` argument, the trusted host comes from `APP_URL`. Results from the demo:

| Request host | Result |
| --- | --- |
| `evil.example` | HTTP 400, no reset link |
| `shop.example` | HTTP 200, link on `shop.example` |
| `x.shop.example` | HTTP 400, no reset link |

By default subdomains of `APP_URL` are trusted too. Keep that only if you use them and control them all. To list hosts yourself, pass patterns. They are regular expressions, so anchor them:

```php
$middleware->trustHosts(at: ['^shop\.example$', '^admin\.shop\.example$'], subdomains: false);
```

Include every hostname that must work, such as health checks.

## Trap 1: it is off in local

We changed only `APP_ENV` to `local` and sent `Host: evil.example` again. We got HTTP 200 and a link to `evil.example`. This is intended: the middleware skips the check in the `local` environment and while running unit tests.

So a public staging or demo server left on `APP_ENV=local` is not protected, and testing this on your laptop will not show the 400.

## Trap 2: trusting every proxy

With no proxy trusted, `X-Forwarded-Host: evil.example` was ignored and the link stayed on `shop.example`. After adding `$middleware->trustProxies(at: '*');` the same request produced:

```text
http://evil.example/reset-password/18d47c6b84f2...
```

Adding `trustHosts()` on top turned it into HTTP 400. Still, list your real proxy addresses where you can, and use `'*'` only when nothing can reach the app except through the proxy. If you do not need the forwarded host, leave it out with the `headers` argument of `trustProxies`.

## Fix 2: pin the link origin

You can also stop URL generation from following the request at all:

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Support\Facades\URL;

public function boot(): void
{
    URL::useOrigin(config('app.url'));
}
```

With only this in place, `Host: evil.example` returned HTTP 200 and the link pointed to `shop.example`. Two things to know:

- The link began with `http://` because our local request was HTTP, even though `APP_URL` was HTTPS. The scheme is decided separately, so make sure Laravel sees HTTPS (or use `URL::forceHttps()`).
- Do not use this as is on apps that serve several domains, such as multi-tenant apps. Build those links from a list of domains you trust.

## Checklist

1. Make the web server answer only for your real host names (a default catch-all that rejects the rest).
2. Add `trustHosts()`, and set `APP_URL` correctly.
3. Run public servers with `APP_ENV=production` (or any value other than `local`).
4. Name your trusted proxies.
5. After deploying, send a request with a fake `Host` to your own site and confirm it is rejected.

Related: [signed URLs](/lessons/2026-11-17-laravel-signed-urls-temporary-signature), [login rate limiting](/lessons/2026-11-12-laravel-login-rate-limiting-throttle-fortify) and [secure random tokens](/lessons/2026-11-10-secure-random-tokens-php-laravel-random-bytes).

## Sources

- [Laravel 13.x: Configuring Trusted Hosts and Proxies](https://laravel.com/docs/13.x/requests#configuring-trusted-hosts)
- [laravel/framework 13.49.0: TrustHosts.php](https://github.com/laravel/framework/blob/v13.49.0/src/Illuminate/Http/Middleware/TrustHosts.php)
- [laravel/framework 13.49.0: ResetPassword.php](https://github.com/laravel/framework/blob/v13.49.0/src/Illuminate/Auth/Notifications/ResetPassword.php)
- [OWASP: Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
