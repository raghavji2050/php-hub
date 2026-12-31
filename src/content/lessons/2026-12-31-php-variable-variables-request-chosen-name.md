---
categories: [PHP, Security]
title: "PHP Variable Variables: A Request Value Can Choose Which Variable to Change"
seoTitle: "PHP Variable Variables and Request Data: Don't Let Input Pick the Variable Name"
date: 2026-12-31
description: "A variable variable uses a string as the name of another variable. If that string comes from the request, the request can overwrite a flag your code already set, or read a variable you did not mean to expose. Keep the name on an allow-list, or store the values in an array."
summary: "In a local demo on PHP 8.4.23, assigning through a request-chosen name changed $authenticated from false to '1', and the next check printed ACCESS GRANTED. A loop that copied every query key into a variable did the same. Reading through a request-chosen name returned a variable the script had not meant to print. An allow-list of names left the flag false, and a settings array did the same without variable variables."
tags: ["php", "security", "variable-variables", "variable-overwrite"]
hero: "posts/php-variable-variables-hero.webp"
heroAlt: "Glowing teal tiles on a dark navy background, with an amber pointer aimed at one tile and a shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP manual page for variable variables. The results come from a local demo on PHP 8.4.23, run on 31 Dec 2026. Other PHP versions were not tested.*

A variable variable takes the value of one variable and uses that value as the name of another variable. The PHP manual shows the idea with two dollar signs:

```php
$a = 'hello';
$$a = 'world';
```

After those two lines, `$hello` holds `'world'`. The name came from the contents of `$a`.

That is useful when your own code chooses the name. It is a problem when the request chooses the name.

```php
$authenticated = false;
$name = $_GET['name'];
$$name = $_GET['value'];

if ($authenticated) {
    echo "ACCESS GRANTED\n";
} else {
    echo "ACCESS DENIED\n";
}
```

If the query string contains `name=authenticated&value=1`, the assignment `$$name = $_GET['value']` writes `'1'` into `$authenticated`. The flag was set to `false` on the line above.

## What the demo showed

The demo set `$_GET` in the script, to stand in for a query string. It did not use a web server.

**Assignment through a chosen name.** With `$_GET = ['name' => 'authenticated', 'value' => '1']` and `$authenticated = false` before the assignment, `$authenticated` became the string `'1'`. The `if` treated that string as true and printed `ACCESS GRANTED`.

**Copying every query key into a variable.** Old code sometimes does this:

```php
foreach ($_GET as $key => $value) {
    $$key = $value;
}
```

With `$_GET = ['authenticated' => '1', 'page' => 'home']` and `$authenticated = false` before the loop, `$authenticated` became `'1'` and the check printed `ACCESS GRANTED`. The loop also created `$page` with the value `home`. This is the same kind of overwrite as calling [`extract()`](/lessons/2026-12-30-php-extract-variable-overwrite-request-data) on the request: the request supplies both the name and the value.

**Reading through a chosen name.** The same syntax can read a variable:

```php
$secret_note = 'internal-only';
$public_note = 'hello';
$field = $_GET['field'];
echo $$field;
```

With `$_GET = ['field' => 'secret_note']`, the demo printed `internal-only`. The script never named `$secret_note` in the `echo`. The request did.

**Allow-list of names.** Checking the name before using it kept the flag unchanged:

```php
$authenticated = false;
$allowed = ['theme', 'lang'];
$name = is_string($_GET['name'] ?? null) ? $_GET['name'] : '';

if (in_array($name, $allowed, true)) {
    $$name = $_GET['value'];
}
```

With `name=authenticated&value=1`, `$authenticated` stayed `false` and the check printed `ACCESS DENIED`. With `name=theme&value=dark`, `$theme` became `dark`. The allow-list still uses a variable variable, but only for names the script chose in advance.

**An array instead.** A map avoids variable variables:

```php
$settings = ['theme' => 'light', 'lang' => 'en'];
$name = is_string($_GET['name'] ?? null) ? $_GET['name'] : '';

if (array_key_exists($name, $settings)) {
    $settings[$name] = is_string($_GET['value'] ?? null) ? $_GET['value'] : '';
}
```

With `name=authenticated`, `$settings['theme']` stayed `light`, and `$authenticated` stayed `false`. With `name=theme&value=dark`, `$settings['theme']` became `dark`. The request can update a key that already exists in `$settings`. It cannot create a variable in the script's scope.

## Dynamic property names

The same idea applies to a property name. `$object->$prop` uses the value of `$prop` as the property name.

In the demo, a `User` object started with `$role = 'user'`. With `$_GET = ['prop' => 'role', 'value' => 'admin']`, `$u->$prop = $_GET['value']` changed `$u->role` to `admin`. Allowing only the property name `name` left `$role` as `user`.

Inside a method, assigning through the name `role` changed the local `$role` to `admin` and left the property `$this->role` as `user`. A variable variable writes a variable in the current scope. It does not, by itself, write an object property.

## Other names the demo tried

These are edge cases from the same PHP 8.4.23 run.

- The name `_GET` replaced `$_GET` with the array `['injected' => 'yes']`. The name `_SERVER` replaced `$_SERVER` the same way.
- The name `GLOBALS` did not change an existing `$marker` variable.
- Inside a method, the name `this` stopped with `Error: Cannot re-assign $this`.
- An empty name did not throw. The assignment created a variable whose name is the empty string, with the value `x`.
- The name `'0'` created a variable that could be read back as `zero`.
- Reading a name that did not exist produced `Warning: Undefined variable $does_not_exist` and `NULL`.

## Keep the name under the script's control

Do not use a request value, a cookie value, or uploaded-file metadata as the name in `$$name` or `$object->$prop`.

Prefer an array whose keys you already know, and check the requested key with `array_key_exists()` or a strict `in_array()`. If you keep a variable variable, compare the name with a short allow-list first, using `true` as the third argument to `in_array()` so the comparison is strict.

If you are cleaning up old code, search for `$$`. Also search for a `foreach` over `$_GET`, `$_POST`, `$_REQUEST` or `$_COOKIE` that assigns to `$$key`.

## Checklist

1. Search the codebase for `$$` and for `->$`.
2. If the name comes from the request, replace the variable variable with an array lookup, or reject any name that is not on an allow-list.
3. Do not copy request arrays into local variables with `$$key = $value`.
4. On a local or staging copy, send a name that matches a variable the script sets itself, and confirm that variable does not change.

Related lesson: [PHP extract() on request data](/lessons/2026-12-30-php-extract-variable-overwrite-request-data).

If you want an authorized review of request handling on a PHP site, see [services](/services).

## Sources

- [PHP: Variable variables](https://www.php.net/manual/en/language.variables.variable.php)
- [PHP: extract](https://www.php.net/manual/en/function.extract.php)
