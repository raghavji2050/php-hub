---
categories: [PHP, Security]
title: "Local File Inclusion in PHP: Don't Pass Request Input to include or require"
seoTitle: "PHP Local File Inclusion: Allow-List Pages Before include or require"
date: 2026-12-29
description: "If a page name from the request is joined into include or require, the request can choose a different local file. Map the name to a fixed file instead, and keep allow_url_include off."
summary: "In a local demo on PHP 8.4.23, include with a request value of ../secret/config loaded a dummy config file outside the pages folder. basename() stopped that ../ path, but it still loaded an internal template that lived in the pages folder. An allow-list that maps home and about to fixed files rejected both. With the default allow_url_include=0, include of an https URL was refused."
tags: ["php", "security", "file-inclusion", "path-traversal"]
hero: "posts/php-local-file-inclusion-hero.webp"
heroAlt: "Three glowing page cards on a dark navy background, two teal and one amber, beside a vertical teal gate and a shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP manual pages for `include` and `allow_url_include`, and the OWASP Web Security Testing Guide page on local file inclusion. The results come from a local demo on PHP 8.4.23, run on 29 Dec 2026. Other PHP versions and server setups were not tested.*

Some PHP pages choose a template from a query string:

```php
$page = $_GET['page'] ?? 'home';
include __DIR__ . '/pages/' . $page . '.php';
```

That looks harmless while `page` is `home` or `about`. The problem is that `include` and `require` run whatever file the path points at. If the request can change that path, the request can choose the file. OWASP calls this local file inclusion when the chosen file is already on the server.

## What the demo showed

The demo used dummy files only:

| File | What it printed |
|---|---|
| `pages/home.php` | `HOME PAGE` |
| `pages/about.php` | `ABOUT PAGE` |
| `pages/internal-debug.php` | `INTERNAL DEBUG TEMPLATE` |
| `secret/config.php` | `DUMMY CONFIG LOADED` |

`secret/` sat next to `pages/`, not inside it.

**Joining the request value** behaved as the code above. `home` and `about` loaded the intended pages. The value `../secret/config` loaded `secret/config.php` and printed `DUMMY CONFIG LOADED`. The value `internal-debug` loaded `pages/internal-debug.php`, even though that template was not meant to be a public page.

**`basename()`** removed the directory part. `basename('../secret/config')` is `config`, so the include looked for `pages/config.php` and failed. It did not load the dummy config. The same helper did not stop `internal-debug`: that name has no directory part, so `pages/internal-debug.php` still ran.

**An allow-list** mapped only the public names to fixed files:

```php
function allowlist_include(string $page): void
{
    $pages = [
        'home' => 'home.php',
        'about' => 'about.php',
    ];

    if (!isset($pages[$page])) {
        echo "REJECTED\n";
        return;
    }

    include __DIR__ . '/pages/' . $pages[$page];
}
```

`home` and `about` still loaded. Both `../secret/config` and `internal-debug` were rejected, and neither file ran.

## Use a map, not a cleaned path

`basename()` is not a substitute for a list of pages you meant to expose. It can drop `../`, and it can still select another file in the same folder.

Keep the request value as a key. Look that key up. Include only the file stored in the map.

```php
$pages = [
    'home' => __DIR__ . '/pages/home.php',
    'about' => __DIR__ . '/pages/about.php',
];

$page = $_GET['page'] ?? 'home';

if (!is_string($page) || !isset($pages[$page])) {
    http_response_code(404);
    exit;
}

include $pages[$page];
```

The check `is_string()` matters because a query string can arrive as an array, for example `?page[]=home`. On PHP 8.4.23, `isset()` with an array key threw `TypeError: Cannot access offset of type array in isset or empty`.

Do not build the path first and then try to reject bad characters. A missing page should be a 404, not a fallback that includes whatever was requested.

The same idea applies to `require`, `include_once` and `require_once`. Those statements also load and run the file named by the path.

## Keep remote includes off

The PHP manual says that if URL include wrappers are enabled, `include` can take a URL instead of a local path. The setting is `allow_url_include`.

On this PHP 8.4.23 CLI, the built-in default was `allow_url_include=0`. Including `https://example.com/` failed with:

```text
Warning: include(): https:// wrapper is disabled in the server configuration by allow_url_include=0
```

The include returned `false`.

With `php -d allow_url_include=1`, the same include fetched that page, printed its HTML, and returned `1`. PHP also printed `Deprecated: Directive 'allow_url_include' is deprecated`. The manual marks the directive as deprecated as of PHP 7.4.0. Deprecated does not mean the setting is gone, so still check the value on the server you run.

OWASP's PHP configuration cheat sheet recommends `allow_url_include = Off`, and notes that turning the `allow_url_*` settings off keeps a local file inclusion from being easily escalated to a remote one. Leaving the default off is not a replacement for the allow-list. A local path can still be included when remote includes are disabled.

## Where this shows up

Look for `include`, `require`, `include_once` or `require_once` whose path is built from `$_GET`, `$_POST`, `$_REQUEST`, a route parameter, or a value copied from one of those. Old "page switcher" scripts are the usual place. A prefix such as `pages/` and a suffix such as `.php` do not make the input safe, because `../` can leave the prefix and the suffix is just more path.

This is related to [Path Traversal in PHP and Laravel](/lessons/2026-11-14-path-traversal-php-laravel-realpath), where the risk is reading or writing a file outside a folder. Here the extra problem is that `include` executes the file as PHP.

## Checklist

1. Search the codebase for `include` and `require` calls that use request input.
2. Replace a request-built path with a map from a short name to a fixed file.
3. Return 404 for any name that is not in the map.
4. Confirm `allow_url_include` is off.
5. On a local or staging copy, request a page name with `../` and a name of an internal template, and confirm neither file runs.

If you want an authorized review of file inclusion and path handling on a PHP site, see [services](/services).

## Sources

- [PHP: include](https://www.php.net/manual/en/function.include.php)
- [PHP: Filesystem and Streams configuration](https://www.php.net/manual/en/filesystem.configuration.php)
- [OWASP WSTG: Testing for Local File Inclusion](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion)
- [OWASP PHP Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html)
