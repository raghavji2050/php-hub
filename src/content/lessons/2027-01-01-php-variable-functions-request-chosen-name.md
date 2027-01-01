---
categories: [PHP, Security]
title: "PHP Variable Functions: A Request Value Can Choose Which Function Runs"
seoTitle: "PHP Variable Functions and Request Data: Don't Let Input Pick the Function"
date: 2027-01-01
description: "A variable function uses a string as the name of the function to call. If that string comes from the request, the request can run a function you did not mean to expose, including a built-in function or a public static method. Keep the name on an allow-list, or map a short key to a function you chose."
summary: "In a local demo on PHP 8.4.23, calling a request-chosen name ran show_admin_note, and the same call worked when the name was uppercase or had a leading backslash. The built-in phpversion returned 8.4.23. An array from action[]=Report&action[]=secret called Report::secret. A strict allow-list rejected those other names, and a small map of keys did the same without calling a request-supplied function name."
tags: ["php", "security", "variable-functions", "callables"]
hero: "posts/php-variable-functions-hero.webp"
heroAlt: "Glowing teal circles in a row on a dark navy background, with one amber circle pulled forward and a shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP manual pages for variable functions, user-defined functions and call_user_func(). The results come from a local demo on PHP 8.4.23, run on 1 Jan 2027. Other PHP versions were not tested.*

A variable function takes the value of a variable and uses that value as the name of the function to call. The PHP manual describes it this way: if a variable name has parentheses appended to it, PHP looks for a function with the same name as whatever the variable evaluates to, and tries to execute it.

```php
function show_public(): void
{
    echo "public page\n";
}

$func = 'show_public';
$func();
```

That is useful when your own code chooses the name. It is a problem when the request chooses the name.

```php
function show_public(): void
{
    echo "public page\n";
}

function show_admin_note(): void
{
    echo "admin note\n";
}

$action = $_GET['action'] ?? 'show_public';
$action();
```

If the query string contains `action=show_admin_note`, the call `$action()` runs `show_admin_note()`. The script never wrote that name at the call site. The request did.

## What the demo showed

The demo set `$_GET` in the script, to stand in for a query string. It did not use a web server.

**A function defined in the script.** With `$_GET = ['action' => 'show_admin_note']`, `$action()` printed `admin note`.

**Uppercase names.** With `action=SHOW_ADMIN_NOTE`, the same function ran and printed `admin note`. The PHP manual says function names are case-insensitive for the ASCII characters `A` to `Z`.

**A leading backslash.** With the name `\show_admin_note`, the call still printed `admin note`.

**A built-in function.** With `action=phpversion`, the call returned `'8.4.23'`. The name does not have to be a function you wrote.

**Names that do not call anything.** `action=does_not_exist_fn` stopped with `Error: Call to undefined function does_not_exist_fn()`. `action=echo` stopped with `Error: Call to undefined function echo()`. The manual says variable functions do not work with language constructs such as `echo`, `print`, `unset()`, `isset()`, `empty()`, `include` and `require`.

**A space around the name.** A leading space or a trailing space did not match `show_public`. Each call stopped with `Error: Call to undefined function`.

## Arrays and `Class::method` strings

A query string can turn the parameter into an array. `action[]=Report&action[]=secret` makes `$_GET['action']` the array `['Report', 'secret']`.

The manual shows that an array callable can be called with the variable-function syntax. In the demo, `$action()` on that array called the public static method `Report::secret` and printed `static secret`. The string `'Report::secret'` did the same.

An array with one element, `['show_admin_note']`, stopped with `Error: Array callback must have exactly two elements`. An array that named a private static method stopped with `Error: Call to private method Report::hidden() from global scope`.

So checking only that the value is a string is not enough if you skip the check when the value is an array. Reject anything that is not a string, and then compare that string with names you chose.

`call_user_func()` has the same issue when its first argument comes from the request. In the demo, `call_user_func('phpversion')` returned `'8.4.23'`.

## Keep the name under the script's control

Compare the request value with a short allow-list, and require a string:

```php
$allowed = ['show_public', 'show_admin_note'];
$action = is_string($_GET['action'] ?? null) ? $_GET['action'] : '';

if (!in_array($action, $allowed, true)) {
    http_response_code(400);
    echo "Unknown action\n";
    return;
}

$action();
```

In the demo, `show_admin_note` passed and printed `admin note`. `phpversion`, `SHOW_ADMIN_NOTE`, `\show_admin_note` and the array `['Report', 'secret']` were rejected. The third argument `true` makes `in_array()` compare strictly, so the uppercase name and the backslash name do not match the allow-list even though PHP would have called the function.

If you want to accept a different spelling, normalise the string yourself first, then compare the normalised value with the allow-list. Do not loosen the comparison.

A map avoids calling a name from the request:

```php
$handlers = [
    'public' => 'show_public',
    'note' => 'show_admin_note',
];

$key = is_string($_GET['action'] ?? null) ? $_GET['action'] : '';

if (!array_key_exists($key, $handlers)) {
    http_response_code(400);
    echo "Unknown action\n";
    return;
}

$handlers[$key]();
```

With `action=note`, the map called `show_admin_note`. With `action=phpversion`, the key was missing and the demo rejected it. The request chooses a key. The function names stay in the script.

## Method names

The same idea applies to a method name. `$object->$method()` uses the value of `$method` as the method name.

In the demo, a `Report` object ran `note()` when `$method` was `'note'`, and returned `instance note`. When `$method` was `'secret'`, the call reached the public static method `secret()` and returned `static secret`. Allow only method names you listed, or use a map from a short key to a method call you wrote out.

## Checklist

1. Search the codebase for a request value followed by `(`, and for `call_user_func(` or `call_user_func_array(` whose callback comes from the request.
2. Reject any action that is not a string.
3. Compare the string with a short allow-list using `true` as the third argument to `in_array()`, or look the value up as a key in a map of handlers you wrote.
4. Do the same for a method name used as `$object->$method()`.
5. On a local or staging copy, send a function name the script did not mean to expose, and confirm that function does not run.

Related lessons: [PHP variable variables](/lessons/2026-12-31-php-variable-variables-request-chosen-name) and [PHP extract() on request data](/lessons/2026-12-30-php-extract-variable-overwrite-request-data).

If you want an authorized review of request handling on a PHP site, see [services](/services).

## Sources

- [PHP: Variable functions](https://www.php.net/manual/en/functions.variable-functions.php)
- [PHP: User-defined functions](https://www.php.net/manual/en/functions.user-defined.php)
- [PHP: call_user_func](https://www.php.net/manual/en/function.call-user-func.php)
