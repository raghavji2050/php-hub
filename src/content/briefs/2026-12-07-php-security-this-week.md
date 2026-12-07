---
categories: [PHP, Laravel, Symfony, Security]
title: "PHP security this week (30 Nov – 7 Dec 2026)"
date: 2026-12-07
description: "A 22-advisory Laravel batch (fixed by 12.74.0 and 13.44.1), a Symfony security release (5.4.56 / 6.4.50 / 7.4.23), a TYPO3 form-upload bug now on CISA KEV, and a Silverstripe userforms template-injection fix."
tags: [php, laravel, symfony, typo3, silverstripe, composer, weekly]
severity: High
---

*PHP Hub security brief · 7 Dec 2026 · Severity: High (mostly patch-and-move-on; one TYPO3 item is exploited)*

*Covers 30 Nov – 7 Dec 2026 (IST). Sources: GitHub Security Advisories (Composer ecosystem), GitHub/Packagist release data, CISA KEV (catalog 2026.12.04), TYPO3 security advisories, php.net. Versions and scores are exactly as the sources list them. Checked 7 Dec 2026.*

*A note on dates: these advisories were published this week, but several of the fixed releases shipped earlier (Laravel 24 Nov, Symfony 4 Nov, Silverstripe userforms 28 Oct). If you updated recently, you may already be covered. Run `composer audit` to check.*

**The short version:** Laravel and Symfony both shipped a pile of fixes this week — none are reported as exploited, but it's a good week to bump both. If you run TYPO3 with file-upload forms, patch now: CISA lists that bug as exploited. No new core PHP release this week (last was 19 Nov), and I didn't do a separate WordPress/WPScan pass, so no WordPress items. Four items.

---

## 1. Laravel framework — 22 advisories in one batch (validation bypasses, DoS, XSS, signed URLs)

- **What it is:** GitHub published 22 `laravel/framework` advisories on 3–4 Dec (UTC dates). Highlights: DoS via extreme exponents in `multiple_of`/`gt`/`lt`-style numeric rules (CVE-2026-142610) and via crafted JSON bodies (CVE-2026-142612); `exists`/`in`/nested `sometimes` validation bypasses; XSS in Blade component attributes; temporary signed URL expiry bypasses; a PostgreSQL grammar SQL injection (CVE-2026-142650); TrustProxies IP spoofing on Forge/Vapor auto-detection; and a mass-assignment guard bypass.
- **Affected / fixed:** Varies per advisory. The highest fix levels in the batch are **12.74.0** (12.x) and **13.44.1** (13.x) — e.g. CVE-2026-142610 affects `< 12.74.0` and `>= 13.0.0, < 13.44.1`. The advisories list fixes only on 12.x and 13.x. Laravel 12.75.0 and 13.45.0 (released 1 Dec 2026) are the latest releases at the time of writing, and they sit above those fix levels. None of the 22 advisories names them as a fix version.
- **Severity:** Mostly Medium (CVSS 4.2–6.8 as listed by GitHub); two High at 7.5 (CVE-2026-142610, CVE-2026-142612); a few Low (3.1).
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update laravel/framework --with-all-dependencies` to at least 12.74.0 (12.x) or 13.44.1 (13.x), or simply to the latest 12.75.0 / 13.45.0, run your tests, commit `composer.lock`. Meanwhile, bound numeric input before the affected rules and stop on failure, for example `bail|numeric|min:0|max:100|multiple_of:2` (GitHub's suggested workaround).
- **Sources:** [GHSA-c25c-x5r7-2v5m](https://github.com/advisories/GHSA-c25c-x5r7-2v5m), published 4 Dec 2026, 5:37 AM IST; [GHSA-8h64-cpq2-9h2g](https://github.com/advisories/GHSA-8h64-cpq2-9h2g), 3 Dec 2026, 5:39 AM IST; [GHSA-hmj2-jgmw-v4m4](https://github.com/advisories/GHSA-hmj2-jgmw-v4m4), 3 Dec 2026, 11:49 PM IST; full list: [GitHub advisories for laravel/framework](https://github.com/advisories?query=ecosystem%3Acomposer+laravel%2Fframework).

## 2. Symfony — security release across 5.4 / 6.4 / 7.4 (and HtmlSanitizer 8.1)

- **What it is:** 13 advisories published 1–2 Dec, including: `ScopingHttpClient` sending default-scope credentials to other origins (CVE-2026-121971), Serializer building `UploadedFile` objects from request data (CVE-2026-118515), X509 authenticator DN parsing issues (CVE-2026-118513), XXE in `XmlUtils::parse()` (CVE-2026-123824), `Ip` constraint SSRF-filter bypass via IPv4-mapped IPv6 (CVE-2026-123125), routing host-placeholder access bypass, and several HtmlSanitizer bypasses.
- **Affected / fixed:** Most components: `< 5.4.56`, `>= 6.0.0 < 6.4.50`, `>= 7.0.0 < 7.4.23` → fixed in **5.4.56, 6.4.50, 7.4.23**. Symfony 8.x is fixed in **8.1.11**, including `symfony/html-sanitizer`. The fixed releases came out on 4 Nov 2026; later patch releases (for example 5.4.58, 6.4.52, 7.4.25, 8.1.13 on 27 Nov) include them.
- **Severity:** GitHub labels range from Low to High; several have no CVSS score listed.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update "symfony/*" --with-all-dependencies` (Laravel apps pull Symfony components too — `composer audit` will show it).
- **Sources:** [GHSA-gq53-v8w2-gjhj](https://github.com/advisories/GHSA-gq53-v8w2-gjhj), published 2 Dec 2026, 2:55 AM IST; [GHSA-h38r-xrmh-cwhr](https://github.com/advisories/GHSA-h38r-xrmh-cwhr), 2 Dec 2026, 2:47 AM IST; [GHSA-5jff-8h8q-r5qx](https://github.com/advisories/GHSA-5jff-8h8q-r5qx), 2 Dec 2026, 4:34 AM IST.

## 3. TYPO3 Form Framework — upload path disclosure (CVE-2026-125160 / TYPO3-CORE-SA-2026-029) ⚠️ exploited

- **What it is:** When saving an upload via a form failed, the raw error showed the "unguessable" storage folder, letting attackers find the public URL of files they upload — which can become XSS if HTML uploads are allowed and no CSP is applied to that folder.
- **Affected:** 10.0.0–10.4.62, 11.0.0–11.5.56, 12.0.0–12.4.51, 13.0.0–13.4.39, 14.0.0–14.3.11. **Fixed:** 10.4.63 ELTS, 11.5.57 ELTS, 12.4.52 ELTS, 13.4.40 LTS, 14.3.12 LTS.
- **Severity:** TYPO3 rates it Medium.
- **Exploited in the wild:** **Yes** — TYPO3 says it is actively exploited; CISA added it to KEV on 30 Nov 2026 (federal due date 14 Dec 2026).
- **What to do:** Update TYPO3 to the fixed version for your branch, and make sure the form upload folder is served with a restrictive Content-Security-Policy (Apache gets it from the shipped `fileadmin/.htaccess`; nginx needs manual config). Don't allow HTML uploads in forms.
- **Sources:** [TYPO3-CORE-SA-2026-029](https://typo3.org/security/advisory/typo3-core-sa-2026-029), 17 Nov 2026; [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), added 30 Nov 2026.

## 4. Silverstripe userforms — server-side template injection in email subjects (CVE-2026-88991)

- **What it is:** A CMS author who can edit user-defined forms could put template code in a recipient's email subject and run code on the server.
- **Affected:** `silverstripe/userforms` < 6.4.10 and >= 7.0.0-alpha1, < 7.1.4. **Fixed:** 6.4.10 and 7.1.4 (both released 28 Oct 2026). GitHub says the fix for Silverstripe's SS-2026-001 also resolves this one.
- **Severity:** High; CVSS 8.8 (as listed by GitHub). Needs a CMS author account.
- **Exploited in the wild:** Not reported.
- **What to do:** `composer update silverstripe/userforms` (7.1.4 also fixes an XML-upload XSS, CVE-2026-91111, and a CSV-export restricted-file exposure, CVE-2026-88992; 6.4.10 fixes only the template injection). GitHub also lists `8.x-dev` as affected with no patched release shown. Review who can edit forms.
- **Source:** [GHSA-8f3c-h6mw-83ch](https://github.com/advisories/GHSA-8f3c-h6mw-83ch), published 3 Dec 2026, 11:11 PM IST.

---

**Quick check for any project:** run `composer audit`, update, run tests, and commit the updated `composer.lock`.

## Need a security audit?

Want a second pair of eyes on your PHP/Laravel app? See [/services](/services) and get in touch via [/contact](/contact).
