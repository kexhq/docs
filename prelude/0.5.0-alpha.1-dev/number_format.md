---
package: prelude
version: "0.5.0-alpha.1-dev"
source: number_format.kex
title: NumberFormat
entities:
  - { kind: record, name: "NumberFormat" }
  - { kind: module, name: "NumberFormat" }
  - { kind: make, name: "Number" }
---

# NumberFormat

## record `NumberFormat`

A digit pattern such as `"#,##0.00"` for `to(String, format)`; the patterns are described at `Number.format`. Build one with `Number.format`, which checks the pattern during compilation, or with `NumberFormat.parse` for a pattern known only at run time.

**Fields**

  - `pattern` : [String](string.md#make-string)
  - `parsed` : [NumberFormat.Layout](#record-numberformat-layout)? (optional)



## module `NumberFormat`

### `parse`

```kex
parse(pattern: String) -> Result<NumberFormat, Format.PatternError>
```

Checks a digit pattern known only at run time and returns it as a `NumberFormat`. `Number.format` describes the patterns.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format, or where the pattern goes wrong

**Examples**

```kex
NumberFormat.parse("#.00").map(&.pattern)   # => Ok("#.00")
NumberFormat.parse("#.#0")   # => Error(Format.PatternError { position: 3, message: "..." })
```

### `prepare`

```kex
prepare(pattern: String) -> NumberFormat
```

Returns `pattern` as a `NumberFormat`, read now so it is not read again each time it writes a number. A pattern that is not valid makes a format that writes nothing: `to(String, format)` answers `None`.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format

**Examples**

```kex
1.5.to(String, NumberFormat.prepare("#.00"))   # => Just("1.50")
```

### `layoutOf`

```kex
layoutOf(format: NumberFormat) -> Result<NumberFormat.Layout, Format.PatternError>
```

The layout `format` writes by: the one it keeps, else its pattern read now.

**Parameters**

  - `format` — the format

**Returns**: the layout, or where the pattern goes wrong

**Examples**

```kex
NumberFormat.layoutOf(NumberFormat.prepare("#,##0")).map(&.groupSize)   # => Ok(Just(3))
```

### `layout`

```kex
layout(pattern: String) -> Result<NumberFormat.Layout, Format.PatternError>
```

Returns what a pattern writes: the fewest integer digits, the fewest and the most decimals, and the group size. For a bad pattern it returns where it goes wrong.

**Parameters**

  - `pattern` — the pattern

**Returns**: the layout, or the problem

**Examples**

```kex
NumberFormat.layout("#,##0.0##").map(&.groupSize)   # => Ok(Just(3))
```

### `layOut`

```kex
layOut(text: String, layout: NumberFormat.Layout) -> String
```

Lays out `text`, a plain decimal such as `"-1234.5"` already rounded to `layout.mostDecimals`, by `layout`: leading zeros up to the fewest integer digits, trailing zeros kept down to the fewest decimals, and `,` between groups. A value that is all zeros has no minus sign. Each number type's `to(String, format)` rounds its own way, then lays out with this.

**Parameters**

  - `text` — the rounded decimal
  - `layout` — what the pattern writes

**Returns**: the text the pattern describes

**Examples**

```kex
NumberFormat.layout("#,##0.0#").map { |l| NumberFormat.layOut("1234.50", l) }   # => Ok("1,234.5")
```

## record `Layout`

What a pattern writes, as `NumberFormat.layout` reads it.

**Fields**

  - `integerDigits` : [Integer](integer.md#make-integer)
  - `fewestDecimals` : [Integer](integer.md#make-integer)
  - `mostDecimals` : [Integer](integer.md#make-integer)
  - `groupSize` : [Integer](integer.md#make-integer)?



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
1234.5.to(String, Number.format`#.00`)      # => Just("1234.50")
1234.5.to(String, Number.format`#,##0.0`)   # => Just("1,234.5")
(-0.001).to(String, Number.format`#.#`)     # => Just("0")
42.to(String, Number.format`0000.0`)        # => Just("0042.0")
```
