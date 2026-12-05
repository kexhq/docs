---
package: prelude
version: "0.4.0-rc.5-dev"
source: number_format.kex
title: NumberFormat
entities:
  - { kind: record, name: "NumberFormat" }
  - { kind: module, name: "NumberFormat" }
  - { kind: make, name: "Number" }
  - { kind: record, name: "PatternError" }
---

# NumberFormat

## record `NumberFormat`

A digit pattern such as `"#.00"` for `to(String, format)`; the patterns are described at `Number.format`. Build one with `Number.format`, which checks the pattern during compilation, or with `NumberFormat.parse` for a pattern known only at run time.

**Fields**

  - `pattern` : [String](string.md#make-string)



## module `NumberFormat`

### `parse`

```kex
parse(pattern: String) -> Result<NumberFormat, PatternError>
```

Checks a digit pattern known only at run time and returns it as a `NumberFormat`. `Number.format` describes the patterns.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format, or where the pattern goes wrong

**Examples**

```kex
NumberFormat.parse("#.00")   # => Ok(NumberFormat { pattern: "#.00" })
NumberFormat.parse("#.#0")   # => Error(PatternError { message: "...", position: 3 })
```

### `layout`

```kex
layout(pattern: String) -> Result<(Integer, Integer, Integer), (Integer, String)>
```

Returns what a pattern writes: the fewest integer digits, the fewest decimals and the most decimals. For a bad pattern it returns the index of the first problem and a message.

**Parameters**

  - `pattern` — the pattern

**Returns**: the layout, or the problem

**Examples**

```kex
NumberFormat.layout("#0.0##")   # => Ok((1, 1, 3))
```

## extends `Number`

More functions for [`Number`](number.md#make-number), added by this module.

### `to`

```kex
to(String: Type, format: NumberFormat) -> String?
```

Writes the number by a digit pattern, described at `Number.format`.

**Parameters**

  - `String` — the target type
  - `format` — the pattern

**Returns**: the text, or `None` when the pattern is not valid

**Examples**

```kex
1234.5.to(String, Number.format`#.00`)    # => Just("1234.50")
(-0.001).to(String, Number.format`#.#`)   # => Just("0")
42.to(String, Number.format`0000.0`)      # => Just("0042.0")
```

### `leadingZeros`

```kex
leadingZeros(text: String, width: Integer) -> String
```

`text` with leading zeros up to `width` characters.

### `trailingZeros`

```kex
trailingZeros(text: String, width: Integer) -> String
```

`text` with exactly `width` characters if it is shorter, or with its trailing zeros dropped down to `width` characters if it is longer.

## record `PatternError`

The error `NumberFormat.parse` and `DateFormat.parse` return for a pattern they cannot read. It says where the pattern goes wrong and why, for the pattern's author to fix.

**Fields**

  - `position` : [Integer](integer.md#make-integer)
  - `message` : [String](string.md#make-string)

Implements [`Errorable`](errorable.md#trait-errorable-errorable).

### Defined in other modules

  - [Errorable](errorable.md#make-patternerror): [`message`](errorable.md#patternerror-message)
