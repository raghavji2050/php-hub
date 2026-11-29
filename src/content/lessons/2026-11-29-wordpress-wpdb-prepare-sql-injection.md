---
categories: [PHP, WordPress, Security]
title: "SQL Injection in WordPress: Use $wpdb->prepare() the Right Way"
seoTitle: "WordPress $wpdb->prepare(): Stop SQL Injection in Plugins"
date: 2026-11-29
description: "Custom $wpdb queries in themes and plugins are a common SQL injection spot. Learn the %d, %f, %s and %i placeholders, why they stay unquoted, how to do LIKE with esc_like(), IN lists, safe ORDER BY, and when $wpdb->insert() and update() are simpler."
summary: "Never put request values straight into a $wpdb query string. Use $wpdb->prepare() with unquoted placeholders: %d (integer), %f (float), %s (string) and, since WordPress 6.2, %i for table or column names. For LIKE, wrap the value with $wpdb->esc_like() and pass the whole pattern as an argument. Build IN lists from one placeholder per value, allow-list sort direction, and use $wpdb->insert()/update() with a format array for simple writes."
tags: ["php", "wordpress", "security", "sql-injection", "wpdb"]
hero: "posts/wordpress-wpdb-prepare-hero.webp"
heroAlt: "Old brass padlock resting on a stack of punched paper cards on a dark slate desk with a thin glowing teal circuit line"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the WordPress Developer Reference for wpdb::prepare(), wpdb::esc_like(), wpdb::insert() and esc_sql().*

Quick answer: any `$wpdb->get_results()`, `get_var()`, `get_row()` or `query()` that contains a value from `$_GET`, `$_POST`, a REST request or a shortcode attribute must go through `$wpdb->prepare()`. Placeholders go in **unquoted**, values go in as arguments.

## The risky line

```php
// Plugin search endpoint
$status = $_GET['status'];
$rows = $wpdb->get_results(
    "SELECT * FROM {$wpdb->prefix}orders WHERE status = '$status'"
);
```

A value like `x' OR '1'='1` changes the meaning of the query. Escaping by hand or "sanitizing" with `sanitize_text_field()` is not the fix: that function is for text cleanup, not SQL.

## Fix 1: prepare() with the right placeholder

```php
$rows = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->prefix}orders WHERE status = %s AND user_id = %d",
        $status,
        get_current_user_id()
    )
);
```

The placeholders are `%d` (integer), `%f` (float), `%s` (string) and `%i` (identifier). The reference says they "MUST be left unquoted" and that an argument must be passed for each one. You can pass arguments one by one or as a single array, but not a mix of both. A literal `%` in the SQL must be written as `%%`.

## Fix 2: table and column names with %i (WordPress 6.2+)

`%i` was added in WordPress 6.2.0 for identifiers such as table or field names:

```php
$wpdb->prepare( "SELECT * FROM %i WHERE %i = %s", $table, $field, $value );
```

`%i` quotes the name, it doesn't decide whether the user may touch that table. If the column comes from the request, check it against an allow-list first. On older WordPress, use `$wpdb->posts` / `$wpdb->prefix` names you control, never request input.

## Fix 3: LIKE searches with esc_like()

`%` and `_` are wildcards in LIKE. Escape the user's text with `esc_like()` first, then add your own wildcards and pass the **whole pattern** as the argument:

```php
$like = '%' . $wpdb->esc_like( $search ) . '%';
$sql  = $wpdb->prepare(
    "SELECT ID, post_title FROM {$wpdb->posts} WHERE post_title LIKE %s",
    $like
);
```

The reference calls `esc_like()` the "first half" of escaping: its output "is not SQL safe", so call `prepare()` next. Doing it in the reverse order is, in its words, "very bad for security".

## Fix 4: IN lists and ORDER BY

`prepare()` has no array placeholder, so build one placeholder per value:

```php
$ids = array_map( 'intval', (array) $_POST['ids'] );
if ( $ids ) {
    $placeholders = implode( ', ', array_fill( 0, count( $ids ), '%d' ) );
    $rows = $wpdb->get_results(
        $wpdb->prepare( "SELECT * FROM {$wpdb->posts} WHERE ID IN ($placeholders)", $ids )
    );
}
```

Sort direction can't be a placeholder. Allow-list it:

```php
$dir = ( 'asc' === strtolower( $_GET['dir'] ?? '' ) ) ? 'ASC' : 'DESC';
```

## Fix 5: let insert() and update() do it

For simple writes, `$wpdb->insert()` and `$wpdb->update()` take raw values plus a format array (`%d`, `%f`, `%s`). The reference says the data "should be raw (neither should be SQL escaped)":

```php
$wpdb->insert(
    "{$wpdb->prefix}orders",
    array( 'user_id' => get_current_user_id(), 'status' => $status ),
    array( '%d', '%s' )
);
```

`esc_sql()` still exists for spot-escaping, but the reference says you should usually prepare queries with `prepare()` instead.

## Checklist

- [ ] No request values inside `$wpdb` query strings without `prepare()`
- [ ] Placeholders unquoted: `%s`, not `'%s'`
- [ ] Table/column names from your own code, or `%i` plus an allow-list (WP 6.2+)
- [ ] LIKE patterns built with `esc_like()` and passed as one argument
- [ ] IN lists use one placeholder per value; empty arrays handled
- [ ] ORDER BY column and direction allow-listed
- [ ] Simple writes use `insert()` / `update()` with a format array
- [ ] Capability and nonce checks are still done separately ([see the nonces lesson](/lessons/2026-11-19-wordpress-nonces-current-user-can))

**How it's asked in interviews:** "How do you prevent SQL injection in a WordPress plugin?" Explain `$wpdb->prepare()` and its placeholders, why they stay unquoted, `esc_like()` for LIKE, and that `%i` covers identifiers from WordPress 6.2.

**Where it applies in real work:** custom report pages, WooCommerce order filters, AJAX search handlers, REST endpoints on custom tables and any plugin audit. Unprepared `$wpdb` calls are one of the first things to grep for in a WordPress security review.

More WordPress lessons and briefs: [WordPress security guide](/wordpress-security).

## Sources

- WordPress Developer Reference: [wpdb::prepare()](https://developer.wordpress.org/reference/classes/wpdb/prepare/) (placeholders, unquoted rule, `%i` added in 6.2.0)
- WordPress Developer Reference: [wpdb::esc_like()](https://developer.wordpress.org/reference/classes/wpdb/esc_like/)
- WordPress Developer Reference: [wpdb::insert()](https://developer.wordpress.org/reference/classes/wpdb/insert/)
- WordPress Developer Reference: [esc_sql()](https://developer.wordpress.org/reference/functions/esc_sql/)
