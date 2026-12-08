---
categories: [PHP, Laravel]
title: "PHP Type Juggling: Why == Breaks Token and Password Checks (Use === and hash_equals)"
seoTitle: "PHP Type Juggling and Loose Comparison: Magic Hashes, in_array, switch and hash_equals"
date: 2026-12-08
description: "PHP's loose == comparison converts types before comparing. Learn how magic 0e hashes, JSON booleans, in_array and switch can make security checks pass when they shouldn't, and how === , match, strict in_array and hash_equals fix it."
summary: "Never compare secrets, tokens, hashes or roles with ==. Use hash_equals for secrets, === for everything else, pass true as the third argument to in_array and array_search, prefer match over switch, and validate that input is actually a string."
tags: ["php", "laravel", "type-juggling", "authentication", "security", "best-practices"]
hero: "posts/php-type-juggling-hero.webp"
heroAlt: "An old brass balance scale on a dark wooden desk at night, a small brass key in one pan and a crumpled paper slip in the other, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the PHP manual and the PHP 8.0 "Saner string to number comparisons" RFC. Every result shown below was produced by running the code on PHP 8.4.23.*

Quick answer: `==` in PHP compares values **after converting their types**. That is handy for templates and terrible for security checks. A token check written with `==` can pass for a JSON `true`, and two different MD5 hashes can be "equal". Use `hash_equals()` for secrets and `===` for everything else.

## What loose comparison actually does

With `==`, PHP tries to make both sides the same type first. Two strings that both *look like numbers* are compared **as numbers**:

```php
var_dump("1" == "01");     // true
var_dump("10" == "1e1");   // true  ("1e1" is 10 in scientific notation)
var_dump(100 == "1e2");    // true
var_dump(null == false);   // true
var_dump(true == "any-secret"); // true: a non-empty string is truthy
```

PHP 8.0 fixed the worst old case: `0 == "abc"` used to be `true` and is now `false`, because a number is only compared numerically with a string that is actually numeric ([RFC](https://wiki.php.net/rfc/string_to_number_comparison)). But numeric-looking strings and booleans still juggle on PHP 8.

## Bug 1: "magic" hashes that start with 0e

A string like `0e462097431906509019562988736854` is a valid number in scientific notation: 0 × 10^462…, which is just 0. So any two hashes of the form `0e` followed only by digits are loosely equal:

```php
md5("240610708"); // '0e462097431906509019562988736854'
md5("QNKCDZO");   // '0e830400451993494058024219903391'

var_dump(md5("240610708") == md5("QNKCDZO"));          // true  (!)
var_dump(md5("240610708") === md5("QNKCDZO"));         // false
var_dump(hash_equals(md5("240610708"), md5("QNKCDZO"))); // false
```

If you ever check `if ($storedHash == md5($input))` (or sha1, or any hex hash), an attacker who finds an input whose hash is also `0e` + digits gets in. Use `password_hash()`/`password_verify()` for passwords (see [password hashing in PHP](/lessons/2026-11-03-password-hashing-in-php-password-hash-verify-rehash)) and `hash_equals()` for every other hash or token.

## Bug 2: a JSON boolean beats your secret

JSON bodies keep types. If a client sends `{"token": true}`, PHP gets a real boolean, and `true == "s3cr3t"` is `true`:

```php
$in = json_decode('{"token": true}', true);

if ($in['token'] == $expectedToken) { /* runs! */ }   // true == "s3cr3t" → true
if ($in['token'] === $expectedToken) { /* safe */ }   // false
```

`hash_equals()` is also safe here: it requires strings and throws a `TypeError` when given `true`, so the check cannot silently pass.

In Laravel, `$request->input('token')` returns the JSON value as-is, so the same bug applies. Validate the type first:

```php
$data = $request->validate([
    'token' => ['required', 'string'],
]);

if (! hash_equals($expectedToken, $data['token'])) {
    abort(403);
}
```

## Bug 3: in_array, array_search and switch are loose by default

```php
in_array("1e1", ["10"]);        // true  (loose)
in_array("1e1", ["10"], true);  // false (strict)
array_search("1e1", ["a" => "10"]); // 'a'

$x = "1e1";
switch ($x) {
    case "10": echo "matched 10"; break; // this runs: switch uses ==
}

echo match ($x) {
    "10" => "matched 10",
    default => "default",           // this runs: match uses ===
};
```

Allow-lists built with `in_array()` (allowed roles, plan IDs, file extensions, redirect hosts) should always pass `true` as the third argument. Prefer `match` over `switch` when the branches decide access.

## Why hash_equals and not just ===

`===` fixes the type problem, but it can stop comparing at the first differing byte. `hash_equals()` is documented as a timing-attack-safe comparison: it takes the same time no matter where the strings differ. Put the **known** value first and the **user** value second: `hash_equals($known, $userInput)`.

## Checklist

- [ ] No `==` or `!=` on tokens, API keys, hashes, signatures, roles or IDs used for access
- [ ] Secrets and hashes compared with `hash_equals($known, $user)`
- [ ] Passwords checked only with `password_verify()`
- [ ] `in_array()` / `array_search()` called with `true` as the third argument in security code
- [ ] `match` instead of `switch` where branches grant access
- [ ] Request fields validated as `string` before comparing (Laravel `'string'` rule)
- [ ] Optional: `declare(strict_types=1);` in new files (it affects function arguments, not `==`)

**How it's asked in interviews:** "Why is `md5('240610708') == md5('QNKCDZO')` true in PHP?" Both hashes are `0e` followed by digits, so `==` compares them as the number 0. Use `===` or `hash_equals()`.

**Where it applies in real work:** API key and webhook token checks, password reset and invite links, legacy MD5/SHA1 login code, role allow-lists and JSON APIs. If you'd like your auth code reviewed for bugs like this, see [PHP Hub services](/services). Related: [Secure random tokens in PHP and Laravel](/lessons/2026-11-10-secure-random-tokens-php-laravel-random-bytes), [Verify webhook signatures](/lessons/2026-11-26-verify-webhook-signatures-php-laravel).

## Sources

- PHP manual: [Comparison operators](https://www.php.net/manual/en/language.operators.comparison.php), [PHP type comparison tables](https://www.php.net/manual/en/types.comparisons.php), [match](https://www.php.net/manual/en/control-structures.match.php)
- PHP manual: [hash_equals()](https://www.php.net/manual/en/function.hash-equals.php), [in_array()](https://www.php.net/manual/en/function.in-array.php), [array_search()](https://www.php.net/manual/en/function.array-search.php)
- PHP RFC: [Saner string to number comparisons](https://wiki.php.net/rfc/string_to_number_comparison) (PHP 8.0)
- Laravel 12: [Validation, the string rule](https://laravel.com/docs/12.x/validation#rule-string)
