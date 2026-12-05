---
categories: [PHP, Laravel]
title: "Money in PHP: Integer Cents, BCMath and brick/money"
seoTitle: "How to Handle Money in PHP and Laravel Without Float Rounding Bugs (Cents, BCMath, brick/money)"
date: 2026-12-05
description: "0.1 + 0.2 is not 0.3 in PHP. Learn why floats break prices and totals, and how to store and calculate money safely with integer minor units, BCMath (including PHP 8.4's BcMath\\Number) and the brick/money library in plain PHP and Laravel."
summary: "Never keep money in a float. Store it as an integer in the smallest unit (paise, cents) or as a DECIMAL column, do arithmetic with integers, BCMath strings or brick/money, round once at a clear point with a named rounding mode, and split totals so the parts add back up exactly."
tags: ["php", "laravel", "money", "bcmath", "payments", "best-practices"]
hero: "posts/money-in-php-hero.webp"
heroAlt: "Small brass balance scale on a dark slate desk with two equal stacks of plain copper coins, perfectly level, and a thin glowing teal line along the desk edge"
---

*This lesson was drafted with AI assistance and reviewed for accuracy against the PHP manual, the brick/money README, the MySQL manual and Stripe's docs. Every output below was run on PHP 8.4.23 with brick/money 0.15.2.*

Quick answer: don't keep prices in a `float`. Store money as an **integer in the smallest unit** (1999 paise, not 19.99 rupees) or as a `DECIMAL` column, and do the maths with integers, [BCMath](https://www.php.net/manual/en/book.bc.php) or [brick/money](https://github.com/brick/money). Round once, on purpose, with a named rounding mode.

## Why floats break money

PHP floats are binary IEEE 754 numbers, so most decimal fractions can't be stored exactly. The PHP manual says plainly: never trust float results to the last digit, and never compare floats for equality ([PHP manual: Floating point numbers](https://www.php.net/manual/en/language.types.float.php)).

```php
var_dump(0.1 + 0.2 == 0.3);   // bool(false)
printf("%.17f\n", 0.1 + 0.2); // 0.30000000000000004

var_dump((int) (19.99 * 100));        // int(1998)  <- one paisa lost
var_dump((int) round(19.99 * 100));   // int(1999)
```

That `(int) (19.99 * 100)` line is the classic bug: `19.99 * 100` is stored as something like 1998.9999…, and the cast cuts it down to 1998. It shows up when you send an amount to a payment gateway, compare an order total with what was charged, or add up thousands of line items in a report.

## Option 1: integers in the smallest unit

The simplest safe approach: keep amounts as whole numbers of the smallest unit (paise, cents) everywhere in your code and database, and only format them as "₹19.99" for display.

Payment APIs already work this way. Stripe, for example, takes amounts as integers in the [smallest currency unit](https://docs.stripe.com/currencies), and some currencies (zero-decimal ones such as JPY) have no minor unit at all, so don't hard-code "× 100" for every currency.

Converting user input once, safely:

```php
// "19.99" from a form -> 1999. Validate the format first, then avoid float maths.
function toMinor(string $amount): int
{
    if (!preg_match('/^\d+(\.\d{1,2})?$/', $amount)) {
        throw new InvalidArgumentException('Invalid amount');
    }
    [$whole, $frac] = array_pad(explode('.', $amount), 2, '0');
    return (int) $whole * 100 + (int) str_pad($frac, 2, '0');
}
```

Splitting a total so it still adds up (for example ₹10.00 across 3 people):

```php
$total = 1000;                 // paise
$parts = 3;
$base = intdiv($total, $parts); // 333
$rest = $total % $parts;        // 1

$shares = array_fill(0, $parts, $base);
for ($i = 0; $i < $rest; $i++) {
    $shares[$i]++;              // 334, 333, 333 -> sums to 1000
}
```

[`intdiv()`](https://www.php.net/manual/en/function.intdiv.php) and `%` keep everything exact; you just decide who gets the leftover paisa.

In **Laravel**, this means an integer column and an integer cast:

```php
// migration
$table->unsignedBigInteger('price_minor'); // 1999 = ₹19.99

// model
protected function casts(): array
{
    return ['price_minor' => 'integer'];
}
```

If you'd rather work with a value object, wrap it in a [custom cast](https://laravel.com/docs/12.x/eloquent-mutators#custom-casts) that turns the column into a `Money` object (see brick/money below).

If you prefer storing decimals, use `DECIMAL(…, 2)`, not `FLOAT` or `DOUBLE`. MySQL's `DECIMAL` stores exact values and its manual names monetary data as the use case ([MySQL 8.4: fixed-point types](https://dev.mysql.com/doc/refman/8.4/en/fixed-point-types.html)). Just remember that PDO usually hands `DECIMAL` back as a string, so keep it a string and use BCMath rather than casting to float.

## Option 2: BCMath for decimal strings

The [BCMath extension](https://www.php.net/manual/en/book.bc.php) does arbitrary-precision maths on numeric strings. You pass a `scale` (digits after the point):

```php
bcadd('0.1', '0.2', 2);    // "0.30"
bcmul('19.99', '3', 2);    // "59.97"
bcdiv('10', '3', 2);       // "3.33" (truncated, not rounded)
```

Note that `bcdiv()` and friends **truncate** to the scale. Before PHP 8.4 you had to write your own rounding. PHP 8.4 added [`bcround()`](https://www.php.net/manual/en/function.bcround.php) (plus `bcfloor()` and `bcceil()`), which takes the `RoundingMode` enum:

```php
bcround('2.675', 2, RoundingMode::HalfAwayFromZero); // "2.68"
```

PHP 8.4 also added the [`BcMath\Number`](https://www.php.net/manual/en/class.bcmath-number.php) class, an immutable object that supports normal operators:

```php
$price = new BcMath\Number('19.99');
echo $price * 3; // 59.97
```

BCMath must be enabled (check with `php -m | grep bcmath`). It's an optional extension, so check before you depend on it.

## Option 3: brick/money for real money objects

[brick/money](https://github.com/brick/money) (built on brick/math) gives you a `Money` object that knows its currency, refuses to mix currencies, and forces you to choose a rounding mode when a result can't be exact.

```bash
composer require brick/money
```

```php
use Brick\Money\Money;
use Brick\Math\RoundingMode;

$price = Money::of('19.99', 'INR');
echo $price->multipliedBy(3);               // INR 59.97
echo $price->getMinorAmount()->toInt();     // 1999
echo Money::ofMinor(1999, 'INR');           // INR 19.99

echo Money::of('10.00', 'USD')->dividedBy(3, RoundingMode::HalfUp); // USD 3.33
Money::of('10.00', 'USD')->dividedBy(3);
// throws Brick\Math\Exception\RoundingNecessaryException

Money::of('5', 'USD')->plus(Money::of('1', 'INR'));
// throws Brick\Money\Exception\CurrencyMismatchException
```

That exception on `dividedBy(3)` is the point: the library won't silently lose a cent. It also has `split()` and `allocate()` for sharing a total so the parts add up exactly (on 0.15.2, `split(3, …)` of USD 100.00 gave 33.34, 33.33, 33.33). brick/money is still 0.x and these method signatures and the `RoundingMode` case names have changed between releases, so check the README for the version you install.

## Which one should you pick?

- **Small app, one currency:** integer minor units + `intdiv()`/`%`. No extra dependency.
- **Amounts already stored as `DECIMAL` strings, reports, tax maths:** BCMath, with `bcround()` on PHP 8.4+.
- **Multiple currencies, invoices, splitting and allocation, or a team that keeps making rounding mistakes:** brick/money.

Whichever you choose, the rules are the same: no floats, one representation in the database, round once with a named mode, and test the totals.

## Checklist

- [ ] No money values in `float` columns, properties or `(float)` casts
- [ ] Database stores integer minor units or `DECIMAL`, not `FLOAT`/`DOUBLE`
- [ ] Gateway amounts sent as integers in the currency's smallest unit (and zero-decimal currencies handled)
- [ ] Rounding happens in one place with an explicit mode
- [ ] Splits and refunds add back up to the original total (write a test for it)

**How it's asked in interviews:** "Why shouldn't you store prices as floats, and what do you use instead?" Floats can't represent most decimal fractions exactly, so sums and casts drift (`(int)(19.99*100)` is 1998). Use integer minor units, `DECIMAL` with BCMath, or a money library, and make rounding explicit.

**Where it applies in real work:** checkout totals, GST and discounts, Stripe and Razorpay amounts, subscription proration, wallet balances and finance reports. If you'd like a second pair of eyes on a payments codebase, see [PHP Hub services](/services).

## Sources

- PHP manual: [Floating point numbers](https://www.php.net/manual/en/language.types.float.php), [BCMath](https://www.php.net/manual/en/book.bc.php), [bcadd()](https://www.php.net/manual/en/function.bcadd.php), [bcround()](https://www.php.net/manual/en/function.bcround.php) (PHP 8.4+), [BcMath\Number](https://www.php.net/manual/en/class.bcmath-number.php) (PHP 8.4+), [intdiv()](https://www.php.net/manual/en/function.intdiv.php)
- [brick/money on GitHub](https://github.com/brick/money) (outputs above from version 0.15.2)
- MySQL 8.4: [Fixed-point types (DECIMAL, NUMERIC)](https://dev.mysql.com/doc/refman/8.4/en/fixed-point-types.html)
- Stripe: [Supported currencies and the smallest currency unit](https://docs.stripe.com/currencies)
- Laravel 12: [Eloquent custom casts](https://laravel.com/docs/12.x/eloquent-mutators#custom-casts)
