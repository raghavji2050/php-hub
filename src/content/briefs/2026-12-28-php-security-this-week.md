---
categories: [PHP, Laravel, Symfony, WordPress, Security]
title: "PHP security this week (21 – 28 Dec 2026)"
date: 2026-12-28
description: "phpseclib certificate validation and DoS fixes, four Twig advisories fixed in 3.32.1, a Yii PostgreSQL SQL injection, league/commonmark and html-to-markdown updates, a WooCommerce plugin account takeover, and a critical Adminer remote code execution fix."
tags: [php, laravel, symfony, twig, phpseclib, yii, adminer, wordpress, composer, weekly]
severity: Critical
---

*PHP Hub security brief · 28 Dec 2026 · Severity: Critical (a Critical-rated phpseclib certificate validation bug, a Critical-rated WooCommerce plugin account takeover, and a Critical-rated Adminer remote code execution fix)*

*Covers 21 – 28 Dec 2026 (IST). Sources: Packagist security advisories, maintainers' GitHub Security Advisories, Symfony's security blog and Twig release notes, NVD, GitHub's unreviewed (NVD-sourced) advisories, CISA KEV (catalog 2026.12.23), php.net, WordPress.org news and Drupal's security advisories. Severities and versions are as the sources list them. Checked 28 Dec 2026.*

**The short version:** Run `composer audit`. The one to look at first is **phpseclib**, which has a Critical-rated certificate validation bug. Then **Twig** if you use it. If you run **Adminer**, update it too: a Critical-rated remote code execution bug was fixed in 6.3.4 on 25 Dec. None of the items below was found on CISA KEV. No new PHP or WordPress core security release appeared on php.net or WordPress.org this week, and no new Symfony or Laravel framework security advisories were published. Five main items.

## 1. phpseclib: certificate chain validation can be fooled

- **ID:** [GHSA-h5jj-mmf9-4f37](https://github.com/phpseclib/phpseclib/security/advisories/GHSA-h5jj-mmf9-4f37) (Critical; CVSS v3.1 9.1; no CVE assigned)
- **Summary:** A certificate fetched from a leaf's "CA Issuers" URL is added to the trusted CA set without checking that it is a CA, may sign certificates, or is currently valid, so `validateSignature()` can accept forged certificates. URL fetching is on by default.
- **Affected / fixed:** `phpseclib/phpseclib` 3.0.0 to 3.0.59. Fixed in **3.0.60** (released 21 Dec 2026).
- **Same batch:** 16 advisories were published for phpseclib on 21 Dec: 1 Critical, 5 High, 8 Medium and 2 Low. The High-rated ones include denial of service (RSA/DSA key size, ASN.1 nesting depth, PBES2 on 4.x), an SSH agent channel issue, and `SFTP::get()` running a server-chosen name as a function. Fixed in 1.0.33, 2.0.58, 3.0.60 or 4.0.5 depending on the advisory and branch.
- **Exploited in the wild:** Not reported in the sources checked.
- **What to do:** `composer why phpseclib/phpseclib` (it is often installed by another package), then `composer update phpseclib/phpseclib`. If you can't update yet, the advisory's mitigation is to call `X509::disableURLFetch()` before validating and load intermediates explicitly.
- **Source:** advisory above, listed on Packagist 21 Dec 2026, 11:24 am IST.

## 2. Twig: two sandbox bypasses and two escaping bugs

- **IDs:** [CVE-2026-156287](https://symfony.com/blog/cve-2026-156287-sandbox-bypass-when-renders-that-use-the-sandbox-tag-or-a-sandboxed-include-run-interleaved) (High), [CVE-2026-156288](https://symfony.com/blog/cve-2026-156288-sandbox-tostring-policy-bypass-via-the-array-union-and-arithmetic-operators) (Medium), [CVE-2026-156286](https://symfony.com/blog/cve-2026-156286-macros-and-blocks-defined-in-macros-ignore-the-strategy-of-an-enclosing-autoescape-tag) (Low), [CVE-2026-156285](https://symfony.com/blog/cve-2026-156285-blocks-of-embed-tags-ignore-the-strategy-of-an-enclosing-autoescape-tag) (Low)
- **Summary:** The High-rated sandbox bypass needs renders that use the deprecated `sandbox` tag or a sandboxed `include()` to run interleaved in one process, for example in fibers or coroutines (AMPHP, Revolt, ReactPHP, Swoole) or when several `stream()` generators are iterated at the same time; Symfony says apps that render one template at a time per process, like PHP-FPM, are not affected. The Medium one lets a sandboxed template get `__toString()` called on a denied object through the array union or arithmetic operators. The two Low ones: macros and `embed` blocks can ignore the surrounding autoescape strategy, which can lead to XSS in JS or CSS contexts.
- **Affected / fixed:** Twig before 3.32.1 (Packagist also lists the 1.x and 2.x branches). Fixed in **3.32.1**; the same four fixes are in **4.0.0-BETA3**, both released 21 Dec 2026.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update twig/twig`. It matters most if users can edit templates (sandbox) or you use `{% autoescape 'js' %}` or `'css'`.
- **Source:** Symfony security blog and [Twig 3.32.1 release notes](https://symfony.com/blog/twig-3-32-1-released), 21 Dec 2026.

## 3. Yii: SQL injection in yiisoft/db-pgsql

- **ID:** [GHSA-vg8m-wx3q-gxx9](https://github.com/yiisoft/db-pgsql/security/advisories/GHSA-vg8m-wx3q-gxx9) (High; CVSS v3.1 8.1; no CVE assigned)
- **Summary:** Array values written to PostgreSQL multirange columns through `insert()`, `insertBatch()`, `update()` or `upsert()` are concatenated into the SQL without escaping or binding.
- **Affected / fixed:** 2.0.0 to 2.0.1. Fixed in **2.1.0** (released 21 Dec 2026). Needs PostgreSQL 14 or later and a table with a multirange column.
- **Exploited in the wild:** Not reported.
- **What to do:** Only relevant if you use this package with multirange columns. Upgrade to 2.1.0+ (check your version constraint).
- **Source:** advisory above, listed on Packagist 21 Dec 2026, 5:59 pm IST.

## 4. league/commonmark and league/html-to-markdown

- **IDs:** [GHSA-3jp3-hwvj-8g9p](https://github.com/thephpleague/commonmark/security/advisories/GHSA-3jp3-hwvj-8g9p) (Medium; CVSS v3.1 5.3), [GHSA-92fw-w3jq-f32r](https://github.com/thephpleague/html-to-markdown/security/advisories/GHSA-92fw-w3jq-f32r) (Medium; CVSS v3.1 6.1)
- **Summary:** A small Markdown document can exhaust memory in commonmark, because two limits meant to stop this can be sidestepped. html-to-markdown can let raw HTML through, leading to XSS if the Markdown is later rendered by a renderer that allows raw HTML. html-to-markdown published seven Medium-rated advisories in the same batch, all fixed in the same release.
- **Affected / fixed:** commonmark 2.6.0 to before 2.11.1, fixed in **2.11.1**. html-to-markdown 3.0.0 to 5.2.6 (this advisory; some of the other six start at 2.0.0), fixed in **5.2.7**.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update league/commonmark league/html-to-markdown`. Laravel apps usually have commonmark installed, so check even if you never added it yourself.
- **Source:** advisories above, listed on Packagist 22 Dec 2026, 7:20 am IST and 22 Dec 2026, 8:11 am IST.

## 5. WordPress: WooCommerce Multiple Email Recipients account takeover

- **ID:** CVE-2026-144413 ([GHSA-gj8r-xfgv-2fvg](https://github.com/advisories/GHSA-gj8r-xfgv-2fvg)) (Critical, CVSS v3.1 9.1, scored by Wordfence)
- **Summary:** An unauthenticated attacker can add their own address to a password-reset email and take over any account, including admins. The flaw is in `add_multiple_email_recipients()`, which can read the extra address from the request without a capability or ownership check, and the lost-password nonce on the public form is not bound to a user.
- **Affected / fixed:** all versions up to and including 1.2.16. **No fixed version is stated** in the NVD entry.
- **Exploited in the wild:** Not reported.
- **What to do:** Deactivate the plugin until a fix is confirmed. Review admin accounts and recent password resets.
- **Source:** [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144413), published 23 Dec 2026, 12:48 pm IST.

**Also this week (Laravel packages, both Medium):**
- `cesargb/laravel-magiclink` 2.24.5 to 2.29.0: unsafe deserialization in `magiclink:migrate` (needs write access to the table first). Fixed in 2.29.1, which removes the command; apps that never run `magiclink:migrate` are not affected. [GHSA-7qf4-mg4m-26fp](https://github.com/cesargb/laravel-magiclink/security/advisories/GHSA-7qf4-mg4m-26fp), 22 Dec 2026, 3:55 pm IST.
- `barryvdh/laravel-translation-manager` 0.6.9 and earlier: a logged-in manager user can write `.json` files outside `lang`. Fixed in 0.6.10. [GHSA-v58w-42j8-7q82](https://github.com/barryvdh/laravel-translation-manager/security/advisories/GHSA-v58w-42j8-7q82), 28 Dec 2026, 12:09 am IST.
- `fruitcake/laravel-debugbar` 4.1.0 to 4.4.5: when Debugbar is enabled behind a reverse proxy on a private or loopback IP, remote clients can read stored requests. Fixed in 4.4.6; apps with Debugbar disabled are not affected. [GHSA-9m9p-542g-48mj](https://github.com/fruitcake/laravel-debugbar/security/advisories/GHSA-9m9p-542g-48mj), 28 Dec 2026, 12:14 am IST.
- `kirschbaum-development/eloquent-power-joins`: SQL injection through the operator, aggregation and sort column arguments when user input reaches them. Fixed in 3.5.9 and 4.4.1. [GHSA-x2qr-f49m-x39g](https://github.com/kirschbaum-development/eloquent-power-joins/security/advisories/GHSA-x2qr-f49m-x39g) (High), 24 Dec 2026, 9:35 pm IST.

**Also this week (other PHP projects and WordPress plugins):**
- **Adminer** (Critical; CVSS v3.1 9.8): anyone who can open the login page can run code on the server through the PDO PostgreSQL driver, using a NUL byte in the database name. Affected: 6.3.3 and earlier. **Fixed in 6.3.4.** [GHSA-ppcf-545x-q33p](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p), 25 Dec 2026, 3:54 pm IST. A High-rated issue in dump import (4.8.1 to 6.3.3) is fixed in 6.3.4 too ([GHSA-g58q-jvwr-x3pg](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg)).
- **Craft CMS** (High): an unauthenticated attacker can reach the installer of an already-installed site when its database connection fails, which can lead to admin takeover and remote code execution. Affected: 5.0.0 before 5.12.1. **Fixed in 5.12.1.** [GHSA-pcf5-h66c-9wxw](https://github.com/craftcms/cms/security/advisories/GHSA-pcf5-h66c-9wxw), 22 Dec 2026, 11:40 am IST.
- **Guzzle** (Medium; CVSS v3.1 5.4): a URI string parsed twice can bypass host-based checks, but only when another PSR-7 implementation supplies the URI. Affected: 8.0.0 before 8.5.5. **Fixed in 8.5.5.** [GHSA-2g6w-c7gx-fxj8](https://github.com/advisories/GHSA-2g6w-c7gx-fxj8) (CVE-2026-147643), 23 Dec 2026, 12:15 am IST.
- **WordPress plugins** (all Critical, unreviewed NVD-sourced entries): Bricksforge unauthenticated arbitrary file upload leading to remote code execution, up to and including 4.1.0, CVSS v3.1 9.8 ([CVE-2026-147724](https://github.com/advisories/GHSA-hmgr-qxf6-vpmx), 22 Dec 2026, 12:01 pm IST); WooCommerce Live Preview unauthenticated arbitrary file upload, before 3.0.0, CVSS v3.1 9.8 ([CVE-2026-87751](https://github.com/advisories/GHSA-5x49-qp4p-7phr), 22 Dec 2026, 3:04 am IST); PasswordFree login code check on a REST route, before 1.1.8, CVSS v3.1 9.8 ([CVE-2026-86704](https://github.com/advisories/GHSA-pg3v-fh82-j25j), 22 Dec 2026, 3:04 am IST).
- **Drupal:** on 21 Dec 2026 the Drupal Security Team published [PSA-2026-12-21](https://www.drupal.org/psa-2026-12-21), a follow-up to the Critical SA-CORE-2026-020 (not a new vulnerability). It reports increased exploits in the wild and says sites with JSON:API or GraphQL enabled that have not updated should assume they may have been targeted, check logs, and rotate secrets or API keys stored in content or configuration.

**Reminder:** PHP 8.2 security support ends on 31 Dec 2026 ([supported versions](https://www.php.net/supported-versions.php)). Plan a move to 8.3 or newer.

---

**Quick check for any project:** run `composer audit`, update, run your tests, and commit the updated `composer.lock`.

## Need a security audit?

Want a second pair of eyes on your PHP/Laravel app? See [/services](/services) and get in touch via [/contact](/contact).
