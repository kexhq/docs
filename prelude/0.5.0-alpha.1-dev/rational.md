---
package: prelude
version: "0.5.0-alpha.1-dev"
source: rational.kex
title: Rational
entities:
  - { kind: module, name: "Rational" }
---

# Rational

## module `Rational`



## record `Rational`

Rational numbers: exact fractions of two integers.

A `Rational` is held in lowest terms with a positive denominator, so every value has one representation and `==` compares values: `Rational.of(2, 4)` equals `Rational.of(1, 2)`. Both parts are arbitrary-precision integers, so arithmetic never rounds. Convert to a `Float` with `to(Float)` when an approximation will do.

```kex
let third = Rational.of(1, 3)
(third + third + third) == Rational.ONE   # => true
(third * 2).showValue                     # => "2/3"
Rational.of(7, 2).floor                 # => 3
```

A fraction `numerator/denominator`, in lowest terms with a positive denominator.

Build one with `Rational.of` (from a numerator and a denominator), `Rational.from` (from an Integer or a pair) or `Rational.parse`, which put it in lowest terms. A literal `Rational { numerator: 2, denominator: 4 }` skips that, and then `==` and `showValue` see the fraction as written.

**Fields**

  - `numerator` : [Integer](integer.md#make-integer)
  - `denominator` : [Integer](integer.md#make-integer)

Implements [`Showable`](showable.md#trait-showable), [`Numeric`](numeric.md#trait-numeric), [`Comparable`](comparable.md#trait-comparable), [`Group`](algebra.md#trait-group).

### Functions

Makes `Rational` a `Monoid` and a `Group` under addition, as `Integer` is.

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the fraction as `n/d`, or as `n` alone when it is an integer.

**Returns**: the fraction's text

**Examples**

```kex
Rational.of(-3, 4).showValue   # => "-3/4"
Rational.of(4, 2).showValue    # => "2"
```

#### `inspectValue`

```kex
inspectValue(_: Bool) -> String
```

Renders the fraction in parentheses as `(n/d)`, as Ruby inspects a Rational, so it never reads as an integer division inside another value. The denominator is kept even when it is 1, so a whole Rational never inspects like an Integer.

**Returns**: the fraction's text

**Examples**

```kex
Rational.of(1, 2).inspected   # => "(1/2)"
Rational.of(4, 2).inspected   # => "(2/1)"
```

#### `fromNumber` (from Numeric)

```kex
fromNumber(n: Number) -> Rational
```

Returns `n` as a fraction, exactly: a `Float` is a fraction of two integers already, whose denominator is a power of two. A plain number is lifted with it where it is compared with a fraction, so nothing is rounded there.

**Parameters**

  - `n` — the number to lift

**Returns**: the same number, in lowest terms

**Examples**

```kex
Rational.of(1, 2) < 1             # => true
Rational.of(1, 2) == 0.5          # => true
[1, Rational.of(1, 2), 0.25].sort   # => [0.25, (1/2), 1]
```

#### `compare` (from Comparable)

```kex
compare(other: Rational) -> Ordering
```

Compares two fractions by value.

**Parameters**

  - `other` — the fraction to compare against

**Returns**: how this fraction orders against `other`

**Examples**

```kex
Rational.of(1, 3).compare(Rational.of(1, 2))   # => Less
Rational.of(1, 3) < Rational.of(1, 2)          # => true
```

#### `identity`

Returns zero, the neutral element for addition.

**Returns**: `Rational` — `0/1`

#### `combine`

```kex
combine(other: This) -> This
```

Returns the sum of this fraction and `other`.

**Parameters**

  - `other` — the fraction to add

**Returns**: the sum

#### `inverse` (from Group)

```kex
inverse -> This
```

Returns this fraction negated, its additive inverse.

**Returns**: the negation

#### `parts`

```kex
parts -> (Integer, Integer)
```

Returns the numerator and the denominator as a pair.

**Returns**: `(numerator, denominator)`

**Examples**

```kex
Rational.of(6, 4).parts   # => (3, 2)
```

#### `to`

```kex
to(String, format: NumberFormat) -> Float?
```

Converts to the nearest `Float`.

**Returns**: the approximation, always `Just`

**Examples**

```kex
Rational.of(1, 4).to(Float)   # => Just(0.25)
```

#### `whole?`

```kex
whole? -> Bool
```

Returns `true` when the fraction is a whole number.

**Returns**: whether the denominator is one

**Examples**

```kex
Rational.of(4, 2).whole?   # => true
```

#### `zero?`

```kex
zero? -> Bool
```

Returns `true` for zero.

**Returns**: whether the fraction is zero

#### `positive?`

```kex
positive? -> Bool
```

Returns `true` when the fraction is greater than zero.

**Returns**: whether the fraction is positive

#### `negative?`

```kex
negative? -> Bool
```

Returns `true` when the fraction is less than zero.

**Returns**: whether the fraction is negative

#### `abs`

```kex
abs -> Rational
```

Returns the magnitude, discarding the sign.

**Returns**: the absolute value

**Examples**

```kex
Rational.of(-3, 4).abs.showValue   # => "3/4"
```

#### `reciprocal`

```kex
reciprocal -> Rational
```

Returns one divided by this fraction. Zero raises a division-by-zero error.

**Returns**: the reciprocal

**Examples**

```kex
Rational.of(-3, 4).reciprocal.showValue   # => "-4/3"
```

#### `floor`

```kex
floor -> Integer
```

Returns the largest integer not greater than the fraction.

**Returns**: the fraction rounded toward negative infinity

**Examples**

```kex
Rational.of(7, 2).floor    # => 3
Rational.of(-7, 2).floor   # => -4
```

```kex
floor(digits: Integer) -> Rational
```

Rounds down to `digits` decimal places: the largest multiple of `10 ^ -digits` not greater than the fraction. A negative `digits` rounds to tens, hundreds and so on.

**Parameters**

  - `digits` — the decimal places to keep

**Returns**: the rounded fraction, exact

**Examples**

```kex
Rational.of(7, 3).floor(2).showValue     # => "233/100"
Rational.of(-7, 3).floor(1).showValue    # => "-12/5"
Rational.from(1234).floor(-2).showValue    # => "1200"
```

#### `ceil`

```kex
ceil -> Integer
```

Returns the smallest integer not less than the fraction.

**Returns**: the fraction rounded toward positive infinity

**Examples**

```kex
Rational.of(7, 2).ceil    # => 4
Rational.of(-7, 2).ceil   # => -3
```

```kex
ceil(digits: Integer) -> Rational
```

Rounds up to `digits` decimal places: the smallest multiple of `10 ^ -digits` not less than the fraction.

**Parameters**

  - `digits` — the decimal places to keep

**Returns**: the rounded fraction, exact

**Examples**

```kex
Rational.of(7, 3).ceil(2).showValue   # => "117/50"
```

#### `truncate`

```kex
truncate -> Integer
```

Returns the integer part, dropping the fraction.

**Returns**: the fraction rounded toward zero

**Examples**

```kex
Rational.of(-7, 2).truncate   # => -3
```

```kex
truncate(digits: Integer) -> Rational
```

Drops the digits after `digits` decimal places, rounding toward zero.

**Parameters**

  - `digits` — the decimal places to keep

**Returns**: the truncated fraction, exact

**Examples**

```kex
Rational.of(-7, 3).truncate(1).showValue   # => "-23/10"
```

#### `round`

```kex
round -> Integer
```

Returns the nearest integer, with halves rounding away from zero, as `Float.round` does.

**Returns**: the nearest integer

**Examples**

```kex
Rational.of(5, 2).round    # => 3
Rational.of(-5, 2).round   # => -3
Rational.of(1, 3).round    # => 0
```

```kex
round(digits: Integer) -> Rational
```

Rounds to `digits` decimal places, with halves rounding away from zero, as `round` does.

**Parameters**

  - `digits` — the decimal places to keep

**Returns**: the rounded fraction, exact

**Examples**

```kex
Rational.of(2, 3).round(2).showValue    # => "67/100"
Rational.of(-5, 8).round(2).showValue   # => "-63/100"
Rational.from(1250).round(-2).showValue   # => "1300"
```

#### `div`

```kex
div(other: Rational) -> Integer
```

Returns the quotient of dividing by `other`, rounded toward negative infinity, the quotient that goes with `modulo`, as `Integer.div` does. Dividing by zero raises a division-by-zero error.

**Parameters**

  - `other` — the divisor

**Returns**: the floored quotient

**Examples**

```kex
Rational.of(7, 2).div(Rational.of(2, 3))    # => 5
Rational.of(-7, 2).div(Rational.of(2, 3))   # => -6
```

#### `modulo`

```kex
modulo(other: Rational) -> Rational
```

Returns what is left of the fraction after taking out `div(other)` times `other`. Its sign is that of `other`, as `Integer.modulo`'s is.

**Parameters**

  - `other` — the divisor

**Returns**: the remainder, exact

**Examples**

```kex
Rational.of(7, 2).modulo(Rational.of(2, 3)).showValue    # => "1/6"
Rational.of(-7, 2).modulo(Rational.of(2, 3)).showValue   # => "1/2"
```

#### `divmod`

```kex
divmod(other: Rational) -> (Integer, Rational)
```

Returns `div` and `modulo` together, so +q * other + r == this+ always holds.

**Parameters**

  - `other` — the divisor

**Returns**: the floored quotient and the remainder

**Examples**

```kex
Rational.of(7, 2).divmod(Rational.of(2, 3))   # => (5, 1/6)
```

#### `approximate`

```kex
approximate -> Float
```

The nearest `Float`.

#### `atDigits`

```kex
atDigits(digits: Integer, rounding: (Rational -> Integer)) -> Rational
```

This fraction as a multiple of `10 ^ -digits`, the multiplier chosen by `rounding` from the fraction measured in those units.

#### `decimal`

```kex
decimal(places: Integer) -> String
```

This fraction as a plain decimal rounded to `places` decimals, ties away from zero: `"-0.13"` for `-1/8` at two places.

#### `+` (from Numeric)

```kex
+(other: Rational) -> Rational
```

Adds two fractions.

**Parameters**

  - `other` — the fraction to add

**Returns**: the exact sum

**Examples**

```kex
(Rational.of(1, 2) + Rational.of(1, 3)).showValue   # => "5/6"
```

#### `-` (from Numeric)

```kex
-(other: Rational) -> Rational
```

Subtracts `other` from this fraction.

**Parameters**

  - `other` — the fraction to subtract

**Returns**: the exact difference

**Examples**

```kex
(Rational.of(1, 2) - Rational.of(1, 3)).showValue   # => "1/6"
```

#### `*` (from Numeric)

```kex
*(other: Rational) -> Rational
```

Multiplies two fractions.

**Parameters**

  - `other` — the factor

**Returns**: the exact product

**Examples**

```kex
(Rational.of(2, 3) * Rational.of(3, 4)).showValue   # => "1/2"
```

#### `/` (from Numeric)

```kex
/(other: Rational) -> Rational
```

Divides by `other`. Dividing by zero raises a division-by-zero error.

**Parameters**

  - `other` — the divisor

**Returns**: the exact quotient

**Examples**

```kex
(Rational.of(1, 2) / Rational.of(3, 4)).showValue   # => "2/3"
```

#### `^`

```kex
^(exponent: Integer) -> Rational
```

Raises the fraction to an integer power, exactly. A negative power is the power of the reciprocal, so zero to a negative power raises a division-by-zero error.

**Parameters**

  - `exponent` — the power

**Returns**: the exact result

**Examples**

```kex
(Rational.of(2, 3) ^ 2).showValue    # => "4/9"
(Rational.of(2, 3) ^ -2).showValue   # => "9/4"
```

#### `wholePower`

```kex
wholePower(base: Integer, exponent: Integer) -> Integer
```

`base` to an `exponent` of at least zero. `^` is typed `Integer | Float` for an exponent known only when run; one of at least zero is always an Integer.

### From [`Comparable`](comparable.md#trait-comparable)

  - [`max`](comparable.md#comparable-max) — Returns the larger of this value and `other`, or this value when they are equal.
  - [`min`](comparable.md#comparable-min) — Returns the smaller of this value and `other`, or this value when they are equal.
  - [`clamp`](comparable.md#comparable-clamp) — Returns this value limited to `low`..`high`: `low` when it is below, `high` when it is above, and the value itself otherwise.
  - [`<`](comparable.md#comparable-op-lt) — Returns `true` when this value orders before `other`.
  - [`==`](comparable.md#comparable-op-eq-eq) — Returns `true` when this value compares `Equal` to `other`.
  - [`>`](comparable.md#comparable-op-gt) — Returns `true` when this value orders after `other`.
  - [`<=`](comparable.md#comparable-op-lt-eq) — Returns `true` when this value orders before `other` or equal to it.
  - [`>=`](comparable.md#comparable-op-gt-eq) — Returns `true` when this value orders after `other` or equal to it.

### Defined in other modules

  - [Culture](culture.md#make-rational): [`to`](culture.md#rational-to)

## module `Rational.Rational`

The type's own functions, `Rational.of` and the rest. `Rational` is in the prelude, as the type `Integer.pow` answers for a negative exponent.

### `ZERO` (constant)

Zero, `0/1`.



### `ONE` (constant)

One, `1/1`.



### `from`

```kex
from(n: Integer) -> Rational
```

Builds the rational number equal to an integer.

**Parameters**

  - `n` — the integer

**Returns**: `n/1`

**Examples**

```kex
Rational.from(5).showValue   # => "5"
```

### `of`

```kex
of(numerator: Integer, denominator: Integer) -> Rational
```

Builds the fraction `numerator/denominator` in lowest terms, moving any sign to the numerator. A zero denominator raises the division-by-zero error that integer division raises.

**Parameters**

  - `numerator` — the numerator
  - `denominator` — the denominator, not zero

**Returns**: the fraction in lowest terms

**Examples**

```kex
Rational.of(6, -4).showValue   # => "-3/2"
```

### `parse`

```kex
parse(text: String) -> Rational?
```

Reads a fraction written as `n/d` or as an integer `n`, each part an optionally signed integer. Answers `None` for any other text and for a zero denominator.

**Parameters**

  - `text` — the text to read, such as `"-3/4"` or `"5"`

**Returns**: the fraction in lowest terms, or `None`

**Examples**

```kex
Rational.parse("6/8") == Just(Rational.of(3, 4))   # => true
Rational.parse("5") == Just(Rational.from(5))        # => true
Rational.parse("1/0")                                # => None
```

## extends `Integer`

More functions for [`Integer`](integer.md#make-integer), added by this module.

### `to`

```kex
to(Rational) -> Rational?
```

Converts the integer to the fraction `n/1`.

**Returns**: the fraction, always `Just`

**Examples**

```kex
5.to(Rational)   # => Just(Rational.from(5))
```

## extends `Float`

More functions for [`Float`](float.md#make-float), added by this module.

A `Float` on the left of `-` or `/`. The two others commute.

### `-`

```kex
-(other: Rational) -> Float
```

Subtracts a fraction. The result is a `Float`.

**Parameters**

  - `other` — the fraction to subtract

**Returns**: the approximate difference

**Examples**

```kex
0.75 - Rational.of(1, 2)   # => 0.25
```

### `/`

```kex
/(other: Rational) -> Float
```

Divides by a fraction. The result is a `Float`.

**Parameters**

  - `other` — the divisor

**Returns**: the approximate quotient

**Examples**

```kex
0.75 / Rational.of(1, 2)   # => 1.5
```
