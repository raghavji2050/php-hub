---
categories: [PHP, Laravel]
title: "Laravel Unique Validation on Update: ignore(), Soft Deletes and Two Columns"
seoTitle: "Laravel Validation Unique Ignore ID: Update Says Email Taken, Soft Deletes, Two Columns"
date: 2026-12-11
description: "An update form says \"The email has already been taken\" although the email did not change: unique:users,email counts the row you are editing. How ignore() fixes it, why soft-deleted rows still count, and how to make unique work on two columns. Real Laravel 13.45 runs with the SQL each rule produced."
summary: "On an update, tell the unique rule which row to skip: Rule::unique('users')->ignore($user). Soft-deleted rows still count unless you add withoutTrashed(), and the database's unique index must match that choice. For uniqueness inside a group, scope the rule with where() and add ignore() for edits."
tags: ["php", "laravel", "validation", "forms", "database", "best-practices"]
hero: "posts/laravel-unique-ignore-hero.webp"
heroAlt: "A dark wooden desk at night with a row of four identical upright brass tiles in front and one more upright brass tile standing behind the row, set back into the gap between two of the front tiles, with a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the Laravel 13.x validation docs and the laravel/framework 13.45.0 source. Every PASS/FAIL result, HTTP status, SQL line and error below comes from a Laravel 13.45.0 demo (PHP 8.4.23, SQLite 3.45.2) re-run on 11 Dec 2026 at about 5:57 PM IST. It is the PHP Hub companion to the Medium article [Laravel Validation Unique Ignore ID: Update Says Email Taken](https://medium.com/@raghavji2050/laravel-validation-unique-ignore-id-update-says-email-taken-7cd0414830fe).*

Quick answer: `unique:users,email` runs a `SELECT COUNT(*)` over the whole table. On an **update**, that count includes the row you are editing, so if the email did not change, the form fails with "The email has already been taken." Tell the rule to skip that one row: `Rule::unique('users')->ignore($user)` (or `->ignore($user->id)`), or the string form `'unique:users,email,'.$user->id`. Two follow-up traps: **soft-deleted rows still count** by default, and a **plain unique rule checks the whole table**, not "unique within this project".

## The update that fails on its own row

```php
// Profile update: Alice (id 1) changes her name, email stays alice@example.com
$request->validate([
    'name' => ['required', 'string'],
    'email' => ['required', 'email', 'unique:users,email'],
]);
```

Setup: the default Laravel `users` table (`email` has a UNIQUE index) with two users, `id 1 Alice alice@example.com` and `id 2 Bob bob@example.com`.

```text
Profile update for Alice (id 1): she changes only her name, the email stays alice@example.com.

A. 'email' => ['required', 'email', 'unique:users,email']
 FAIL: The email has already been taken.
 sql: select count(*) as "aggregate" from "users" where "email" = ? ['alice@example.com']

B. 'email' => ['required', 'email', Rule::unique('users')->ignore($alice->id)]
 PASS
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['alice@example.com', '1']

C. Rule::unique('users')->ignore($alice) // model instance
 PASS
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['alice@example.com', '1']

D. 'unique:users,email,'.$alice->id // string form
 PASS
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['alice@example.com', '1']

Alice tries to change her email to Bob's email (bob@example.com, id 2):

E. Rule::unique('users')->ignore($alice->id)
 FAIL: The email has already been taken.
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['bob@example.com', '1']
```

In A the rule finds Alice's own row, the count is 1, and validation fails. `ignore()` adds `and "id" <> ?` with Alice's id, so her own row is skipped. E is the check that matters: `ignore()` skips **one** row only. When Alice tries to take Bob's email, Bob's row is still counted and the update is rejected.

B, C and D are the same rule. Printing the rule objects as strings shows it:

```text
 (string) Rule::unique('users')->ignore($alice->id) => unique:users,NULL,"1",id
 (string) Rule::unique('users')->ignore($alice)     => unique:users,NULL,"1",id
 (string) Rule::unique('users')                     => unique:users,NULL,NULL,id
```

`NULL` in the column position means "use the name of the field being validated" (`email` here). In `Illuminate/Validation/Rules/Unique.php`, `ignore($id, $idColumn = null)` checks whether `$id` is a model; if it is, `ignoreModel()` reads the model's key name and key value. That is why passing the model and passing its id compile to the same rule.

## In a Form Request: take the id from the route

```php
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateUserDemoRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => ['required', 'string'],
            'email' => ['required', 'email', Rule::unique('users')->ignore($this->route('user'))],
        ];
    }
}
```

`$this->route('user')` is the `User` model that route-model binding loaded for `{user}` on `PUT /api/users-demo/{user}`:

```text
PUT /api/users-demo/1 body: name=Alice Smith, email=alice@example.com (unchanged)
 HTTP 200 {"ok":true,"user_id":1,"rules":["required","email","unique:users,NULL,\"1\",id"]}
 unique-rule sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['alice@example.com', '1']

PUT /api/users-demo/1 body: name=Alice Smith, email=bob@example.com (Bob's)
 HTTP 422 {"message":"The email has already been taken.","errors":{"email":["The email has already been taken."]}}
 unique-rule sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['bob@example.com', '1']
```

**Security note.** The Laravel docs say: "You should never pass any user controlled request input into the `ignore` method. Instead, you should only pass a system generated unique ID such as an auto-incrementing ID or UUID from an Eloquent model instance. Otherwise, your application will be vulnerable to an SQL injection attack." A hidden form field holding the id is user-controlled. The route-bound model is not.

Authorization is a separate question: the demo request class returns `true` from `authorize()`. In a real app, make sure the signed-in user is allowed to edit that `{user}` before validation matters at all. Related: [Stop IDOR in Laravel](/lessons/2026-11-25-laravel-idor-policies-authorization).

## Two silent mistakes in the string form

The string form is positional: `unique:table,column,ignoreId,idColumn`. The source confirms the order: `validateUnique()` takes the table from parameter 0, the column from parameter 1, and the id to ignore from parameter 2 (`getUniqueIds()`).

```text
Updating Alice (id 1), email unchanged: alice@example.com

'unique:users,email,NULL,id'   // ignore position = NULL
 FAIL: The email has already been taken.
 sql: select count(*) as "aggregate" from "users" where "email" = ? ['alice@example.com']

'unique:users,id,'.$alice->id   // column position = id (checks the id column, not email)
 PASS
 sql: select count(*) as "aggregate" from "users" where "id" = ? and "id" <> ? ['alice@example.com', '1']

'unique:users,email,'.$alice->id
 PASS
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['alice@example.com', '1']

Alice tries to take Bob's email (bob@example.com):

'unique:users,id,'.$alice->id
 PASS
 sql: select count(*) as "aggregate" from "users" where "id" = ? and "id" <> ? ['bob@example.com', '1']

'unique:users,email,'.$alice->id
 FAIL: The email has already been taken.
 sql: select count(*) as "aggregate" from "users" where "email" = ? and "id" <> ? ['bob@example.com', '1']
```

1. **`NULL` in the ignore position.** The SQL has no `id <> ?`, so the original error is back. `prepareUniqueId()` turns the literal `null` into "no id to ignore".
2. **The id in the column position.** `unique:users,id,1` checks whether the **`id` column** equals the email string. That never matches, so the rule passes, even when Alice submits Bob's email. The form looks fixed, but validation no longer protects the email. If `email` has a unique index in the database, that index is the only thing left, and it fails with an exception instead of a validation message.

The fluent form avoids both, because `ignore()` is a named method.

## Soft deletes: deleted rows still count

The docs say it directly: "By default, the unique rule includes soft deleted records when determining uniqueness." The reason: the unique rule queries the table through the query builder, not through the Eloquent model, so the `SoftDeletes` global scope does not apply.

Setup: a `members` table with a UNIQUE index on `email`, model uses `SoftDeletes`. `id 1 Carol carol@example.com` is live; `id 2 Dan dan@example.com` is soft-deleted. `Member::count() = 1`, `Member::withTrashed()->count() = 2`.

```text
A new sign-up uses dan@example.com (Dan was soft-deleted):

A. 'email' => ['required', 'email', 'unique:members,email']
 FAIL: The email has already been taken.
 sql: select count(*) as "aggregate" from "members" where "email" = ? ['dan@example.com']

B. Rule::unique('members')->withoutTrashed()
 PASS
 sql: select count(*) as "aggregate" from "members" where "email" = ? and "deleted_at" is null ['dan@example.com']

C. Rule::unique('members')->whereNull('deleted_at')
 PASS
 sql: select count(*) as "aggregate" from "members" where "email" = ? and "deleted_at" is null ['dan@example.com']

D. 'unique:members,email,NULL,id,deleted_at,NULL' // string form
 PASS
 sql: select count(*) as "aggregate" from "members" where "email" = ? and "deleted_at" is null ['dan@example.com']

Now insert the new member after validation B passed:
 Illuminate\Database\UniqueConstraintViolationException: SQLSTATE[23000]: Integrity constraint violation: 19 UNIQUE constraint failed: members.email
```

Validation B passed, then the **insert** failed. The database's UNIQUE index on `email` still includes Dan's soft-deleted row. Changing the validation rule is only half the fix; the index has to agree with it.

On SQLite the fix is a partial unique index that covers live rows only:

```text
SQLite fix: replace the plain UNIQUE index on email with a PARTIAL unique index (live rows only):
 drop index members_email_unique
 create unique index members_email_live_unique on members (email) where deleted_at is null
 Member::create(dan@example.com) -> inserted id 3
 Member::create(carol@example.com) -> Illuminate\Database\UniqueConstraintViolationException: SQLSTATE[23000]: Integrity constraint violation: 19 UNIQUE constraint failed: members.email
```

Dan's deleted email could be reused, and a second live Carol was still rejected. PostgreSQL also supports partial indexes. **MySQL does not have partial indexes** (not run here). The usual MySQL workaround is a generated column that holds the email only for live rows and is `NULL` for deleted rows, with a unique index on it, because a MySQL UNIQUE index allows any number of `NULL` values:

```sql
-- MySQL workaround (not run in this test)
ALTER TABLE members
  ADD COLUMN email_live VARCHAR(255)
    GENERATED ALWAYS AS (IF(deleted_at IS NULL, email, NULL)) VIRTUAL,
  ADD UNIQUE KEY members_email_live_unique (email_live);
```

`ignore()` and `withoutTrashed()` combine for an update on a soft-delete table:

```text
Update Carol (id 1) and keep her own email, plus ignore soft-deleted rows:

F. Rule::unique('members')->ignore($carol)->withoutTrashed()
 PASS
 sql: select count(*) as "aggregate" from "members" where "email" = ? and "id" <> ? and "deleted_at" is null ['carol@example.com', '1']
 (string) rule => unique:members,NULL,"1",id,deleted_at,"NULL"
```

Restoring a soft-deleted row is the catch: if someone else has since taken that email, setting `deleted_at` back to `NULL` hits the partial unique index. Decide what restore means in that case (merge, new email, or refuse) and test it.

## Two columns: unique within a group

Sometimes uniqueness is per group: one email per project, one SKU per store. The `project_users` table has a composite UNIQUE index on `project_id` + `email`:

```text
 id 1 project_id 1 sam@example.com owner
 id 2 project_id 1 lee@example.com member
 id 3 project_id 2 sam@example.com member
```

```text
Add sam@example.com to project 2 again (already in project 2):

A. 'unique:project_users,email'                          FAIL
   sql: select count(*) as "aggregate" from "project_users" where "email" = ? ['sam@example.com']
B. Rule::unique('project_users')->where('project_id', 2)   FAIL
   sql: select count(*) as "aggregate" from "project_users" where "email" = ? and "project_id" = ? ['sam@example.com', '2']

Add sam@example.com to project 3 (Sam is in projects 1 and 2, not 3):

C. 'unique:project_users,email'                          FAIL
   sql: select count(*) as "aggregate" from "project_users" where "email" = ? ['sam@example.com']
D. Rule::unique('project_users')->where('project_id', 3)   PASS
   sql: select count(*) as "aggregate" from "project_users" where "email" = ? and "project_id" = ? ['sam@example.com', '3']

Edit Lee in project 1 (id 2): change role only, email stays lee@example.com:

E. Rule::unique('project_users')->where('project_id', 1)                  FAIL
   sql: ... where "email" = ? and "project_id" = ? ['lee@example.com', '1']
F. Rule::unique('project_users')->where('project_id', 1)->ignore($lee)     PASS
   sql: ... where "email" = ? and "id" <> ? and "project_id" = ? ['lee@example.com', '2', '1']

Edit Lee in project 1: change email to sam@example.com (Sam is already in project 1):

G. Rule::unique('project_users')->where('project_id', 1)->ignore($lee)     FAIL
   sql: ... where "email" = ? and "id" <> ? and "project_id" = ? ['sam@example.com', '2', '1']
```

The plain rule (C) rejects adding Sam to project 3 because it searches the whole table, even though Sam is not in project 3. `where('project_id', 3)` (D) scopes the check to project 3. Editing brings back the first problem: Lee's unchanged email fails inside project 1 (E) until `ignore($lee)` is chained (F). When Lee tries to take Sam's email in the same project (G), it still fails.

```php
// Edit inside a group: unique per project, skipping the row being edited
Rule::unique('project_users', 'email')
    ->where('project_id', $projectUser->project_id)
    ->ignore($projectUser);
```

Take the group id from the loaded row or route, not from user input, for the same reason as `ignore()`. Also see the November lesson on [the exists/unique advisories](/lessons/2026-11-23-laravel-exists-unique-validation-advisories): if a scope value can come from the request, validate it first.

## Which unique rule should you use?

| Situation | Rule |
| --- | --- |
| Create form | `unique:users,email` |
| Update form, skip the current row | `Rule::unique('users')->ignore($user)` |
| Update form, string syntax | `'unique:users,email,'.$user->id` |
| Update in a Form Request | `Rule::unique('users')->ignore($this->route('user'))` |
| Allow reuse of soft-deleted values | `Rule::unique('members')->withoutTrashed()` + matching database index |
| Unique within a group (two columns) | `Rule::unique('t', 'email')->where('group_id', $id)` |
| Update within a group | `Rule::unique('t', 'email')->where('group_id', $id)->ignore($row)` |

## Checklist

- [ ] Every update form's `unique` rule calls `ignore()` with the row being edited
- [ ] The id for `ignore()` comes from the route-bound model or another system-generated value, never a hidden field
- [ ] String-form rules have the table, the column, then the id, in that order
- [ ] Soft-delete tables: validation (`withoutTrashed()`) and the database index (partial unique index, or a generated column on MySQL) agree
- [ ] "Unique per group" tables: the rule is scoped with `where()`, and the database has a matching composite unique index
- [ ] The update endpoint checks that the user may edit that record

**How it's asked in interviews:** "A user edits their profile, changes only their name, and gets 'The email has already been taken.' Why?" The `unique` rule counts every row with that email, including the user's own row. Add `ignore()` with the user's id so the SQL gains `id <> ?`. Follow-up: "What if the user was soft-deleted?" The unique rule includes soft-deleted rows by default, and so does a plain UNIQUE index.

**Where it applies in real work:** profile and settings pages, admin "edit user" screens, team/project member lists, multi-tenant apps where emails are unique per tenant, and any table with soft deletes. If you'd like a second pair of eyes on your validation rules or update forms, see [PHP Hub services](/services). Related: [Laravel upsert() vs updateOrCreate()](/lessons/2026-12-10-laravel-upsert-vs-updateorcreate-duplicate-rows-unique-index) and [Laravel chunk() vs chunkById() vs lazyById()](/lessons/2026-12-09-laravel-chunk-vs-chunkbyid-lazybyid).

## Sources

- Laravel 13.x docs: [Validation: unique](https://laravel.com/docs/13.x/validation#rule-unique) (Forcing a Unique Rule to Ignore a Given ID; Adding Additional Where Clauses; Ignoring Soft Deleted Records in Unique Checks)
- laravel/framework 13.45.0 source: `Illuminate/Validation/Rules/Unique.php` (`ignore`, `ignoreModel`), `Illuminate/Validation/Rules/DatabaseRule.php` (`where`, `withoutTrashed`), `Illuminate/Validation/Concerns/ValidatesAttributes.php` (`validateUnique`, `getUniqueIds`, `prepareUniqueId`)
- SQLite: [Partial Indexes](https://www.sqlite.org/partialindex.html) (Unique Partial Indexes)
- PostgreSQL: [Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- MySQL 8.4 manual: [CREATE INDEX](https://dev.mysql.com/doc/refman/8.4/en/create-index.html), [Generated Columns](https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html)
- Medium: [Laravel Validation Unique Ignore ID: Update Says Email Taken](https://medium.com/@raghavji2050/laravel-validation-unique-ignore-id-update-says-email-taken-7cd0414830fe)
