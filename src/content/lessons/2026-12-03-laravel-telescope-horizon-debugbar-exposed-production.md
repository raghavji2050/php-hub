---
categories: [Laravel, Security]
title: "Laravel Telescope, Horizon and Debugbar Exposed in Production: Lock Them Down"
seoTitle: "Is /telescope or /horizon Public on Your Laravel Site? How to Check and Lock It Down"
date: 2026-12-03
description: "Telescope, Horizon and Debugbar are great in development, but on a live site they can show requests, queries, jobs and config to anyone. Learn how to check from outside, why APP_ENV matters, how to set the viewTelescope and viewHorizon gates, and how to keep Debugbar out of production."
summary: "Telescope and Horizon dashboards are open to everyone in the local environment, so a production server running with APP_ENV=local makes them public. Debugbar leaks request data by design. Check /telescope, /horizon and /_debugbar from outside, set APP_ENV=production and APP_DEBUG=false, define the viewTelescope and viewHorizon gates, install Telescope and Debugbar as dev-only packages, and rotate anything that may have been seen."
tags: ["laravel", "security", "telescope", "horizon", "debugbar", "hardening", "deployment"]
hero: "posts/telescope-horizon-debugbar-hero.webp"
heroAlt: "Small brass telescope on a dark slate desk next to a closed wooden window shutter fastened with a brass padlock, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 12.x Telescope and Horizon documentation and the Laravel Debugbar README.*

Quick answer: open `/telescope`, `/horizon` and `/_debugbar` on your live site in a private window. If any of them shows a dashboard or data instead of `403`/`404`, fix `APP_ENV`, set the dashboard gates, and keep debug tools out of production.

This continues the exposed-surface series after [leftover installer scripts](/lessons/2026-12-01-leftover-installer-setup-scripts-install-php-phpinfo) and the [exposed .git directory](/lessons/2026-12-02-exposed-git-directory-php-sites-detect-block-rotate).

## Why these tools are risky on a live site

- **Telescope** records incoming requests, exceptions, log entries, database queries, queued jobs, mail, notifications, cache operations, scheduled tasks and dumps ([Laravel docs: Telescope](https://laravel.com/docs/12.x/telescope)). On a live site that can include user emails, request bodies and internal URLs.
- **Horizon** is the dashboard for Redis queues: throughput, runtime, failures and the jobs themselves ([Laravel docs: Horizon](https://laravel.com/docs/12.x/horizon)). Job data often includes customer details, and the dashboard can also retry failed jobs.
- **Debugbar** shows queries with bindings, routes, views, logs and more. Its README says plainly: use it only in development, because on a public site "it will leak information from stored requests (by design)" ([Laravel Debugbar README](https://github.com/fruitcake/laravel-debugbar)).

## The trap: APP_ENV=local on a server

The Telescope and Horizon docs both say that by default the dashboard is only reachable in the `local` environment, and that in other environments access is controlled by a gate (`viewTelescope` / `viewHorizon`) in the published service provider.

So if a production server runs with `APP_ENV=local` (a copied `.env`, a quick setup that was never finished), the gate isn't used and the dashboard is open. The Telescope docs warn about exactly this: change `APP_ENV` to `production` in production, "otherwise, your Telescope installation will be publicly available."

## Step 1: check from outside

For each Laravel site you own or are authorised to test:

```bash
SITE=https://example.com
for p in telescope horizon _debugbar/open; do
  printf '%s  /%s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$SITE/$p")" "$p"
done
```

You want `403` or `404`. A `200` needs a closer look (some sites return `200` for every URL, so check the page in a private browser window). Also view the source of a normal page: if you see Debugbar's toolbar or scripts, it's enabled for everyone.

`/_debugbar` is Debugbar's default route prefix (`DEBUGBAR_ROUTE_PREFIX` in `config/debugbar.php`); Telescope and Horizon may use a custom path, so check `config/telescope.php` and `config/horizon.php` too.

## Step 2: fix the environment

In the production `.env`:

```dotenv
APP_ENV=production
APP_DEBUG=false
```

Then run `php artisan config:cache` again if you cache config. Debugbar is only enabled when `APP_DEBUG` is `true` and the environment is not `production` or `testing`, according to its README, so this alone turns it off, unless someone set `DEBUGBAR_FORCE_ALLOW_ENABLE=true`. Search your `.env` for that and remove it. The [secrets and debug mode lesson](/lessons/2026-11-21-laravel-secrets-env-app-key-debug-mode) covers why `APP_DEBUG=true` is dangerous on its own.

## Step 3: set real gates for Telescope and Horizon

If you need the dashboards in production, restrict them in `app/Providers/TelescopeServiceProvider.php` and `app/Providers/HorizonServiceProvider.php`. The published gate allows a list of emails; keep it short and use your real admin accounts:

```php
protected function gate(): void
{
    Gate::define('viewHorizon', function ($user) {
        return in_array($user->email, [
            'admin@your-company.example',
        ], true);
    });
}
```

Do the same for `viewTelescope`. Better still, check a role or permission your app already has instead of hard-coded emails, and make sure the people on the list use strong passwords and two-factor login.

## Step 4: keep dev-only tools out of production

- **Debugbar:** the README recommends installing it only for development: `composer require fruitcake/laravel-debugbar --dev`. (The package was renamed from `barryvdh/laravel-debugbar`.) Then deploy with `composer install --no-dev`, so it isn't even on the server.
- **Telescope:** if you only use it locally, follow the docs' "Local Only Installation": install with `--dev`, remove `TelescopeServiceProvider` from `bootstrap/providers.php`, register it in `AppServiceProvider::register()` only when `$this->app->environment('local')`, and add `laravel/telescope` to `dont-discover` in `composer.json`.
- **Telescope in production on purpose:** keep the default filter, which records everything locally but only exceptions, failed jobs, scheduled tasks, slow queries and tagged entries elsewhere, and keep `hideSensitiveRequestDetails()`, which hides `_token` and cookie/CSRF headers outside local. Set up pruning (`telescope:prune`) so old data doesn't pile up. You can also switch it off with `TELESCOPE_ENABLED=false`.
- **Horizon** is a production tool; it just needs the gate from Step 3.

## Step 5: if it was open, assume data was seen

- Check web server logs for requests to `/telescope`, `/horizon` and `/_debugbar` to see when and from where.
- Rotate anything that could have shown up in recorded requests, queries, mail or job data: API keys, webhook secrets, password-reset links, session cookies (force logouts by rotating sessions).
- Clear old Telescope entries (`telescope:clear` or `telescope:prune`).
- If personal data was exposed, follow your privacy and breach-reporting duties. The [logging without leaking PII lesson](/lessons/2026-11-22-php-laravel-logging-without-leaking-pii) helps reduce what gets recorded in the first place.

## Checklist

- [ ] `/telescope`, `/horizon` and `/_debugbar` return `403`/`404` from a logged-out browser
- [ ] Production `.env` has `APP_ENV=production` and `APP_DEBUG=false`
- [ ] No `DEBUGBAR_FORCE_ALLOW_ENABLE=true`
- [ ] `viewTelescope` and `viewHorizon` gates limited to real admins
- [ ] Debugbar (and local-only Telescope) installed with `--dev`; deploys use `composer install --no-dev`
- [ ] Logs checked and secrets rotated if anything was open

**How it's asked in interviews:** "Telescope is reachable on production without logging in. Why, and what do you fix?" Usually `APP_ENV` isn't `production`, so the local-only rule lets everyone in. Fix the env, define the gate, make it dev-only if you don't need it live, and rotate anything it recorded.

**Where it applies in real work:** client handovers, staging servers that became production, and every Laravel security audit. If you'd like a second pair of eyes on a live site, see [PHP Hub services](/services) for authorised cleanup and audits.

More security lessons: [Exposed surface checklist](/exposed-surface) · [Laravel security guide](/laravel-security).

## Sources

- Laravel 12.x docs: [Telescope](https://laravel.com/docs/12.x/telescope) (Local Only Installation, Dashboard Authorization, `APP_ENV` warning, filtering, pruning)
- Laravel 12.x docs: [Horizon](https://laravel.com/docs/12.x/horizon) (Dashboard Authorization, `viewHorizon` gate)
- [Laravel Debugbar README](https://github.com/fruitcake/laravel-debugbar) (development-only caution, `--dev` install, `APP_DEBUG`/environment rule, `DEBUGBAR_FORCE_ALLOW_ENABLE`) and its [config/debugbar.php](https://github.com/fruitcake/laravel-debugbar/blob/master/config/debugbar.php) (`_debugbar` route prefix)
