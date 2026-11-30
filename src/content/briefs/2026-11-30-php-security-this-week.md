---
categories: [PHP, Laravel, Security]
title: "PHP security this week (23–30 Nov 2026)"
date: 2026-11-30
description: "Four PHP advisories worth a look: Drupal core installer takeover (on CISA KEV, exploited), Livewire PowerGrid SQL injection, TastyIgniter admin RCE fixes, and CakePHP TwigView file-read/deserialization fixes."
tags: [php, laravel, drupal, livewire, cakephp, composer, weekly]
severity: Critical
---

*PHP Hub security brief · 30 Nov 2026 · Severity: Critical (Drupal only; the rest apply to their packages only)*

*Covers 23–30 Nov 2026 (IST). Sources: Drupal.org security advisories, CISA KEV (catalog 2026.11.27), GitHub Security Advisories (Composer ecosystem). Versions and scores are exactly as the sources list them. Checked 30 Nov 2026.*

**The short version:** if you run Drupal, patch today — the installer bug is being exploited. Everything else is package-specific: no new core PHP, Laravel framework or Symfony advisory showed up this week. I didn't do a separate WordPress/WPScan pass this week, so no WordPress items are listed. Four items, not five.

---

## 1. Drupal core — installer site takeover (CVE-2026-136716 / SA-CORE-2026-019) ⚠️ exploited

- **What it is:** Sites left in an unusual or incomplete install state can still be taken over via `install.php`, even after last week's fix (SA-CORE-2026-017 / CVE-2026-132165, installer RCE). The UI doesn't show whether a site is in this state.
- **Affected:** `<10.6.23 || >= 11.0.0 <11.3.23 || >=11.4.0 <11.4.14`. **Fixed:** 10.6.23, 11.3.23, 11.4.14. (11.2.x and below, 10.5.x and below, 8 and 9 are end-of-life.)
- **Severity:** Drupal rates it **Highly critical (21/25)**. SA-CORE-2026-017 was Highly critical (20/25).
- **Exploited in the wild:** **Yes.** Drupal says it is being exploited; CISA added CVE-2026-136716 to KEV on 27 Nov 2026 and CVE-2026-132165 on 24 Nov 2026. Drupal says 017 was exploited on live sites as early as 20 Nov 2026, 12:30 AM IST (19 Nov, 19:00 UTC).
- **What to do:**
  1. `composer update drupal/core-recommended --with-all-dependencies` to the fixed version for your branch.
  2. Run `update.php` (or `drush updb`) — an update hook must run to fix sites in the bad state.
  3. Secure the installer (block `install.php` at the web server). SA-CORE-2026-017 also notes some exploit paths are mitigated if the web server cannot write to `settings.php`.
  4. Check logs for changes to/by user 1, confirm user 1's email is yours, and consider resetting its password.
- **Sources:** [SA-CORE-2026-019](https://www.drupal.org/sa-core-2026-019), 25 Nov 2026; [SA-CORE-2026-017](https://www.drupal.org/sa-core-2026-017), 18 Nov 2026; [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), added 24 and 27 Nov 2026.

## 2. Livewire PowerGrid (Laravel) — SQL injection via `sortDirection` (CVE-2026-65971 / GHSA-7fgc-3h6c-698r)

- **What it is:** The public Livewire property `sortDirection` goes straight into a raw `ORDER BY` without an asc/desc whitelist, so it can be abused through `POST /livewire/update`.
- **Affected:** `power-components/livewire-powergrid` >= 6.0.0, < 6.10.4. **Fixed:** 6.10.4.
- **Severity:** High; CVSS v3.1 7.6 (as listed by GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update power-components/livewire-powergrid`. In your own Livewire components, whitelist any public property that ends up in SQL.
- **Source:** [GHSA-7fgc-3h6c-698r](https://github.com/advisories/GHSA-7fgc-3h6c-698r), published 26 Nov 2026, 1:14 AM IST.

## 3. TastyIgniter (Laravel-based) — admin-level RCE and path traversal (CVE-2026-69179, CVE-2026-69178, CVE-2026-69181, CVE-2026-69177)

- **What it is:** An admin could upload a `.htaccess` via the media manager (RCE), inject server-side template code in mail templates (RCE), write files outside `media/uploads/` (path traversal), or store XSS via upload. All need an admin account.
- **Affected:** `tastyigniter/tastyigniter` < 4.3.1. **Fixed:** 4.3.1.
- **Severity:** Two critical (CVSS v3.1 9.1), one high (7.6), one medium (6.8), as listed by GitHub.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update tastyigniter/tastyigniter` to 4.3.1. Review who has admin and `Admin.MailTemplates` permissions; check `media/uploads/` for stray `.htaccess` or PHP files.
- **Sources:** [GHSA-7wwv-x6mc-pxqx](https://github.com/advisories/GHSA-7wwv-x6mc-pxqx) and [GHSA-743w-g9pf-8p94](https://github.com/advisories/GHSA-743w-g9pf-8p94), published 26 Nov 2026, 3:54 AM IST; [GHSA-rj59-9f77-mvg5](https://github.com/advisories/GHSA-rj59-9f77-mvg5), 26 Nov 2026, 4:24 AM IST; [GHSA-mqg7-fw3f-mhp7](https://github.com/advisories/GHSA-mqg7-fw3f-mhp7), 26 Nov 2026, 3:22 AM IST.

## 4. CakePHP TwigView — file read and unrestricted `unserialize` filter (CVE-2026-59191, CVE-2026-59192)

- **What it is:** Passing user-controlled data to `include`/`extends` can read arbitrary files, and the `unserialize` Twig filter allows any class (a deserialization gadget).
- **Affected:** `cakephp/twig-view` < 1.3.3 and >= 2.0.0, < 2.1.2. **Fixed:** 1.3.3 and 2.1.2.
- **Severity:** Medium; CVSS v4 6.9 for both (as listed by GitHub).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update cakephp/twig-view`. Note the fix may break templates that deserialize PHP objects; until upgraded, don't use the `unserialize` filter or user input in template paths.
- **Sources:** [GHSA-48qj-5wxh-m8hc](https://github.com/advisories/GHSA-48qj-5wxh-m8hc), published 24 Nov 2026, 11:12 PM IST; [GHSA-hq9r-72jq-2pxp](https://github.com/advisories/GHSA-hq9r-72jq-2pxp), 25 Nov 2026, 4:09 AM IST.

---

**Quick check for any project:** run `composer audit` and commit the updated `composer.lock` after tests pass.

## Need a security audit?

Want a second pair of eyes on your PHP/Laravel app? See [/services](/services) and get in touch via [/contact](/contact).
