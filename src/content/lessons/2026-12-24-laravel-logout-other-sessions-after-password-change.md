---
categories: [PHP, Laravel]
title: "Changed Your Password in Laravel? Old Sessions May Still Be Logged In"
seoTitle: "Laravel Logout Other Devices After Password Change: AuthenticateSession, auth.session and logoutOtherDevices"
date: 2026-12-24
description: "In a Laravel 13.49 demo, a second session stayed logged in after a password change. One line, authenticateSessions(), fixed it, and logoutOtherDevices() did nothing without it."
summary: "In a Laravel 13.49.0 demo, changing the password did not log out a second session, although it did invalidate that device's remember-me cookie. Enabling the AuthenticateSession middleware made the second session fail with HTTP 401 on its next request. Auth::logoutOtherDevices() only had that effect with the middleware on."
tags: ["php", "laravel", "security", "sessions", "authentication"]
hero: "posts/laravel-logout-other-sessions-hero.webp"
heroAlt: "A glowing teal laptop with a closed padlock on a dark background, with broken links to two dim grey laptops whose padlocks are open"
---

*This lesson was drafted with AI assistance and checked against the Laravel 13.x docs and the laravel/framework 13.49.0 source. The results below come from a local Laravel 13.49.0 demo (PHP 8.4.23, database sessions, PHP's built-in server) run on 24 Dec 2026.*

**Quick answer**

- Changing a user's password does not, by itself, end their other logged-in sessions.
- Add `$middleware->authenticateSessions()` (or the `auth.session` route middleware). Each request then checks that the session still matches the current password hash.
- `Auth::logoutOtherDevices()` relies on that middleware.

## Why it matters

Someone changes their password because a laptop went missing, or because they think someone else is in their account. They expect the other person to be thrown out. If the other session stays valid, the password change has not done that job.

## What the demo showed

Two clients, A and B, logged in as the same user. A changed the password:

```php
$request->user()->update(['password' => Hash::make($request->input('password'))]);
```

(The demo route skips validation to stay short. A real one should require the current password and validate the new one.)

| After A changes the password | Middleware off | Middleware on |
|---|---|---|
| A, next request | 200 | 200 |
| B, with its session cookie | **200** | 401 |
| B, with only its remember-me cookie | 401 | 401 |

So the remember-me cookie stopped working on its own, because Laravel compares the password hash stored in that cookie. The ordinary session was not checked until the middleware was enabled.

## The fix

For the whole `web` group, in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->authenticateSessions();
})
```

Or only on chosen routes, as the Laravel docs show:

```php
Route::middleware(['auth', 'auth.session'])->group(function () {
    // account pages, admin, billing...
});
```

With the route version, a stale session can still use any protected route you left outside the group.

The other session is not removed at the moment you save the new password. It is rejected the next time it makes a request through the middleware.

## A "log out my other devices" button

To sign out other devices **without** changing the password:

```php
$request->validate(['password' => ['required', 'current_password']]);

Auth::logoutOtherDevices($request->input('password'));
```

It takes the user's current password and rehashes it, so the stored hash changes. In the demo:

| After A calls `logoutOtherDevices` | A | B |
|---|---|---|
| Middleware off | 200 | **200** (nothing happened) |
| Middleware on | 200 | 401 |

The call succeeds either way, so a missing middleware is easy to overlook.

## Turning it on for an existing app

In 13.49.0, `login()` already writes a password hash into the session, even with the middleware off. In the demo, B logged in with the middleware off, A changed the password, and only then was the middleware enabled: B got 401. Older Laravel versions may behave differently, so test yours.

## What it does not cover

This middleware checks **session** logins. API tokens, such as Sanctum personal access tokens, are separate: revoke them yourself if a password change should cut them off, for example with `$user->tokens()->delete()`.

## Test it on your app

1. Log in on two different browsers.
2. Change the password in the first.
3. Refresh a protected page in the second. It should ask you to log in.
4. Repeat for your password **reset** flow.

Related: [session security and cookies](/lessons/2026-11-09-php-laravel-session-security-cookies-regeneration) and [password reset poisoning](/lessons/2026-12-23-laravel-password-reset-host-header-poisoning-trusthosts).

## Sources

- [Laravel 13.x: Invalidating Sessions on Other Devices](https://laravel.com/docs/13.x/authentication#invalidating-sessions-on-other-devices)
- [laravel/framework 13.49.0: AuthenticateSession.php](https://github.com/laravel/framework/blob/v13.49.0/src/Illuminate/Session/Middleware/AuthenticateSession.php)
- [laravel/framework 13.49.0: SessionGuard.php](https://github.com/laravel/framework/blob/v13.49.0/src/Illuminate/Auth/SessionGuard.php)
- [Laravel 13.x: Sanctum, revoking tokens](https://laravel.com/docs/13.x/sanctum#revoking-tokens)
