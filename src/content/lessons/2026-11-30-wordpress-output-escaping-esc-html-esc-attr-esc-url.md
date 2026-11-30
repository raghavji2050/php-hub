---
categories: [PHP, WordPress, Security]
title: "Escaping Output in WordPress: esc_html(), esc_attr(), esc_url() and wp_kses()"
seoTitle: "WordPress Escaping: esc_html, esc_attr, esc_url, wp_kses Guide"
date: 2026-11-30
description: "Most WordPress XSS bugs come from echoing data with the wrong escaping function or none at all. Learn which function fits each output context, why you escape late, how wp_kses() keeps safe HTML, and how to pass data to JavaScript."
summary: "Escape every dynamic value at the moment you echo it, with the function that matches where it lands: esc_html() between tags, esc_attr() inside attributes, esc_url() for href and src, esc_textarea() in a textarea, wp_kses_post() or wp_kses() when some HTML must survive, and wp_json_encode() or wp_localize_script() for JavaScript. Sanitizing on input does not replace escaping on output."
tags: ["php", "wordpress", "security", "xss", "escaping"]
hero: "posts/wordpress-output-escaping-hero.webp"
heroAlt: "Glass funnel on a dark slate desk filtering colorful mosaic tiles into a neat row of plain white tiles, with a thin glowing teal line along the edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the WordPress Developer Handbook page on Escaping Data and the Developer Reference for esc_url(), esc_js() and wp_kses_post().*

Quick answer: in a theme or plugin, anything you `echo` that came from a user, an option, post meta, a shortcode attribute or an API must pass through an escaping function **at the point of output**, and the function must match the context: HTML text, attribute, URL, textarea, allowed HTML or JavaScript.

## The risky lines

```php
// Shortcode output in a plugin
$title = get_post_meta( $post_id, 'promo_title', true );
$link  = get_post_meta( $post_id, 'promo_link', true );

echo '<a href="' . $link . '" title="' . $title . '">' . $title . '</a>';
```

If an editor or an import puts `"><script>...</script>` in `promo_title`, or `javascript:...` in `promo_link`, that code runs in every visitor's browser. Stored XSS like this is a common finding in WordPress plugin audits.

## Fix: one escaping function per context

```php
echo '<a href="' . esc_url( $link ) . '" title="' . esc_attr( $title ) . '">'
    . esc_html( $title )
    . '</a>';
```

| Where the value lands | Use |
| --- | --- |
| Text between HTML tags | `esc_html()` |
| Inside an attribute (`title`, `class`, `value`, `data-*`) | `esc_attr()` |
| `href`, `src`, any URL | `esc_url()` |
| Inside `<textarea>` | `esc_textarea()` |
| HTML you want to keep (bio, rich text) | `wp_kses_post()` or `wp_kses()` with an allow-list |
| XML or feeds | `esc_xml()` |
| Numbers | `(int)`, `absint()`, `(float)` |

`esc_url()` returns an empty string when the URL uses a protocol outside `wp_allowed_protocols()`, so a `javascript:` link is dropped. Don't swap it for `esc_attr()` on URLs: the handbook calls `esc_attr( $url )` and even `esc_attr( esc_url( $url ) )` incorrect.

## Escape late, not early

The handbook's rule is to escape as late as possible, ideally in the `echo` itself:

```php
// Okay, but not great
$url  = esc_url( $url );
$text = esc_html( $text );
echo '<a href="' . $url . '">' . $text . '</a>';

// Better
echo '<a href="' . esc_url( $url ) . '">' . esc_html( $text ) . '</a>';
```

Late escaping is easy to review at a glance and can't be undone by code that changes the variable in between. When a function must build HTML in advance, store it in a variable ending in `_escaped`, `_safe` or `_clean` so reviewers know it was escaped.

Also escape the **whole** attribute value in one call, not each piece:

```php
// Correct
echo '<div id="' . esc_attr( $prefix . '-box' . $id ) . '">';
```

## When some HTML must survive: wp_kses()

`esc_html()` turns all tags into text. For content where you want a few tags to stay, use `wp_kses()` with an allow-list:

```php
echo wp_kses(
    $author_bio,
    array(
        'a'      => array( 'href' => array(), 'title' => array() ),
        'br'     => array(),
        'em'     => array(),
        'strong' => array(),
    )
);
```

Every other tag is stripped, and `<a>` keeps only `href` and `title`. `wp_kses_post()` allows the HTML that is permitted in post content; it refers to post content, not `$_POST` form data.

## Translations

Translated strings are output too. Use the combined helpers:

```php
esc_html_e( 'Your settings were saved.', 'my-plugin' );
echo '<input placeholder="' . esc_attr__( 'Search orders', 'my-plugin' ) . '">';
```

Other variants: `esc_html__()`, `esc_html_x()`, `esc_attr_e()`, `esc_attr_x()`.

## Passing data to JavaScript

Prefer handing data to an enqueued script instead of echoing it into `<script>`:

```php
wp_localize_script( 'my-plugin', 'myPlugin', array(
    'ajaxurl' => admin_url( 'admin-ajax.php' ),
    'nonce'   => wp_create_nonce( 'my-plugin' ),
) );
```

The handbook notes WordPress escapes these values for you. If you must print a value inside a script block, encode it as JSON:

```php
<script>
    const promo = <?php echo wp_json_encode( $promo_data ); ?>;
</script>
```

For a JSON `data-*` attribute, encode then escape for the attribute: `data-config="<?php echo esc_attr( wp_json_encode( $config ) ); ?>"`. `esc_js()` is meant for short strings in inline handlers such as `onclick`, and the reference says those strings have to be in single quotes.

## Sanitize input, escape output

`sanitize_text_field()` on save and `esc_html()` on output do different jobs. Data can reach the database from imports, REST calls, other plugins or old versions of your own code, so always escape on output even if you sanitized on input.

## Checklist

- [ ] Every `echo`/`print`/`printf` of dynamic data uses an escaping function
- [ ] Function matches the context: text, attribute, URL, textarea, HTML, JS
- [ ] URLs use `esc_url()`, never only `esc_attr()`
- [ ] Escaping happens in the output line, or the variable is named `*_escaped`
- [ ] Rich text goes through `wp_kses_post()` or `wp_kses()` with a tight allow-list
- [ ] Translated strings use `esc_html_e()` / `esc_attr__()` and friends
- [ ] JS data goes through `wp_localize_script()` or `wp_json_encode()`
- [ ] Form handlers still check nonces and capabilities ([nonces lesson](/lessons/2026-11-19-wordpress-nonces-current-user-can)) and queries use `prepare()` ([$wpdb lesson](/lessons/2026-11-29-wordpress-wpdb-prepare-sql-injection))

**How it's asked in interviews:** "What's the difference between sanitizing and escaping in WordPress?" Explain that sanitizing cleans input before saving, escaping makes output safe for one context, and that you escape late with `esc_html()`, `esc_attr()`, `esc_url()` or `wp_kses()`.

**Where it applies in real work:** shortcodes, widgets, theme templates, admin settings pages, WooCommerce template overrides and any plugin audit. Grepping for `echo $` without an `esc_` call is one of the quickest checks in a WordPress security review. The Laravel side of the same problem is covered in [XSS prevention in Laravel Blade](/lessons/2026-11-06-xss-prevention-laravel-blade-echo-js-from).

More WordPress lessons and briefs: [WordPress security guide](/wordpress-security).

## Sources

- WordPress Developer Handbook: [Escaping Data](https://developer.wordpress.org/apis/security/escaping/) (function list, escape late, `_escaped` naming, localization helpers, URL and attribute examples, wp_localize_script)
- WordPress Developer Reference: [esc_url()](https://developer.wordpress.org/reference/functions/esc_url/) (empty string for disallowed protocols)
- WordPress Developer Reference: [esc_js()](https://developer.wordpress.org/reference/functions/esc_js/) (inline JS, single-quoted strings)
- WordPress Developer Reference: [wp_kses_post()](https://developer.wordpress.org/reference/functions/wp_kses_post/)
