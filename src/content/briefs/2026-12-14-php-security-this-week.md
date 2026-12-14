---
categories: [PHP, Laravel, Symfony, Security]
title: "PHP security this week (7 – 14 Dec 2026)"
date: 2026-12-14
description: "Two Carbon DoS fixes (3.15.2) in a package nearly every Laravel app installs, a critical Spiral session path traversal, a Sylius PayPal webhook token leak, a Snipe-IT tenant-isolation regression and a Laravel Forum stored XSS."
tags: [php, laravel, symfony, carbon, spiral, sylius, composer, weekly]
severity: High
---

*PHP Hub security brief · 14 Dec 2026 · Severity: High (one Critical in the Spiral framework; nothing reported as exploited)*

*Covers 7 – 14 Dec 2026 (IST). Sources: GitHub Security Advisories (Composer ecosystem), GitHub release data, laravel/framework composer.json files, CISA KEV (catalog 2026.12.11), php.net releases, WordPress.org release news. Versions and severities are exactly as the sources list them. Checked 14 Dec 2026.*

*A note on dates: these advisories were published this week, but most of the fixed releases shipped earlier (Kimai 10 Jun, Spiral 13 Jul, Laravel Forum 14 Jul, AdminNeo 20 Jul, Sylius PayPal plugin 21 Jul, Snipe-IT 30 Sep, Carbon 2 Dec). If you updated recently, you may already be covered. Run `composer audit` to check.*

**The short version:** A quiet-ish week. The one most Laravel developers should look at is **Carbon 3.15.2**: every laravel/framework release from 9.x to 13.x requires `nesbot/carbon`, so it is in nearly every Laravel app. You are only exposed if your code passes user-supplied strings to the affected Carbon methods, and apps stuck on Carbon 2 (Laravel 9 and 10) have no patched Carbon release to move to (details below). If you use Spiral, Sylius's PayPal plugin, Snipe-IT or riari/laravel-forum, update those too. None of this week's PHP items are reported as exploited, and no PHP or WordPress product was added to CISA KEV this week. There's no new core PHP release (the last was 19 Nov). WordPress 7.2 came out on 8 Dec, but it's a feature release, not a security release, and I didn't do a separate WPScan plugin pass. Five items.

---

## 1. Carbon — two CPU-exhaustion (DoS) bugs (CVE-2026-141398, CVE-2026-140253)

- **What it is:** `isoFormat()`/`translatedFormat()` take quadratic time on long format strings, and `CarbonInterval::fromString()` (and `parseFromLocale()`) take quadratic time on long duration strings. It only matters if users can supply the format or duration string, for example a "custom date format" setting or a free-text duration field. Fixed formats written by the developer are not affected.
- **Affected / fixed:** `nesbot/carbon` >= 2.0.0 (isoFormat) and >= 1.25.0 (fromString), up to 3.15.1. **Fixed in 3.15.2.** The advisories list no patched Carbon 2.x release (the latest 2.x release is 2.73.0, from Feb 2025).
- **Does this reach your Laravel app?** Every laravel/framework line from 9.x to 13.x requires Carbon: 9.x needs `^2.62.1`, 10.x `^2.67`, 11.x `^2.72.6|^3.8.4`, 12.x and 13.x `^3.8.4`. So Laravel 12 and 13 can update to 3.15.2, and Laravel 11 can if it is on Carbon 3. Laravel 9 and 10 are locked to Carbon 2, so `composer update` can't reach the fix there. Use the mitigations below, and treat it as one more reason to plan the framework upgrade.
- **Severity:** Moderate (GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** where your Laravel and Carbon versions allow it, run `composer update nesbot/carbon --with-all-dependencies` to 3.15.2+. Otherwise, and until you can, cap the length of user-chosen formats or allow-list them (the advisory notes a real format is under 100 characters), and cap duration input length.
- **Sources:** [GHSA-2v85-79j8-g549](https://github.com/advisories/GHSA-2v85-79j8-g549), published 10 Dec 2026, 5:32 AM IST; [GHSA-5m4p-gmwq-gpww](https://github.com/advisories/GHSA-5m4p-gmwq-gpww), 10 Dec 2026, 5:32 AM IST.

## 2. Spiral Framework — session id path traversal → arbitrary file write (CVE-2026-77402)

- **What it is:** The session id validator accepted every string (a `preg_match() !== false` check), and the default file session handler built the file path from the `sid` cookie without containment. An unauthenticated request could write session files outside the session directory.
- **Affected / fixed:** `spiral/framework` and `spiral/session` < 3.13.1 and >= 3.14.0, < 3.17.1. **Fixed in 3.13.1 and 3.17.1.**
- **Severity:** Critical (GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update spiral/framework spiral/session --with-all-dependencies`. If you can't upgrade right away, the advisory's workaround is `session.use_strict_mode=1` in php.ini.
- **Source:** [GHSA-c84m-p8px-4wpx](https://github.com/advisories/GHSA-c84m-p8px-4wpx), published 11 Dec 2026, 5:57 AM IST.

## 3. Sylius PayPal plugin — PayPal access token leak + SSRF via refund webhook (CVE-2026-97388)

- **What it is:** The refund webhook (`POST /paypal-webhook/api/`) didn't check that requests came from PayPal. It fetched a URL taken from the request body and attached the store's PayPal access token, so an unauthenticated attacker could capture the token and use the server as an SSRF proxy. The advisory also says a forged response could make the plugin mark a matching local payment as refunded and issue a real PayPal refund with the merchant's own credentials, a direct financial loss.
- **Affected / fixed:** `sylius/paypal-plugin` < 1.7.9 and >= 2.0.0, < 2.0.11. **Fixed in 1.7.9 and 2.0.11.**
- **Severity:** High (GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update sylius/paypal-plugin`. As a precaution (our advice, not from the advisory), rotate your PayPal API credentials from the PayPal developer dashboard after updating, compare your recent refunds with PayPal's records, and check your access logs for unexpected requests to `/paypal-webhook/api/`. The advisory also gives a service-decorator workaround if you can't update yet.
- **Source:** [GHSA-68x5-h4fj-7x4j](https://github.com/advisories/GHSA-68x5-h4fj-7x4j), published 9 Dec 2026, 2:49 AM IST.

## 4. Snipe-IT — tenant isolation bypass for users with no company (CVE-2026-130175)

- **What it is:** A regression in v8.7.0 lets any active user with no company membership pass the per-item company access check for items belonging to *any* company when Full Multiple Company Support is on. This brings back an older cross-company bug (GHSA-jqgw-vpjc-86fc, CVE-2026-85616). Per the advisory, the demonstrated impact is deleting other companies' pending checkout acceptances and triggering reminder emails to their users, on default settings (FMCS on, "null company is floater" off).
- **Affected / fixed:** `snipe/snipe-it` >= 8.7.0, < 8.8.0. **Fixed in 8.8.0.**
- **Severity:** High (GitHub). Needs a logged-in user.
- **Exploited in the wild:** Not reported.
- **What to do:** Upgrade Snipe-IT to 8.8.0+ (follow Snipe-IT's normal upgrade steps), and review users who have no company assigned.
- **Source:** [GHSA-8hq6-r8cw-gqwh](https://github.com/advisories/GHSA-8hq6-r8cw-gqwh), published 12 Dec 2026, 5:53 AM IST.

## 5. Laravel Forum (riari/laravel-forum) — stored XSS in the moderation queue (CVE-2026-77515)

- **What it is:** In the `blade-tailwind` UI preset, posts to moderated categories are printed unescaped (`{!! !!}`) in the Pending Approval views, so a regular user's script runs in the moderator's browser.
- **Affected / fixed:** 7.0.3 → **fixed in 7.0.4**; 8.0.0 – 8.0.1 → **fixed in 8.0.2**.
- **Severity:** Moderate (GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update riari/laravel-forum`. If you published (copied) the preset views into your app, re-publish them or change those two lines to escaped output, because updating the package won't touch your copies.
- **Source:** [GHSA-xwh8-95w6-jjqc](https://github.com/advisories/GHSA-xwh8-95w6-jjqc), published 11 Dec 2026, 5:50 AM IST.

**Also this week (smaller):** Kimai DQL injection in search, fixed in 2.60.0 ([GHSA-9cxw-hp3c-637x](https://github.com/advisories/GHSA-9cxw-hp3c-637x), 8 Dec 2026, 4:25 AM IST), and an AdminNeo `X-Forwarded-Prefix` open redirect, fixed in 5.5.1 ([GHSA-r2r4-v3vq-qv2g](https://github.com/advisories/GHSA-r2r4-v3vq-qv2g), 12 Dec 2026, 3:46 AM IST).

---

**Quick check for any project:** run `composer audit`, update, run your tests, and commit the updated `composer.lock`.

## Need a security audit?

Want a second pair of eyes on your PHP/Laravel app? See [/services](/services) and get in touch via [/contact](/contact).
