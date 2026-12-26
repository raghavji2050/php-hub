---
categories: [PHP, Security]
title: "Leftover Installer and Setup Scripts (install.php, setup/, phpinfo.php): Find and Remove Them"
seoTitle: "Remove Leftover install.php, setup/ and phpinfo.php on Live PHP Sites"
date: 2026-12-01
description: "Installers, setup wizards, phpinfo pages and forgotten backups left on a live PHP site give attackers a head start. Learn how to find them from the shell and from outside, what to delete, what to block at the web server, and how to keep them from coming back."
summary: "Anything you used once to install, debug or move a site should not stay in the web root: installers (install.php, setup/), phpinfo() pages, test scripts, database tools like Adminer, and .sql, .zip or .bak backups. Find them with find and grep, confirm from outside with curl, delete what you don't need, deny the rest at the web server, and keep the CMS core patched. Drupal's SA-CORE-2026-019 (exploited, Nov 2026) is a recent example of an installer left reachable."
tags: ["php", "security", "drupal", "wordpress", "hardening", "deployment"]
hero: "posts/leftover-installer-scripts-hero.webp"
heroAlt: "Open empty cardboard box on a dark slate desk with scattered blank white cards, an old brass key, a broom and a dustpan, with a thin glowing teal line along the edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against Drupal security advisory SA-CORE-2026-019, the PHP manual page for phpinfo() and the OWASP Web Security Testing Guide.*

Quick answer: an installer, setup wizard, `phpinfo()` page or backup file that is still reachable on a live site is an open door you forgot about. Find them, delete what you don't need, and block the rest at the web server.

## Why this matters right now

On 25 Nov 2026 Drupal published [SA-CORE-2026-019](https://www.drupal.org/sa-core-2026-019) (Highly critical, CVE-2026-136716). Drupal core ships with an `install.php`, and sites in an unusual or incomplete install state could be taken over through it. Drupal says it is being exploited in the wild, and that if you have already secured the installer you are not vulnerable. Patch first (details in the [30 Nov security brief](/briefs/2026-11-30-php-security-this-week)), then use the steps below on every PHP site you look after, not only Drupal.

## What to look for

| Leftover | Why it's risky |
| --- | --- |
| Installers and setup wizards: `install.php`, `setup/`, `installer/`, `upgrade.php` from scripts or CMS packages | Can let a visitor re-run setup, point the app at their own database or create an admin |
| `phpinfo.php`, `info.php`, `test.php` | `phpinfo()` prints PHP configuration, loaded modules, environment variables and request variables, which can include paths, hostnames and secrets passed through the environment |
| Database tools: `adminer.php`, a copied phpMyAdmin folder | A login page to your database on the public internet |
| Backups and dumps: `*.sql`, `*.zip`, `*.tar.gz`, `*.bak`, `index.php.old` | Downloadable source code and data; `.bak` and `.old` files are often served as plain text, not run as PHP |
| Debug or migration scripts: `fix.php`, `migrate.php`, `reset-password.php` | Usually written in a hurry with no auth check |

OWASP lists old, backup and unreferenced files as a standard test in its [Web Security Testing Guide (WSTG-CONF-04)](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information).

## Step 1: find them on the server

Run this against the folder your web server serves (change the path):

```bash
WEBROOT=/var/www/example.com/public

find "$WEBROOT" -maxdepth 4 -type f \( \
  -iname 'install.php' -o -iname 'upgrade.php' -o \
  -iname 'phpinfo.php' -o -iname 'info.php' -o -iname 'test.php' -o \
  -iname 'adminer*.php' -o \
  -iname '*.sql' -o -iname '*.sql.gz' -o -iname '*.zip' -o -iname '*.tar.gz' -o \
  -iname '*.bak' -o -iname '*.old' -o -iname '*.orig' -o -iname '*~' \
\) -print

find "$WEBROOT" -maxdepth 3 -type d \( -iname 'setup' -o -iname 'install' -o -iname 'installer' \) -print

# Any PHP file that calls phpinfo(), whatever it's named
grep -rlnE --include='*.php' 'phpinfo[[:space:]]*\(' "$WEBROOT"
```

Not every hit is bad. A CMS keeps some installer files on purpose (Drupal's `core/install.php`, WordPress's `wp-admin/install.php`), and a vendor package may contain a file called `test.php`. For those, the fix is to block or protect them, not delete core files. The ones to delete are files someone added by hand.

## Step 2: confirm from outside

What matters is what the internet can reach. From your laptop:

```bash
for p in install.php core/install.php setup/ phpinfo.php info.php test.php adminer.php backup.sql site.zip; do
  printf '%s  %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "https://example.com/$p")" "$p"
done
```

You want `403` or `404` for every line. A `200` on anything you didn't expect is the first thing to fix. Only run this against sites you own or are authorised to test.

## Step 3: delete, then block what has to stay

Delete hand-made leftovers (`phpinfo.php`, `test.php`, `adminer.php`, dumps and zips). Move any backup you need out of the web root, for example to `/var/backups/`.

For installer files that ship with the CMS, deny them at the web server.

**Nginx** (inside the site's `server` block):

```nginx
location ~* ^/(core/)?install\.php$ { deny all; }
location ~* ^/(setup|installer)/   { deny all; }
location ~* \.(sql|sql\.gz|bak|old|orig|zip|tar\.gz)$ { deny all; }
```

**Apache 2.4** (`.htaccess` or vhost):

```apache
<FilesMatch "^(install|upgrade|phpinfo|info|test)\.php$">
    Require all denied
</FilesMatch>
<FilesMatch "\.(sql|bak|old|orig|zip)$">
    Require all denied
</FilesMatch>
```

Reload the web server and run the curl loop from Step 2 again. If a block rule matches a file your app really uses, the site will tell you quickly, so test the main pages too.

## Step 4: CMS-specific checks

- **Drupal:** update to the fixed release for your branch, run `update.php` (or `drush updb`) because SA-CORE-2026-019 says an update hook must run, then follow Drupal's guidance on securing the installer. The advisory also says to check logs for changes to or by user 1, make sure user 1's email is yours, and consider resetting its password.
- **WordPress:** core files in `wp-admin` are normal. The risky state is a missing or unreadable `wp-config.php`, because WordPress then offers its setup wizard. Make sure `wp-config.php` exists and isn't writable by the web server, and look for stray `*.sql` exports and plugin zips in the root and `wp-content`.
- **Laravel and Symfony:** only `public/` should be the document root. Old files in `public/` (a `phpinfo.php` from a server setup, a `db.sql`) are served directly. Keep `.env` outside `public/` and `APP_DEBUG=false` in production ([secrets and debug mode lesson](/lessons/2026-11-21-laravel-secrets-env-app-key-debug-mode)).

## Step 5: stop them coming back

- Deploy from Git or a build artifact, not by uploading files over FTP. Then anything not in the repo doesn't reach the server.
- Add `*.sql`, `*.zip`, `*.bak` and `phpinfo.php` to `.gitignore` so they don't get committed by accident.
- Add the curl loop to a monthly check or your deploy pipeline and fail on any `200`.
- When you need `phpinfo()` for debugging, run `php -i` on the command line instead of creating a web page (the CLI can differ from the web SAPI, so check the right one, or protect a temporary page and delete it the same day).

## Checklist

- [ ] CMS core patched (Drupal: fixed release + `update.php`)
- [ ] `find` and `grep` run on the web root; hand-made leftovers deleted
- [ ] No `phpinfo()` page reachable from the internet
- [ ] No `.sql`, `.zip`, `.bak` or `.old` files in the web root
- [ ] Installer paths return `403` or `404` from outside
- [ ] Document root is `public/` (Laravel/Symfony); `wp-config.php` present and not writable (WordPress)
- [ ] Deploys come from Git or CI, and the curl check runs regularly

**How it's asked in interviews:** "You've just inherited a PHP site. What do you check first?" Mention patch level, leftover installers and `phpinfo()` pages, backups in the web root, debug mode, and who can reach admin and database tools.

**Where it applies in real work:** site handovers, agency takeovers, cleanup after a hack, and every security audit. If you'd like a second pair of eyes on a live site, see [PHP Hub services](/services) for authorised cleanup and audits.

More security lessons: [Exposed surface checklist](/exposed-surface) · [Laravel security guide](/laravel-security) · [WordPress security guide](/wordpress-security).

## Sources

- Drupal.org: [SA-CORE-2026-019](https://www.drupal.org/sa-core-2026-019), 25 Nov 2026 (install.php, exploited in the wild, update.php step, user 1 checks, "if you have already secured the installer, you are not vulnerable")
- PHP Manual: [phpinfo()](https://www.php.net/manual/en/function.phpinfo.php) (what it outputs, including environment and request variables)
- OWASP WSTG: [Review Old Backup and Unreferenced Files for Sensitive Information](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information)
- WordPress Developer: [Hardening WordPress](https://developer.wordpress.org/advanced-administration/security/hardening/)
