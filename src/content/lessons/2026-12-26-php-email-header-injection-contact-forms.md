---
categories: [PHP, WordPress, Laravel]
title: "Contact Form Email Header Injection: A Line Break Can Add a Bcc"
seoTitle: "Email Header Injection in PHP mail(), WordPress wp_mail() and Laravel: Validate the Reply-To Address"
date: 2026-12-26
description: "In a local demo, a visitor's email address with a line break added a Bcc header when it was pasted into a string of mail headers for PHP mail() or WordPress wp_mail(). Validating the address stopped it."
summary: "In a local demo on PHP 8.4.23, a contact form address containing a line break added a separate Bcc header when it was placed in a string of headers passed to PHP mail() or to WordPress 7.2 wp_mail(). Passing an array of headers to mail() threw a ValueError instead, and Laravel 13.49 refused line breaks in addresses. Checking the address with filter_var(), is_email() or the email validation rule rejected the payload."
tags: ["php", "wordpress", "laravel", "security", "email"]
hero: "posts/php-email-header-injection-hero.webp"
heroAlt: "A glowing teal envelope on a dark background with a smaller amber envelope branching off it, next to a second teal envelope covered by a shield with a check mark"
---

*This lesson was drafted with AI assistance and checked against the PHP, WordPress and Laravel documentation. The results come from a local demo (PHP 8.4.23, WordPress 7.2, Laravel 13.49.0) run on 26 Dec 2026. Mail was captured by a small script set as `sendmail_path`, so nothing was delivered.*

A contact form usually sends the message to you and sets `Reply-To` to the visitor's address, so you can answer with one click. Email headers are separated by line breaks. If the visitor's address contains a line break, it can end the `Reply-To` line and start a header of its own, such as `Bcc:`. Your form then sends copies to addresses you never chose.

## PHP mail() with a string of headers

```php
$email = $_POST['email']; // "visitor@example.com\r\nBcc: extra@example.net"
mail('owner@example.com', 'Contact form', $_POST['message'], "From: site@example.com\r\nReply-To: $email");
```

The captured message:

```text
To: owner@example.com
Subject: Contact form
From: site@example.com
Reply-To: visitor@example.com
Bcc: extra@example.net
```

A bare `\n` in place of `\r\n` did the same. `mail()` returned `true` every time.

The same line break in the `$subject` or `$to` argument did not add a header. It was replaced with spaces.

The PHP manual warns about this: "If outside data are used to compose this header, the data should be sanitized so that no unwanted headers could be injected."

## An array of headers is checked

Since PHP 7.2, `additional_headers` can be an array. In the demo, an array refused the line break:

```php
mail('owner@example.com', 'Contact form', $message, [
    'From' => 'site@example.com',
    'Reply-To' => $email,
]);
```

```text
ValueError: Header "From" contains CRLF characters that are used as a line separator and are not allowed in the header
```

A bare `\n` or `\r` threw a `ValueError` too. That protects you only if the exception is handled. An uncaught `ValueError` is an error page, so still validate the input.

## WordPress wp_mail()

`wp_mail()` accepts headers as a string or as an array. The two behaved differently:

```php
wp_mail('owner@example.com', 'Contact form', 'Hello', "Reply-To: $email");   // string
wp_mail('owner@example.com', 'Contact form', 'Hello', ["Reply-To: $email"]); // array
```

| Headers passed as | Result in the demo |
|---|---|
| String | A separate `Bcc: extra@example.net` header was added |
| Array | No `Bcc`, and the `Reply-To` header was dropped |

The string form is split into lines inside `wp_mail()`, so the injected `Bcc:` line is read as its own header. Don't rely on the array form to clean input. Dropping `Reply-To` is not the same as rejecting the request.

WordPress core already guards its own comment notification emails by replacing line breaks in the comment author fields. Your own form code has to do its own checks.

## Laravel

Laravel sends mail through Symfony Mailer. In Laravel 13.49.0, putting the payload in an address threw an exception:

```text
InvalidArgumentException: Email addresses may not contain line break characters.
```

This happened for `replyTo()`, `from()` and `to()`. A line break in the subject or in a custom text header was folded onto a continuation line, so it did not become a new header. A line break in a display name was removed.

## The fix: validate the address

Check the visitor's address before it goes anywhere near a header, and reject it if the check fails.

**Plain PHP:**

```php
$email = $_POST['email'] ?? '';
if (! is_string($email) || filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    http_response_code(422);
    exit('Please enter a valid email address.');
}
mail('owner@example.com', 'Contact form', (string) ($_POST['message'] ?? ''), [
    'From' => 'site@example.com',
    'Reply-To' => $email,
]);
```

**WordPress:**

```php
$email = isset($_POST['email']) && is_string($_POST['email'])
    ? wp_unslash($_POST['email'])
    : '';
if (! is_email($email)) {
    wp_die('Please enter a valid email address.', '', ['response' => 422]);
}
wp_mail('owner@example.com', 'Contact form', $message, ['Reply-To: ' . $email]);
```

**Laravel:**

```php
$data = $request->validate(['email' => 'required|email']);
Mail::raw($request->string('message'), function ($m) use ($data) {
    $m->to('owner@example.com')->subject('Contact form')->replyTo($data['email']);
});
```

In the demo, `filter_var($email, FILTER_VALIDATE_EMAIL)`, WordPress `is_email()` and Laravel's `email` rule (also `email:rfc`, `email:strict` and `email:filter`) all rejected the address with the line break and accepted `visitor@example.com`. After validation, each fixed version sent a normal message with `Reply-To: visitor@example.com` and no `Bcc`.

`sanitize_email()` is not a substitute for the check. On the payload it returned `visitor@example.comBccextraexample.net`: the line break was removed, but so were `@`, `:` and the space, and the result is not the visitor's address.

Keep the visitor's name out of headers too, or strip line breaks from it. Put the name and message in the body, where a line break is harmless.

## Checklist

1. Validate every visitor-supplied email address before using it in a header.
2. In plain PHP, pass headers to `mail()` as an array.
3. Reject bad input with a clear error instead of silently changing it.
4. Test your form with an address followed by `\r\nBcc:` on a local copy, and inspect what would be sent.

## Sources

- [PHP: mail()](https://www.php.net/manual/en/function.mail.php)
- [PHP: filter_var()](https://www.php.net/manual/en/function.filter-var.php)
- [WordPress: wp_mail()](https://developer.wordpress.org/reference/functions/wp_mail/)
- [WordPress: is_email()](https://developer.wordpress.org/reference/functions/is_email/)
- [Laravel: Validation, the email rule](https://laravel.com/docs/validation#rule-email)
- [Laravel: Mail](https://laravel.com/docs/mail)
