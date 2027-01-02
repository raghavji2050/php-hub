---
categories: [PHP, Security]
title: "PHP Dynamic Class Names: A Request Value Can Choose Which Class Is Created"
seoTitle: "PHP new $class and Request Data: Don't Let Input Pick the Class"
date: 2027-01-02
description: "new $class uses a string as the name of the class to instantiate, and the constructor runs. If that string comes from the request, the request can create a class you did not mean to expose. Keep the name on an allow-list, or map a short key to a class you chose."
summary: "In a local demo on PHP 8.4.23, new $type with a request value of AdminNote ran the AdminNote constructor. The same happened when the name was uppercase or had a leading backslash. stdClass was created too. An array was rejected by PHP itself. A strict allow-list rejected the uppercase name, the backslash name and stdClass, and a small map of keys created only the classes the script named."
tags: ["php", "security", "dynamic-class", "instantiation"]
hero: "posts/php-dynamic-class-names-hero.webp"
heroAlt: "Three rounded panels on a dark navy background, the middle one amber and lifted, beside a teal shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP manual pages for classes and objects, and for constructors and destructors. The results come from a local demo on PHP 8.4.23, run on 2 Jan 2027. Other PHP versions were not tested.*

PHP can create an object from a class name stored in a variable. The manual shows this form:

```php
$className = 'SimpleClass';
$instance = new $className(); // new SimpleClass()
```

That is useful when your own code chooses the name. It is a problem when the request chooses the name.

```php
class PublicPage
{
    public function __construct()
    {
        echo "public page constructed\n";
    }
}

class AdminNote
{
    public function __construct()
    {
        echo "admin note constructed\n";
    }
}

$type = $_GET['type'] ?? 'PublicPage';
$page = new $type();
```

If the query string contains `type=AdminNote`, `new $type()` creates an `AdminNote` and runs its constructor. The script never wrote that class name at the `new` expression. The request did.

The constructor runs as soon as the object is created. The manual says that classes which have a constructor method call it on each newly created object. So the request does not need to call a method afterwards for that constructor code to run.

## What the demo showed

The demo set `$_GET` in the script, to stand in for a query string. It did not use a web server.

**A class defined in the script.** With `$_GET = ['type' => 'AdminNote']`, `new $type()` printed `admin note constructed` and created `AdminNote`.

**Uppercase names.** With the name `ADMINNOTE`, the same class was created and the constructor printed `admin note constructed`. The PHP manual says declared class names are case-insensitive for the ASCII letters `A` to `Z`.

**A leading backslash.** With the name `\AdminNote`, the constructor still printed `admin note constructed`.

**A built-in class.** With the name `stdClass`, PHP created a `stdClass` object. The name does not have to be a class you wrote.

**An object used as the class name.** The manual also shows `new $obj1()` when `$obj1` holds an object: it creates a new instance of that object's class. In the demo, passing an existing `PublicPage` object to `new` created another `PublicPage`. A request value is normally a string or an array, but a value that is already an object is still a class choice.

**Names that do not create an object.** The name `DoesNotExist` stopped with `Error: Class "DoesNotExist" not found`. An empty string stopped with `Error: Class "" not found`. A leading space stopped with `Error: Class " AdminNote" not found`. An abstract class stopped with `Error: Cannot instantiate abstract class BaseThing`. An interface stopped with `Error: Cannot instantiate interface Named`.

**An array.** A query string can turn the parameter into an array, for example `type[]=AdminNote`. In the demo, passing an array stopped with `Error: Class name must be a valid object or a string`. That error is not a substitute for your own check. Reject anything that is not a string before you use it as a class name.

## Keep the class name under the script's control

Compare the request value with a short allow-list, and require a string:

```php
$allowed = ['PublicPage', 'AdminNote'];
$type = is_string($_GET['type'] ?? null) ? $_GET['type'] : '';

if (!in_array($type, $allowed, true)) {
    http_response_code(400);
    echo "Unknown type\n";
    return;
}

$page = new $type();
```

In the demo, `AdminNote` passed. `ADMINNOTE`, `\AdminNote`, `stdClass` and an array were rejected. The third argument `true` makes `in_array()` compare strictly, so the uppercase name and the backslash name do not match the allow-list even though PHP would have created the class.

If you want to accept a different spelling, normalise the string yourself first, then compare the normalised value with the allow-list. Do not loosen the comparison.

A map avoids using a class name from the request:

```php
$types = [
    'public' => PublicPage::class,
    'note' => AdminNote::class,
];

$key = is_string($_GET['type'] ?? null) ? $_GET['type'] : '';

if (!array_key_exists($key, $types)) {
    http_response_code(400);
    echo "Unknown type\n";
    return;
}

$class = $types[$key];
$page = new $class();
```

With `type=note`, the map created `AdminNote`. With `type=stdClass` or `type=AdminNote`, the key was missing and the demo rejected it. The request chooses a key. The class names stay in the script.

## Checklist

1. Search the codebase for `new $`, and for other places that turn a request value into a class name.
2. Reject any type value that is not a string.
3. Compare the string with a short allow-list using `true` as the third argument to `in_array()`, or look the value up as a key in a map of classes you wrote.
4. Remember that creating the object runs its constructor.
5. On a local or staging copy, send a class name the script did not mean to expose, and confirm that class is not created.

Related lessons: [PHP variable functions](/lessons/2027-01-01-php-variable-functions-request-chosen-name) and [PHP variable variables](/lessons/2026-12-31-php-variable-variables-request-chosen-name).

If you want an authorized review of request handling on a PHP site, see [services](/services).

## Sources

- [PHP: Classes and Objects](https://www.php.net/manual/en/language.oop5.basic.php)
- [PHP: Constructors and Destructors](https://www.php.net/manual/en/language.oop5.decon.php)
