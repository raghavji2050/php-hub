---
categories: [PHP, Security, WordPress]
title: "Directory Listing on PHP Sites: Detect and Disable Apache Indexes and Nginx autoindex"
seoTitle: "Is Directory Listing On for Your PHP, Laravel or WordPress Site? How to Check and Turn It Off"
date: 2026-12-04
description: "An 'Index of /' page lets anyone browse the files in a folder: backups, uploads, logs and old scripts. Learn how to check your PHP, Laravel and WordPress sites from outside and turn listing off with Options -Indexes on Apache and autoindex off on Nginx."
summary: "When a folder has no index file and the web server has listing enabled, visitors see every file in it. Apache turns it on with Options Indexes (Debian and Ubuntu enable it for /var/www by default); Nginx only lists folders with autoindex on. Check common folders from outside, set Options -Indexes or remove autoindex on, keep Laravel's document root at public/, and remove files that should never have been public."
tags: ["php", "security", "apache", "nginx", "wordpress", "laravel", "hardening", "deployment"]
hero: "posts/directory-listing-hero.webp"
heroAlt: "Open wooden card-file drawer full of blank manila folders on a dark slate desk, with a brass cover sliding shut over it and a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Apache HTTP Server 2.4 docs, the Nginx autoindex module docs, Debian's Apache config and the WordPress source.*

Quick answer: open a few folders on your live site (for example `/uploads/`, `/backup/`, `/wp-content/uploads/`) in a private window. If you see an "Index of /..." page, turn listing off: `Options -Indexes` on Apache, and no `autoindex on` on Nginx. Then remove anything in those folders that shouldn't be public.

This continues the exposed-surface series after [leftover installer scripts](/lessons/2026-12-01-leftover-installer-setup-scripts-install-php-phpinfo), the [exposed .git directory](/lessons/2026-12-02-exposed-git-directory-php-sites-detect-block-rotate) and [Telescope, Horizon and Debugbar](/lessons/2026-12-03-laravel-telescope-horizon-debugbar-exposed-production).

## What directory listing is and why it matters

When a URL points to a folder and that folder has no index file (`index.php`, `index.html`), the server can either refuse or build a page that lists every file in it.

- **Apache:** `mod_autoindex` produces the listing when the folder has `Options Indexes` and no `DirectoryIndex` file ([Apache docs: Options](https://httpd.apache.org/docs/2.4/mod/core.html#options), [mod_autoindex](https://httpd.apache.org/docs/2.4/mod/mod_autoindex.html)).
- **Nginx:** `ngx_http_autoindex_module` lists a folder only when `autoindex on;` is set. The default is `autoindex off;` ([Nginx docs](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html)).

A listing isn't a break-in by itself, but it's a map. It shows file names and dates that people would otherwise have to guess: database dumps, `.zip` backups, exported CSVs, log files, old copies of scripts. It's tracked as [CWE-548: Exposure of Information Through Directory Listing](https://cwe.mitre.org/data/definitions/548.html).

## The trap: Debian and Ubuntu turn it on for /var/www

Apache's own default for `Options` is `FollowSymlinks` (no listing). But the `apache2.conf` that Debian packages (and Ubuntu inherits) ships with:

```apacheconf
<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>
```

([Debian apache2.conf](https://salsa.debian.org/apache-team/apache2/-/blob/master/debian/config-dir/apache2.conf.in))

So on a typical VPS, any folder under `/var/www` without an index file is listed unless you change this.

## Step 1: check from outside

On sites you own or are authorised to test:

```bash
SITE=https://example.com
for p in uploads/ backup/ backups/ files/ storage/ logs/ wp-content/uploads/ wp-includes/; do
  body=$(curl -s "$SITE/$p")
  if printf '%s' "$body" | grep -qiE '<title>Index of|Directory listing for'; then
    echo "LISTING  /$p"
  fi
done
```

`<title>Index of` is the usual Apache and Nginx listing title. Also click into a few real folders from your own site (image and upload paths in page source are a good start). Many hosts and CDNs use custom error pages, so a quick look in the browser is worth it.

## Step 2: turn it off on Apache

Best place: the server or virtual host config, so it applies everywhere.

```apacheconf
<Directory /var/www/>
	Options -Indexes +FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>
```

Then `sudo apachectl configtest && sudo systemctl reload apache2`.

On shared hosting you usually can't edit that, so use `.htaccess` in the site root:

```apacheconf
Options -Indexes
```

Two notes from the docs:

- `.htaccess` only works for `Options` if the server allows it (`AllowOverride Options` or `All`). With `AllowOverride None` the file is ignored entirely; if overrides are allowed but `Options` isn't, Apache answers with an Internal Server Error ([Apache docs: AllowOverride](https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride)). Either way, re-run Step 1 and load a normal page after adding it.
- Don't mix options with and without `+`/`-` on one line (like `Options Indexes -MultiViews`). The Apache docs say mixing them is invalid syntax and fails at startup. Use all signed or all plain.

## Step 3: turn it off on Nginx

Search your config for it:

```bash
sudo grep -Rn "autoindex" /etc/nginx/
```

Remove `autoindex on;` (or change it to `off`) unless that location is meant to be a public file list, then `sudo nginx -t && sudo systemctl reload nginx`. Since the default is off, if nothing turns it on, Nginx won't list folders.

## Step 4: Laravel and WordPress specifics

- **Laravel:** point the document root at `public/`, never the project root. If the root is the project folder, `vendor/`, `storage/` and `.env` are all inside it. With `public/` as the root, check `/storage/` too: `php artisan storage:link` makes `public/storage` point to `storage/app/public`, and that folder has no index file. The [secrets and .env lesson](/lessons/2026-11-21-laravel-secrets-env-app-key-debug-mode) covers why the project root must never be public.
- **WordPress:** core ships an `index.php` that only contains `// Silence is golden.` in `wp-content/`, `wp-content/plugins/` and `wp-content/themes/` ([WordPress source](https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-content/index.php)), so those folders show a blank page. `wp-content/uploads/` and its year/month folders are created later and don't get one, so they rely on the server setting. Fix it with `Options -Indexes` rather than dropping empty `index.php` files everywhere.

## Step 5: clean up what was listed

Turning listing off hides the map, not the files. If someone knows the name, they can still download it.

- Move backups, dumps, exports and logs out of the web root entirely.
- Check access logs for requests to those files and folders.
- If a backup or dump with credentials was reachable, rotate the database password, API keys and `APP_KEY`/salts it contained, and treat personal data in it as exposed.

## Checklist

- [ ] No "Index of /" page on any folder from a logged-out browser
- [ ] Apache: `Options -Indexes` in the vhost (or `.htaccess` where allowed); Debian/Ubuntu `/var/www` default changed
- [ ] Nginx: no `autoindex on;` except where intended
- [ ] Laravel document root is `public/`; `/storage/` not listed
- [ ] WordPress `wp-content/uploads/` not listed
- [ ] Backups, dumps and logs moved out of the web root; secrets rotated if they were reachable

**How it's asked in interviews:** "You open /uploads/ and see every file. What's wrong and how do you fix it?" The folder has no index file and the server has listing on (`Options Indexes` on Apache, `autoindex on` on Nginx). Turn it off at the server level, move sensitive files out of the web root, and rotate anything that leaked.

**Where it applies in real work:** VPS setups, shared hosting handovers, WordPress cleanups and every security audit. If you'd like help checking a live site, see [PHP Hub services](/services) for authorised cleanup and audits.

More security lessons: [Exposed surface checklist](/exposed-surface) · [Laravel security guide](/laravel-security).

## Sources

- Apache HTTP Server 2.4: [Options directive](https://httpd.apache.org/docs/2.4/mod/core.html#options) (`Indexes`, default `FollowSymlinks`, `Override: Options`, mixing `+`/`-` syntax), [AllowOverride](https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride) and [mod_autoindex](https://httpd.apache.org/docs/2.4/mod/mod_autoindex.html)
- Nginx: [ngx_http_autoindex_module](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html) (`autoindex off` default)
- Debian Apache packaging: [apache2.conf.in](https://salsa.debian.org/apache-team/apache2/-/blob/master/debian/config-dir/apache2.conf.in) (`Options Indexes FollowSymLinks` for `/var/www/`)
- WordPress core: [wp-content/index.php](https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-content/index.php) ("Silence is golden")
- MITRE: [CWE-548](https://cwe.mitre.org/data/definitions/548.html)
