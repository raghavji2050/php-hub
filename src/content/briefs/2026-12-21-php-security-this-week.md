---
categories: [PHP, Laravel, Symfony, WordPress, Security]
title: "PHP security this week (14 – 21 Dec 2026)"
date: 2026-12-21
description: "PHP security releases for every supported branch (8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1), 40 Symfony security advisories fixed on 16 Dec, a Guzzle proxy-credential leak via StreamHandler, an Invoice Ninja password-reset poisoning issue, a MoonShine admin policy bypass, and the old ADOdb PostgreSQL SQL injection added to CISA KEV."
tags: [php, laravel, symfony, guzzle, invoice-ninja, moonshine, adodb, wordpress, composer, weekly]
severity: High
---

*PHP Hub security brief · 21 Dec 2026 · Severity: High (PHP and Symfony security releases with Critical-rated fixes; one older PHP library bug and one Drupal core bug newly listed as exploited)*

*Covers 14 – 21 Dec 2026 (IST). Sources: php.net news and changelog, PHP's GitHub security advisories (php/php-src), Symfony's GitHub security advisories (symfony/symfony) and release data, GitHub Security Advisories (reviewed and unreviewed/NVD-sourced), Packagist, CISA KEV (catalog 2026.12.18), Drupal SA-CORE-2026-020, WordPress.org news. Versions and severities are exactly as the sources list them. Checked 21 Dec 2026.*

**The short version:** The main job this week is updating **PHP itself**. The 17 Dec security releases fix 15 advisories across all supported branches, including Critical-rated ones in the Apache module, shell escaping and MySQL string escaping. PHP's pre-release note said the Critical-rated issues "require either non-default configuration or uncommon setups", so no panic, but do upgrade. **Symfony** users should update too: on 16 Dec Symfony published 40 security advisories (one rated Critical) and released fixed maintenance versions for 5.4, 6.4, 7.4, 8.1 and 8.2. After that, check your **Guzzle** version, and if you self-host **Invoice Ninja** or use **MoonShine**, check those. **ADOdb** users on PostgreSQL should confirm they're on 5.22.9 or later, because CISA added that 2025 SQL injection to its exploited list this week. No new Laravel security advisories were published this week, and WordPress core had no security release (the latest security-category post is WordPress 7.1.5 from 18 Nov). Six items.

---

## 1. PHP — security releases for all supported branches (15 advisories)

- **What it is:** PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1 fix a batch of security issues. The ones rated Critical by PHP:
  - **Shell escaping bypass with legacy charsets** (CVE-2026-128988): `escapeshellcmd()` or `mail()`'s fifth argument may not escape some shell metacharacters in certain locales, which can lead to command injection.
  - **MySQL string escaping bypass with the gb18030 charset** (CVE-2026-151070): on a gb18030 connection, `mysqli_real_escape_string()`, `PDO::quote()` or emulated prepared statements may leave a byte unescaped, which can lead to SQL injection.
  - **PHP Apache module (mod_php) use-after-free during internal redirects** (CVE-2026-151113) and **memory corruption after an included script is aborted** (CVE-2026-150630). Both affect the apache2handler SAPI only; PHP-FPM and PHP-CGI are not affected.
  - **JIT memory corruption after a process is terminated during a compilation** (CVE-2026-150691). Needs the JIT enabled (not the default) and shared OPcache.
- **Also fixed:** three rated High (DateTimeZone::getTransitions() unbounded loop DoS, CVE-2026-150739; temporary files left by aborted requests filling the disk, CVE-2024-8928; a ZTS shell-escaping hang, CVE-2026-150185) and seven rated Medium (SOAP WSDL crashes, CVE-2026-151055 and CVE-2026-151056; OPcache type confusion crashes, CVE-2026-150690; mysqlnd over-reads, CVE-2026-151083; PDO Firebird BLOB uninitialized memory, CVE-2026-151112; a session files handler that leaks path existence in strict mode, CVE-2026-150728; and XSS in the PHP-FPM sample status page, CVE-2026-150387).
- **Affected / fixed:** For these advisories, affected versions are listed as < 8.2.37; >= 8.3.0, < 8.3.38; >= 8.4.0, < 8.4.29; >= 8.5.0, < 8.5.14; >= 8.6.0, < 8.6.1. **Fixed in 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1.**
- **Severity:** 5 Critical, 3 High and 7 Medium, as listed per advisory by PHP.
- **Exploited in the wild:** Not reported. None of these CVEs appear in CISA KEV (catalog 2026.12.18).
- **What to do:** Upgrade PHP to your branch's fixed release (`php -v` shows what you run), then restart PHP-FPM or Apache. On shared or managed hosting, check whether your host has rolled it out. If you can't upgrade right away, check whether you use mod_php, the JIT, the gb18030 MySQL charset, or pass request data to `mail()`'s fifth argument or `escapeshellcmd()`, since those are the higher-risk setups.
- **Sources:** [php.net news archive](https://www.php.net/archive/2026.php), release announcement 17 Dec 2026 and pre-release note 16 Dec 2026; [PHP 8 changelog](https://www.php.net/ChangeLog-8.php); [GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp), [GHSA-2pc2-jj6q-5rph](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph), [GHSA-6mvj-rw88-vq2q](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q), published 17 Dec 2026, 7:43 PM IST.

## 2. Symfony — 40 security advisories, fixed in the 16 Dec maintenance releases

- **What it is:** On 16 Dec 2026 Symfony published 40 security advisories for its components: 1 Critical, 16 High, 14 Medium and 9 Low. The Critical one is **CVE-2026-149647** ([GHSA-2gcx-4v3c-p5jr](https://github.com/symfony/symfony/security/advisories/GHSA-2gcx-4v3c-p5jr)): the PSR-7 bridge lets clients bypass `UriSigner` and poison `HttpCache` with a `#` in the query string. It only affects applications that use the PSR-7 bridge (for example with RoadRunner). Per the advisory, on 6.4 a client can add parameters after a `#` to a signed `/_fragment` URL and call any PHP callable, like `system()`; on 7.4 and later, the client can only call the controllers of the application.
- **Other notable issues:** several High-rated bugs where Symfony connects to Redis without TLS and sends the password in clear (Redis Sentinel and Redis Cluster, in Cache and Messenger), memory exhaustion in the Validator `Image` and `Xml` constraints and in Serializer, and access-control bypasses in Routing.
- **Affected / fixed:** **Fixed in 5.4.59, 6.4.53, 7.4.27, 8.1.15 and 8.2.2**, all released on 16 Dec 2026. Two advisories (the Validator `Image` constraint, CVE-2026-151744, and a `NoPrivateNetworkHttpClient` redirect limit, CVE-2026-151745) list 7.4.26, 8.1.14 and 8.2.1, released 10 Dec, as their fixed versions; the 16 Dec releases include those fixes.
- **Severity:** Critical to Low, as listed per advisory by Symfony.
- **Exploited in the wild:** Not reported in the advisories.
- **What to do:** `composer update "symfony/*" --with-all-dependencies` to your branch's 16 Dec release, then run `composer audit`. If you use the PSR-7 bridge, update first.
- **Sources:** [Symfony security advisories on GitHub](https://github.com/symfony/symfony/security/advisories), published 16 Dec 2026, 2:11 PM IST; [A Week of Symfony #1042](https://symfony.com/blog/a-week-of-symfony-1042-december-14-20-2026).

## 3. Guzzle — proxy credentials can leak to an https origin via StreamHandler (CVE-2026-156108)

- **What it is:** StreamHandler appends the generated `Proxy-Authorization` header after the request headers, so PHP's stream wrapper doesn't strip it from https requests tunneled through a proxy. An https origin you fetch can cause the proxy credentials to be sent to it, for example through a cookie or a redirect with referer enabled. Applications that use the cURL handlers, use no proxy credentials, or send only http requests through the proxy are not affected.
- **Affected / fixed:** "7.3.0 before 7.17.1 and 8.0.0 before 8.6.1". **Fixed in 7.17.1 and 8.6.1.** Packagist shows 7.17.1 and 8.6.1 were released on 1 Dec 2026, and Guzzle published its own advisory the same day, so if you updated Guzzle this month you may already be covered. Guzzle's advisory notes one remaining case on 7.17.1: a raw `stream_context` `http.header` value replaces the generated header block, so a `Proxy-Authorization` line in it is not moved.
- **Severity:** Moderate; CVSS v4 6.3 (as listed on the GitHub advisory). Guzzle's own advisory rates it Low.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update guzzlehttp/guzzle` to 7.17.1+ or 8.6.1+. This only matters if your app sends requests through an authenticated HTTP proxy using the stream handler. If you use proxy credentials, consider rotating them after upgrading. If you can't upgrade, Guzzle's workaround is to send requests that use an authenticated proxy through the cURL handlers, without the `stream` option.
- **Sources:** [GHSA-7h7h-jwmj-33g2](https://github.com/advisories/GHSA-7h7h-jwmj-33g2) (unreviewed, from NVD), published 21 Dec 2026, 3:02 AM IST; [GHSA-fhrc-5gm6-wm85](https://github.com/guzzle/guzzle/security/advisories/GHSA-fhrc-5gm6-wm85) (Guzzle's advisory), published 1 Dec 2026.

## 4. Invoice Ninja (Laravel-based) — password reset poisoning via Host header (CVE-2026-150223)

- **What it is:** The admin and client-portal password reset emails build the reset link with Laravel's `route()` helper, which takes the host from the incoming request. An unauthenticated attacker who sends a reset request with a crafted Host header can make the victim receive a real reset email whose link points to the attacker's domain, leaking the reset token. The advisory says this is an incomplete fix from 5.12.52.
- **Affected:** "5.12.52 through 5.14.1". **Fixed:** the advisory does not state a fixed version. A fix is on the `v5-develop` branch (commit 6717a4c, 5 Dec 2026, which builds the reset link from the configured app URL), but the latest release, v5.14.1 (27 Nov 2026), and the `v5-stable` branch still build the link with `route()`.
- **Severity:** High; CVSS v4 8.5 (as listed on the GitHub advisory).
- **Exploited in the wild:** Not reported.
- **What to do:** If you self-host Invoice Ninja, watch the [Invoice Ninja releases](https://github.com/invoiceninja/invoiceninja/releases) for a release that includes the fix. Until then, make sure your web server or proxy only accepts requests for your own hostnames, or overwrites the Host header. Setting `APP_URL` alone does not protect affected releases, because these reset emails don't use it. Review recent password resets if you suspect abuse.
- **Sources:** [GHSA-r4r4-xq2w-xvm9](https://github.com/advisories/GHSA-r4r4-xq2w-xvm9) (unreviewed, from NVD), published 15 Dec 2026, 12:02 AM IST; [fix commit 6717a4c](https://github.com/invoiceninja/invoiceninja/commit/6717a4cb3b9df3cc234dfe21a38a6557b9b6f92a).

## 5. MoonShine (Laravel admin panel) — admin users can bypass resource policies (CVE-2026-155795)

- **What it is:** A missing authorization check in `PageController` lets an authenticated admin user read records and component state of resources their policies deny, by sending requests with the `X-MS-Structure` header and a JSON `Accept` header.
- **Affected / fixed:** "3.0.0 through 3.18.1, 4.0.0 before 4.21.1, and 5.0.0 before 5.1.0". **Fixed in 4.21.1 and 5.1.0** (the advisory names no fixed 3.x release, and 3.18.1 from 3 Sep 2026 is the latest 3.x tag). The fixed releases came out on 13 Dec 2026, before the advisory was published.
- **Severity:** High; CVSS v4 7.1 (as listed on the GitHub advisory). Needs a logged-in admin.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update moonshine/moonshine` to 4.21.1+ or 5.1.0+. If you're on the 3.x line, plan an upgrade to 4.x or 5.x, since no fixed 3.x release is listed. Review which admins have limited roles.
- **Source:** [GHSA-phq3-6pv8-m9hc](https://github.com/advisories/GHSA-phq3-6pv8-m9hc) (unreviewed, from NVD), published 19 Dec 2026, 3:02 AM IST.

## 6. ADOdb — PostgreSQL `pg_insert_id()` SQL injection added to CISA KEV (CVE-2025-46337)

- **What it is:** An older bug from May 2025: improper escaping of a query parameter can allow SQL injection when code connects to PostgreSQL and calls `pg_insert_id()` with user-supplied data. It's news this week because CISA added it to the Known Exploited Vulnerabilities catalog on 16 Dec 2026.
- **Affected / fixed:** `adodb/adodb-php` <= 5.22.8. **Fixed in 5.22.9.**
- **Severity:** Critical; CVSS v3.1 10.0 (as listed by the ADOdb advisory, "worst-case usage scenario").
- **Exploited in the wild:** **Yes, listed by CISA KEV** (added 16 Dec 2026).
- **What to do:** `composer show adodb/adodb-php` to check your version, and `composer update adodb/adodb-php` to 5.22.9+. Only relevant if you use ADOdb with PostgreSQL. The advisory's workaround: only pass controlled data to `pg_insert_id()`'s `$fieldname` parameter, or escape it with `pg_escape_identifier()` first. If you ran an older version on an exposed app, review database logs.
- **Sources:** [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), added 16 Dec 2026; [GHSA-8x27-jwjr-8545](https://github.com/ADOdb/ADOdb/security/advisories/GHSA-8x27-jwjr-8545), advisory published 1 May 2025.

**Also this week (smaller):**
- Krayin CRM (Laravel) mass assignment on public web forms lets unauthenticated submissions set lead ownership, "before 2.2.7" ([GHSA-qvgx-4w4v-gjvf](https://github.com/advisories/GHSA-qvgx-4w4v-gjvf), 18 Dec 2026, 3:04 AM IST).
- Snipe-IT: 31 advisories published 21 Dec 2026, including two rated Critical: an authentication bypass in `loginViaRemoteUser` when the remote-user header is configured with an `HTTP_` prefix, "before 8.8.1" ([GHSA-f57w-h8pj-8x46](https://github.com/advisories/GHSA-f57w-h8pj-8x46)), and a custom CSS sanitizer bypass, "before 8.8.1" ([GHSA-gr92-p2rm-q5qp](https://github.com/advisories/GHSA-gr92-p2rm-q5qp)). Also a SCIM authentication bypass for deactivated superadmins with unrevoked tokens, "from 6.0.0 before 8.8.1" ([GHSA-vf2p-4jv6-8vcq](https://github.com/advisories/GHSA-vf2p-4jv6-8vcq)), and an unrestricted file upload via the legacy audit image field, "before 8.8.1" ([GHSA-65mf-qr6m-q3jh](https://github.com/advisories/GHSA-65mf-qr6m-q3jh)). Of the 31, 29 list "before 8.8.1" as affected, one lists "before 8.8.2" and one "before 8.8.0"; the latest release is v8.8.6 (4 Dec 2026).
- WordPress: a batch of plugin and theme advisories was published on 21 Dec 2026 (around 3:01 AM IST), including a blind SQL injection in the XStore theme, "before 9.7.12", rated Critical ([GHSA-2675-xrpp-cpw5](https://github.com/advisories/GHSA-2675-xrpp-cpw5)), and a blind SQL injection in PublishPress Revisions, "before 4.4.2", rated High ([GHSA-4wvx-4mjm-9h65](https://github.com/advisories/GHSA-4wvx-4mjm-9h65)). These are unreviewed, NVD-sourced entries.
- Drupal Core (JSON:API missing authorization, CVE-2026-154269) was added to CISA KEV on 17 Dec 2026. Drupal rates [SA-CORE-2026-020](https://www.drupal.org/sa-core-2026-020) Critical, says it is being exploited in the wild, and lists fixes in 11.5.1, 11.4.15, 12.0.1 and 10.6.24. Sites without the JSON:API module are not vulnerable.

---

**Quick check for any project:** upgrade PHP, run `composer audit`, update, run your tests, and commit the updated `composer.lock`.

## Need a security audit?

Want a second pair of eyes on your PHP/Laravel app? See [/services](/services) and get in touch via [/contact](/contact).
