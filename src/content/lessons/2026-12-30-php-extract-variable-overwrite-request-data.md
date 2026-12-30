---
categories: [PHP, Security]
title: "PHP extract() on Request Data: A Query Parameter Can Overwrite Your Variables"
seoTitle: "PHP extract() and Variable Overwrite: Don't Import $_GET or $_POST"
date: 2026-12-30
description: "extract() turns array keys into variable names. If the array is $_GET, $_POST or $_REQUEST, the request can overwrite a variable your code already set, such as a login flag. Read the keys you expect instead."
summary: "In a local demo on PHP 8.4.23, extract() on a simulated query string changed $authenticated from false to '1', and the next check printed ACCESS GRANTED. EXTR_SKIP kept an existing false flag, but it still created a new variable for a key that did not exist yet. EXTR_IF_EXISTS overwrote the existing flag. Reading the expected key from $_GET left the flag false."
tags: ["php", "security", "extract", "variable-overwrite"]
hero: "posts/php-extract-variable-overwrite-hero.webp"
heroAlt: "Glowing teal variable tiles on a dark navy background, with one amber tile sliding in from the side and a shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP manual page for `extract()`. The results come from a local demo on PHP 8.4.23, run on 30 Dec 2026. Other PHP versions were not tested.*

`extract()` copies an array into the current symbol table. Each key becomes a variable name, and each value becomes that variable's value.

```php
$authenticated = false;
extract($_GET);
if ($authenticated) {
    echo "ACCESS GRANTED\n";
} else {
    echo "ACCESS DENIED\n";
}
```

If the query string contains `authenticated=1`, the call writes that value into `$authenticated`. The flag was set to `false` on the line above, and `extract()` can replace it.

The PHP manual warns: "Do not use extract() on untrusted data, like user input (e.g. $_GET, $_FILES)." The default flags value is `EXTR_OVERWRITE`: if a name already exists, the imported value replaces it.

## What the demo showed

The demo set `$_GET` in the script, to stand in for a query string. It did not use a web server.

**Default `extract($_GET)`.** With `$_GET = ['authenticated' => '1']` and `$authenticated = false` before the call, `$authenticated` became the string `'1'`. The `if` treated that string as true and printed `ACCESS GRANTED`.

**`EXTR_SKIP`.** The same overwrite did not happen for a variable that already existed. With `$is_admin = false`, `extract($_GET, EXTR_SKIP)` left `$is_admin` as `false`.

`EXTR_SKIP` still created variables for keys that did not exist yet. `extract(['is_staff' => '1'], EXTR_SKIP)` created `$is_staff` with the value `'1'`. Skipping a collision is not the same as ignoring the request.

**`EXTR_IF_EXISTS`.** This flag only imports a key when that variable already exists. It still overwrites that variable. With `$authenticated = false`, `extract(['authenticated' => '1', 'role' => 'admin'], EXTR_IF_EXISTS)` changed `$authenticated` to `'1'` and did not create `$role`. Do not treat `EXTR_IF_EXISTS` as a way to keep request data from replacing your variables.

**`EXTR_PREFIX_ALL`.** `extract($_GET, EXTR_PREFIX_ALL, 'req')` left `$authenticated` as `false` and stored the request value in `$req_authenticated`. A prefix avoids the collision, but the clearer fix is not to import the request at all.

**Reading the key instead.** This kept the flag under the script's control:

```php
$authenticated = false;
$name = is_string($_GET['name'] ?? null) ? $_GET['name'] : '';

if ($authenticated) {
    echo "ACCESS GRANTED\n";
} else {
    echo "ACCESS DENIED\n";
}
```

With `$_GET = ['authenticated' => '1', 'name' => 'sam']`, this printed `ACCESS DENIED`, and `$name` was `sam`.

## Other keys the demo tried

These are edge cases from the same PHP 8.4.23 run, not a separate attack path you need in order to fix the overwrite above.

- A key named `_SERVER` replaced `$_SERVER` with the array `['injected' => 'yes']`. A key named `_GET` likewise replaced `$_GET`.
- A key named `GLOBALS` did not change an existing `$marker` variable.
- Inside a method, a key named `this` stopped with `Fatal error: Uncaught Error: Cannot re-assign $this`.
- Inside a method, a key named `role` set a local `$role`. The object property `$this->role` stayed `'user'`.
- The key `123bad` was not imported. The key `ok_name` in the same array was imported. A numeric string key `'0'` imported nothing: the return value was `0`.

## Read the keys you expect

Do not call `extract()` on `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE` or `$_FILES`.

Assign each value you mean to use:

```php
$name = is_string($_POST['name'] ?? null) ? $_POST['name'] : '';
$email = is_string($_POST['email'] ?? null) ? $_POST['email'] : '';
```

If you are cleaning up old code, search for `extract(` and check what array is passed in. A call such as `extract($row)` on a database row is a different case from a call on request data, but it can still overwrite a variable that happens to share a column name. Prefer naming the fields you use.

The manual's note says that if you do use `extract()` on untrusted data, you should use a non-overwriting flag such as `EXTR_SKIP`, and that you should extract in the same order as `variables_order` in `php.ini`. The demo shows the limit of that advice: `EXTR_SKIP` protects a name that already exists, and it still creates a variable for a new key. Leaving `extract()` off request arrays avoids both cases.

## Checklist

1. Search the codebase for `extract(`.
2. If the array comes from the request, cookies or uploaded-file metadata, replace the call with assignments of the keys you expect.
3. Do not rely on `EXTR_SKIP` or `EXTR_IF_EXISTS` to make request data safe to import.
4. On a local or staging copy, send a parameter whose name matches a variable the script sets itself, and confirm that variable does not change.

If you want an authorized review of request handling on a PHP site, see [services](/services).

## Sources

- [PHP: extract](https://www.php.net/manual/en/function.extract.php)
