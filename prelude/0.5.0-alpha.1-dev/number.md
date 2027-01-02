---
package: prelude
version: "0.5.0-alpha.1-dev"
source: number.kex
title: NumberParseError
entities:
  - { kind: module, name: "NumberParseError" }
  - { kind: type, name: "NumberParseError" }
  - { kind: make, name: "NumberParseError<T>" }
  - { kind: module, name: "Number" }
  - { kind: make, name: "Number" }
---

# NumberParseError

## module `NumberParseError`

The reason `Integer.parse`, `Float.parse` or `Number.parse` could not read a number, with one case per reason. Positions count characters from the start of the text.

The constructors live in the module `NumberParseError`, so they are always written with it, `NumberParseError.NoDigits`, and never collide with a `NoDigits` of your own.

```kex
match Integer.parse(text) do
  Ok(n) => Money(n, Currency.DEFAULT)
  Error(NumberParseError.Trailing(n, unit)) => Money(n, unit.trim)
  Error(NumberParseError.NoDigits(_)) => die("no amount in ${text}")
  Error(e) => die(e.message)
end
```

Use `parse` when the reason matters. `to(Integer)` only returns `None`.



## type `NumberParseError<T>`

**Variants**

  - `NoDigits(Integer)`
  - `Trailing(T, String)`
  - `BadGrouping(Integer)`
  - `OutOfRange`
  - `BadRadix(Integer)`
  - `BadCulture`



## type `NumberParseError<T>`

**Variants**

  - `NumberParseError(T)`

### Functions

#### `message`

```kex
message -> String
```

Returns the failure as a sentence for a person to read. It is the `Errorable` message (`using Errorable`).

**Returns**: the message

**Examples**

```kex
Integer.parse("abc").mapError(~message)   # => Error("expected a digit at 0")
```

## module `Number`

Reading a number from text that may hold either an integer or a float, and writing numbers by a digit pattern.

### `parse`

```kex
parse(text: String) -> Result<Number, NumberParseError<Number>>
```

Parses `text` as an `Integer` or a `Float`, whichever it describes. A fraction or an exponent makes it a `Float`; otherwise the grammar is `Float.parse`'s.

Use it for input such as a config value or a CSV column that may hold either kind.

**Parameters**

  - `text` — the text to read

**Returns**: the number, or why not

**Examples**

```kex
Number.parse("42")     # => Ok(42)
Number.parse("3.5")    # => Ok(3.5)
Number.parse("x")      # => Error(NumberParseError.NoDigits(0))
```

### `readNumber`

```kex
readNumber(text: String, decimal: Char, groups: (Char, [Integer])?, radix: Integer, fractional: Bool, convert: (String -> String -> T?)) -> Result<T, NumberParseError<T>>
```

Reads the number in `text` with the grammar `Integer.parse`, `Float.parse` and `Number.parse` share. Most callers want one of those.

The grammar is an optional sign, then digits in `radix` (letters above 9 in either case). Once a separator appears, groups must follow `groups` (`(separator, sizes)`, or `None` for no grouping); digits with no separator always read. When `fractional` is true, a decimal part after `decimal` and an exponent (`e3`, `E-2`) may follow.

`convert` gets the sign and digits without separators (`"-1500"`), and the fraction and exponent in canonical form (`".5e3"`, `".0e3"` for an exponent alone, `""` for neither). When it returns `None` the result is `NumberParseError.OutOfRange`. A number followed by more text is `NumberParseError.Trailing`.

**Parameters**

  - `text` — the text to read
  - `decimal` — the decimal separator
  - `groups` — the group separator and sizes, as `Culture.NumberSettings` writes them
  - `radix` — the base of the digits, 2 to 36
  - `fractional` — whether a fraction and an exponent may follow
  - `convert` — the value of the digits read

**Returns**: the value, or why not

**Examples**

```kex
Number.readNumber("1 500 Ft", ',', Just((' ', [3])), 10, false) { |digits, _| digits.to(Integer) }
# => Error(NumberParseError.Trailing(1500, " Ft"))
```

### `format`

```kex
format(parts: [String], values: [Any]) -> NumberFormat
```

Builds a `NumberFormat` from a digit pattern, for `to(String, format)`.

The pattern is checked during compilation, so a bad pattern is a build error.

- `0` is a required digit: `000` pads the integer part to three digits,
  and `.00` always writes two decimals.
- `#` is an optional digit: `#.##` writes at most two decimals and drops
  trailing zeros. Optional digits come before required ones in the
  integer part (`#0`) and after them in the decimals (`.0#`).
- `,` separates groups in the integer part: `#,##0` writes `1,234,567`.
  The digits between the last `,` and the point set the group size. With
  `culture:` the culture's group separator replaces the `,`.
- `.` starts the decimals. The value is rounded to as many decimals as
  the pattern allows, with ties away from zero. A `Float` holds most
  decimals only approximately: the float nearest `1.005` is a little
  below it, so `#.00` writes `1.00`. A `Rational` rounds exactly.

The integer part always has at least one digit, so `#.00` writes `0.50`, never `.50`. A value that rounds to zero has no minus sign.

**Parameters**

  - `parts` — the literal pieces of the tagged literal
  - `values` — the interpolated values

**Returns**: the format

**Examples**

```kex
1.5.to(String, Number.format`#.00`)   # => Just("1.50")
1.5.to(String, Number.format`#.##`)   # => Just("1.5")
2.0.to(String, Number.format`#.##`)   # => Just("2")
7.to(String, Number.format`000`)      # => Just("007")
1234567.to(String, Number.format`#,##0`)   # => Just("1,234,567")
```

## type `Number`

Implements [`Comparable`](comparable.md#trait-comparable).

### `to`

```kex
to(String: Type, radix: Integer) -> String?
```

Writes the number in another base, like the generic `to(value, t, radix:)`.

**Parameters**

  - `String` — the target type
  - `radix` — the base, 2 through 36

**Returns**: the digits

**Examples**

```kex
255.to(String, radix: 16)   # => Just("ff")
```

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

  - [Comparable](comparable.md#make-number): [`compare`](comparable.md#number-compare)
  - [Culture](culture.md#make-number): [`to`](culture.md#number-to)
  - [NumberFormat](number_format.md#make-number): [`to`](number_format.md#number-to)
