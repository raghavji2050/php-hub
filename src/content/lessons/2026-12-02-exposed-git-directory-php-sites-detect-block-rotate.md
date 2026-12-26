---
categories: [PHP, Security]
title: "Exposed .git Directory on PHP Sites: Detect It, Block It, Rotate Secrets"
seoTitle: "Exposed .git Folder on a PHP Site: How to Check, Block and Clean Up"
date: 2026-12-02
description: "If a site was deployed with git clone into the web root, /.git/ may be downloadable, and with it your full source code and history. Learn how to check from outside, block it in Nginx and Apache, fix the deploy, and rotate any secret that was ever committed."
summary: "A .git folder inside the web root can let anyone download your source code and its full history, including secrets that were committed once and later deleted. Check with curl for /.git/HEAD and /.git/config, deny dot-folders at the web server, move the repo out of the document root (Laravel and Symfony: serve only public/), and treat any secret found in history as leaked: rotate it first, then clean history."
tags: ["php", "security", "git", "deployment", "hardening", "laravel", "wordpress"]
hero: "posts/exposed-git-directory-hero.webp"
heroAlt: "Small open wooden tray full of loose blank paper cards next to a heavy brass padlock on a dark slate desk, with a thin glowing teal line along the edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Git repository layout documentation, GitHub's guide to removing sensitive data, the Nginx and Apache documentation and the OWASP Web Security Testing Guide.*

Quick answer: if `https://your-site/.git/HEAD` returns `200`, your repository is public. Block dot-folders at the web server today, move the repo out of the document root, and rotate every secret that was ever committed.

This is a follow-up to yesterday's lesson on [leftover installer and setup scripts](/lessons/2026-12-01-leftover-installer-setup-scripts-install-php-phpinfo): same idea, a folder you never meant to publish.

## Why it happens

The quickest way to deploy a PHP site is `git clone` (or `git pull`) straight into the folder the web server serves. That folder then contains `.git/`, which holds everything Git knows about the project: `HEAD`, `config`, `refs/`, the `index` and the `objects/` store with every committed version of every file ([Git repository layout](https://git-scm.com/docs/gitrepository-layout)).

If the web server doesn't block it, those files can be downloaded one by one. Directory listing doesn't need to be on: the file names inside `.git/` are predictable, so someone can start at `HEAD` and `refs/` and rebuild the repository. That gives them:

- your full source code, including admin routes and custom code you never published;
- the **whole history**, so a password or API key that was committed once and "removed" in a later commit is still there;
- `.git/config`, which sometimes contains a remote URL with a username and token embedded in it.

OWASP covers this kind of leftover in its [WSTG test for old, backup and unreferenced files](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information).

## Step 1: check from outside

From your laptop, for each site you own or are authorised to test:

```bash
SITE=https://example.com
for p in .git/HEAD .git/config .git/index .git/ .gitignore .env; do
  printf '%s  %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$SITE/$p")" "$p"
done
```

You want `403` or `404` on every line. If `.git/HEAD` returns `200`, look at the body:

```bash
curl -s "$SITE/.git/HEAD"
```

A line like `ref: refs/heads/main` means the repository is exposed. Some sites return `200` with a normal HTML page for every unknown URL, so always check the body, not just the status code.

## Step 2: block it at the web server (right now)

This is the fast fix while you sort out the deploy. Deny every path that starts with a dot, except `/.well-known/` (used for things like Let's Encrypt).

**Nginx** (inside the site's `server` block, before other `location` blocks that could match):

```nginx
location ~ /\.(?!well-known/) {
    deny all;
}
```

`deny` comes from Nginx's [access module](https://nginx.org/en/docs/http/ngx_http_access_module.html). This also covers `.env`, `.htaccess`, `.svn` and `.DS_Store`.

**Apache 2.4** (vhost or `.htaccess`):

```apache
RedirectMatch 404 "/\.(?!well-known/)"
```

[`RedirectMatch`](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#redirectmatch) with a `404` status makes the paths look as if they don't exist. Reload the web server and run the curl loop from Step 1 again.

On shared hosting with only `.htaccess`, the Apache rule above is usually enough. Check with curl, because some hosts disable overrides.

## Step 3: fix the deploy so it can't come back

- **Laravel and Symfony:** the document root must be `public/`, never the project root. Then `.git/`, `.env`, `vendor/` and `storage/` are outside what the web server serves. If your host forces the project root, that's the problem to fix, not something to patch around.
- **WordPress and plain PHP sites:** these often have the repo at the web root. Either deploy only the files (build an artifact, `rsync --exclude='.git'`, or `git archive`) or keep the Step 2 rule in place permanently.
- **CI/CD deploys:** ship a build artifact, not a working copy. If you must `git pull` on the server, clone into a folder outside the web root and point the server at a subfolder.

## Step 4: assume anything in history has leaked

If `.git/` was reachable, treat the repository as public for the whole time it was exposed. GitHub's guide on [removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) makes the same point for pushed secrets: rotate first, clean history second, because rewriting history doesn't undo a copy someone already has.

1. **Find secrets in the history**, not just the current files. A scanner such as [gitleaks](https://github.com/gitleaks/gitleaks) can scan all commits; a quick manual check is:

   ```bash
   git log -p --all -S 'APP_KEY' | head
   git log -p --all -- .env
   ```

2. **Rotate everything you find:** database passwords, API keys (payment, mail, cloud storage), OAuth client secrets, webhook signing secrets, and any token in `.git/config`. For Laravel, think carefully before rotating `APP_KEY`: it encrypts cookies and any data stored with `Crypt`, so plan a re-encryption (see the [encryption lesson](/lessons/2026-11-16-encryption-laravel-crypt-app-key-sodium) and the [secrets and debug mode lesson](/lessons/2026-11-21-laravel-secrets-env-app-key-debug-mode)).
3. **Clean history if needed** with [git filter-repo](https://github.com/newren/git-filter-repo), following GitHub's guide. Everyone with a clone must re-clone afterwards.
4. **Check logs** for requests to `/.git/` to estimate when and how much was downloaded.

## Step 5: prevent it

- Keep `.env` and dumps out of Git with `.gitignore` from day one.
- Add the Step 1 curl loop to a monthly check or your deploy pipeline and fail on any `200`.
- Run a secret scanner in CI or as a pre-commit hook, so secrets never reach history in the first place.

## Checklist

- [ ] `/.git/HEAD` and `/.git/config` return `403` or `404` from outside
- [ ] Web server denies dot-paths (except `/.well-known/`)
- [ ] Document root is `public/` (Laravel/Symfony) or deploys ship without `.git`
- [ ] History scanned for secrets; every leaked secret rotated
- [ ] `.git/config` remote URL has no embedded credentials
- [ ] Monthly or per-deploy curl check in place

**How it's asked in interviews:** "A pentest found `/.git/` exposed on production. What do you do?" Block it, confirm the fix from outside, rotate every secret in history, check logs, then change the deploy so the repo never sits in the document root.

**Where it applies in real work:** site handovers, shared-hosting deploys, agency takeovers and every security audit. If you'd like a second pair of eyes on a live site, see [PHP Hub services](/services) for authorised cleanup and audits.

More security lessons: [Exposed surface checklist](/exposed-surface) · [Laravel security guide](/laravel-security) · [WordPress security guide](/wordpress-security).

## Sources

- Git documentation: [gitrepository-layout](https://git-scm.com/docs/gitrepository-layout) (what lives in `.git/`: HEAD, config, refs, objects, index)
- GitHub Docs: [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) (rotate first, then rewrite history with git filter-repo)
- Nginx: [ngx_http_access_module](https://nginx.org/en/docs/http/ngx_http_access_module.html) (`deny`)
- Apache HTTP Server 2.4: [mod_alias RedirectMatch](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#redirectmatch)
- OWASP WSTG: [Review Old Backup and Unreferenced Files for Sensitive Information](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information)
- [git filter-repo](https://github.com/newren/git-filter-repo) and [gitleaks](https://github.com/gitleaks/gitleaks) project pages
