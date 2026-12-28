---
categories: [PHP, Security]
title: "Zip Slip in PHP: Check Archive Entry Names Before You Extract"
seoTitle: "Zip Slip in PHP: Safe ZipArchive Extraction of Uploaded Archives"
date: 2026-12-28
description: "A ZIP entry can be named ../outside/file.txt. ZipArchive::extractTo kept that name inside the destination in a local PHP 8.4.23 demo, but a hand-written extraction loop wrote the file outside it."
summary: "In a local demo on PHP 8.4.23 with libzip 1.11.4, ZipArchive::extractTo kept entries named with ../ inside the destination folder. A loop that joined each entry name to the destination and wrote it with file_put_contents wrote those files outside the destination. Rejecting entry names with .. segments, then extracting only the remaining names, kept the safe files and skipped the rest."
tags: ["php", "security", "zip", "path-traversal"]
hero: "posts/php-zip-slip-archive-extraction-hero.webp"
heroAlt: "A glowing teal archive box opening onto stacked folders, with one amber arrow stopped before it leaves the box, beside a shield"
---

*This lesson was drafted with AI assistance and checked against the PHP manual, the OWASP path traversal page and the Android Developers page on zip path traversal. The results come from a local demo on PHP 8.4.23 with libzip 1.11.4, run on 28 Dec 2026. Other PHP or libzip versions were not tested.*

An uploaded ZIP is not just a bundle of files. Each entry stores its own name, and that name can contain `../`. If your code joins that name to a destination folder and writes the file, the write can land outside the folder. That archive extraction bug is often called zip slip.

## What the demo showed

The demo built a ZIP with four entries:

| Entry name | Role |
|---|---|
| `readme.txt` | Normal file |
| `docs/guide.txt` | Normal nested file |
| `../outside/escaped.txt` | Name that walks up one directory |
| `nested/../../outside/escaped2.txt` | Name that walks up after a folder |

Three extractions were run against sibling folders named `dest-extractto`, `dest-manual` and `dest-safe`, with an `outside` folder next to them.

**`ZipArchive::extractTo()`** returned `true`. Both `../` entries ended up *inside* the destination, as `dest-extractto/outside/escaped.txt` and `dest-extractto/outside/escaped2.txt`. The `outside` folder next to the destination was not written by this step. An absolute entry name, tested separately, was also stored under the destination rather than at that absolute path. This is the result on this PHP and libzip version only.

**A manual loop** did leave the destination. It read each name with `getNameIndex()`, joined it to the destination path, created parent directories, and wrote the contents with `file_put_contents()`:

```php
$target = $dest . '/' . $name;
file_put_contents($target, $zip->getFromIndex($i));
```

After that loop, `outside/escaped.txt` contained `escaped by manual join`, and `outside/escaped2.txt` existed too. The operating system resolves `..`, so the joined path is not confined to `$dest`.

## Reject unsafe entry names

Check the stored name before you write anything. Treat both `/` and `\` as separators, reject an absolute name, and reject any path segment that is `..`.

```php
function entry_is_safe(string $name): bool
{
    if ($name === '' || str_contains($name, "\0")) {
        return false;
    }

    $name = str_replace('\\', '/', $name);

    if (str_starts_with($name, '/') || preg_match('/^[A-Za-z]:\//', $name) === 1) {
        return false;
    }

    foreach (explode('/', $name) as $part) {
        if ($part === '..') {
            return false;
        }
    }

    return true;
}
```

Then extract only the names that passed, and let `extractTo()` write them:

```php
$zip = new ZipArchive();
if ($zip->open($path) !== true) {
    throw new RuntimeException('Could not open archive');
}

$safe = [];
for ($i = 0; $i < $zip->numFiles; $i++) {
    $name = $zip->getNameIndex($i);
    if ($name !== false && entry_is_safe($name)) {
        $safe[] = $name;
    }
}

if ($safe !== []) {
    $zip->extractTo($destination, $safe);
}
$zip->close();
```

In the demo, this kept `readme.txt` and `docs/guide.txt`, and rejected `../outside/escaped.txt` and `nested/../../outside/escaped2.txt`. The safe destination contained only the two normal files.

Do not "clean" a bad name by stripping `../` and extracting it anyway. Reject the entry.

## Where this shows up

The risky pattern is a custom extractor: plugin installers, theme uploads, import tools, and any code that copies entries out with the `zip://` stream or `getFromIndex()` and then writes the path itself. Prefer `extractTo()` over a hand-written join, and still reject names that contain `..`, because you may not control which library version runs later, and because a later step might reuse the stored name.

Extract into a directory that is not web-accessible, and do not execute extracted files. An archive upload is still an upload: see [Safe File Uploads in PHP and Laravel](/lessons/2026-11-08-safe-file-uploads-php-laravel-validation-storage). The same `../` idea in ordinary file paths is covered in [Path Traversal in PHP and Laravel](/lessons/2026-11-14-path-traversal-php-laravel-realpath).

## Limits of this check

This check looks at the entry name. It does not limit archive size, entry count, or compression ratio, so it is not protection against a zip bomb. It also does not decide whether the extracted files are safe to serve. The demo did not cover TAR, RAR or 7z. Android's zip path traversal guidance notes that similar problems can arise in libraries for those formats.

## Checklist

1. List entry names with `getNameIndex()` before extracting an uploaded archive.
2. Reject absolute names and any name with a `..` segment.
3. Extract the remaining names with `ZipArchive::extractTo()`, not by joining the name yourself.
4. On a local or staging copy, upload a ZIP that contains `../outside/escaped.txt` and confirm nothing is written outside the destination.

If you want an authorized review of upload and import paths on a PHP site, see [services](/services).

## Sources

- [PHP: ZipArchive::extractTo](https://www.php.net/manual/en/ziparchive.extractto.php)
- [PHP: ZipArchive::getNameIndex](https://www.php.net/manual/en/ziparchive.getnameindex.php)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [Android Developers: Zip Path Traversal](https://developer.android.com/privacy-and-security/risks/zip-path-traversal)
