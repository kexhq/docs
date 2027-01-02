---
package: prelude
version: "0.5.0-alpha.1-dev"
source: culture.kex
title: Culture
entities:
  - { kind: module, name: "Culture" }
---

# Culture

## module `Culture`

Cultures for parsing and printing numbers and dates: decimal separators, digit grouping, date layout and month and weekday names.

A culture is always passed as an argument. Parsing and printing never read the machine's locale on their own, so a call gives the same result everywhere. Without a culture, numbers use a `.` decimal point and no grouping; pass one for text written for people in a particular place.

```kex
using Culture
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Float.parse("1,44", culture: hu)   # => Ok(1.44)
Float.parse("1,44")       # => Error(NumberParseError.Trailing(1.0, ",44"))
```

### `timeNames`

```kex
timeNames(culture: Culture) -> TimeNames
```

Returns the names `culture` writes dates with: its own if it has them, English otherwise. The presets have names for English, Hungarian, German, French, Spanish, Italian, Portuguese and Dutch.

**Parameters**

  - `culture` — the culture

**Returns**: the names to write with

**Examples**

```kex
Culture.timeNames(Culture.of("HU_HU").or(Culture.DEFAULT)).months.first   # => Just("január")
Culture.timeNames(Culture.DEFAULT).months.first                          # => Just("January")
```

### `dateLayout`

```kex
dateLayout(culture: Culture) -> String
```

Returns the pattern a culture writes dates in: year, month and day in its order, joined by its date separator. A culture without time settings gets `"yyyy-MM-dd"`.

**Parameters**

  - `culture` — the culture

**Returns**: the pattern, such as `"dd.MM.yyyy"`

**Examples**

```kex
Culture.dateLayout(Culture.of("DE_DE").or(Culture.DEFAULT))   # => "dd.MM.yyyy"
```

### `timeLayout`

```kex
timeLayout(culture: Culture) -> String
```

Returns the pattern a culture writes a time of day in: hours, minutes and seconds joined by its time separator, with a 12-hour clock and AM/PM where the culture uses them. A culture without time settings gets `"HH:mm:ss"`.

**Parameters**

  - `culture` — the culture

**Returns**: the pattern, such as `"HH:mm:ss"` or `"h:mm:ss a"`

**Examples**

```kex
Culture.timeLayout(Culture.of("EN_US").or(Culture.DEFAULT))   # => "h:mm:ss a"
```

### `valid?`

```kex
valid?(culture: Culture) -> Bool
```

Returns `true` when the culture's number settings are usable. With grouping, the group separator must differ from the decimal separator and the group sizes must be a non-empty list of positive integers.

Parsing and printing check this themselves: parsing with an invalid culture returns `Error(NumberParseError.BadCulture)` and printing returns `None`. Call `valid?` to report the problem earlier.

**Parameters**

  - `culture` — the culture to check

**Returns**: `true` when the number settings are usable

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Culture.valid?(hu)              # => true
```

### `renderNumber`

```kex
renderNumber(text: String, culture: Culture) -> String?
```

Rewrites a number written with a `.` decimal point, such as `"1500.5"`, with the culture's decimal separator and digit grouping. An exponent passes through unchanged. Returns `None` for an invalid culture (see `valid?`).

Most callers want `(1500.5).to(String, culture: culture)`, which uses it.

**Parameters**

  - `text` — the dot-form text to render
  - `culture` — the culture to render with

**Returns**: the rendered text, or `None` for an invalid culture

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Culture.renderNumber("1500.5", hu)              # => Just("1\u{A0}500,5")
```

### `renderFormatted`

```kex
renderFormatted(text: String, format: NumberFormat, culture: Culture) -> String?
```

Rewrites `text`, as `NumberFormat.layOut` wrote it, with the culture's separators. A pattern with groups, such as `#,##0.00`, keeps its own group size and takes the culture's group separator, or `,` from a culture that does not group; a pattern without groups is grouped as the culture groups, as `renderNumber` does. Returns `None` for an invalid culture.

Most callers want `n.to(String, format, culture: culture)`, which uses it.

**Parameters**

  - `text` — the laid-out text, with `,` groups and a `.` point
  - `format` — the pattern it was laid out by
  - `culture` — the culture to render with

**Returns**: the rendered text, or `None` for an invalid culture

**Examples**

```kex
let de = Culture.of("DE_DE").or(Culture.DEFAULT)
Culture.renderFormatted("1,234.50", Number.format`#,##0.00`, de)
# => Just("1.234,50")
```

## record `NumberSettings`

How a culture writes numbers: its decimal separator and its digit grouping.

**Fields**

  - `decimalSeparator` : [Char](char.md#make-char) (optional)
  - `groups` : ([Char](char.md#make-char), [[Integer](integer.md#make-integer)])? (optional)



## record `TimeSettings`

How a culture writes dates and times: the layout `to(String, culture:)` uses on a `Date`, `Time` or `DateTime`, and the names a `Date.format` pattern uses.

**Fields**

  - `dateOrder` : [[Atom](atom.md#make-atom)]
  - `dateSeparator` : [Char](char.md#make-char)
  - `timeSeparator` : [Char](char.md#make-char)
  - `twelveHour?` : [Bool](bool.md#make-bool) (optional)
  - `names` : [TimeNames](date_format.md#record-dateformat-timenames)? (optional)



## record `Culture`

A named set of settings for parsing and printing numbers and dates.

Get a preset with `of`, the machine's culture with `local`, or write the record yourself. A custom culture only needs `numbers`; `time` defaults to `None`.

**Fields**

  - `name` : [String](string.md#make-string) (optional)
  - `numbers` : [NumberSettings](#record-culture-numbersettings)
  - `time` : [TimeSettings](#record-culture-timesettings)? (optional)



## module `Culture.Culture`

The type's own functions: `Culture.Culture.of`, or `Culture.of` under `using Culture`.

### `DEFAULT` (constant)

```kex
DEFAULT : Culture
```

The culture used when none is given: a `.` decimal point, no grouping and no time settings. `Float.parse(s)` and `Float.parse(s, culture: DEFAULT)` give the same result. It suits text written by programs, such as protocols, data files and logs.



### `of`

```kex
of(code: String) -> Culture?
```

Returns the preset culture for `code`, or `None` for an unknown tag.

Case does not matter and `-` reads as `_`, so `"hu-HU"` and `"HU_HU"` find the same culture.

**Parameters**

  - `code` — the ISO tag, such as `"HU_HU"`

**Returns**: the culture, or `None`

**Examples**

```kex
Culture.of("HU_HU").or(Culture.DEFAULT).name   # => "HU_HU"
Culture.of("hu-HU").or(Culture.DEFAULT).name   # => "HU_HU"
Culture.of("XX_YY")                            # => None
```

### `local` (foul)

```kex
local -> Culture
```

Returns the machine's culture, named by the first of `LC_ALL`, `LC_NUMERIC` and `LANG` that is set. Falls back to `DEFAULT` when none is set or the first one set names no known culture.

Parsing and printing never read the locale themselves, so read it once and pass it on:

```kex
let culture = Culture.local
Float.parse(input, culture: culture)
```

**Returns**: the machine's culture, or `DEFAULT`

## module `Culture.Integer`

Reading numbers written in a culture. With `using Culture`, these `parse` functions join the prelude's `Integer.parse`, `Float.parse` and `Number.parse`: a call with `culture:` reaches them, one without reaches the prelude's.

```kex
using Culture
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Float.parse("1,44", culture: hu)       # => Ok(1.44)
Integer.parse("1 500", culture: hu)    # => Ok(1500)
```

### `parse`

```kex
parse(text: String, radix: Integer, culture: Culture) -> Result<Integer, NumberParseError<Integer>>
```

Parses `text` as an integer written in `culture`: an optional sign, then decimal digits. Group separators must follow the culture's grouping; digits with no separator read in every culture. Otherwise the grammar is `Integer.parse`'s.

**Parameters**

  - `text` — the text to read
  - `culture` — whose group separators to accept

**Returns**: the integer, or why not; `NumberParseError.BadCulture` for an invalid culture (see `Culture.valid?`)

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Integer.parse("1 500", culture: hu)   # => Ok(1500)
Integer.parse("1500", culture: hu)    # => Ok(1500)
Integer.parse("1 50", culture: hu)    # => Error(NumberParseError.BadGrouping(2))
```

## module `Culture.Float`

### `parse`

```kex
parse(text: String, culture: Culture) -> Result<Float, NumberParseError<Float>>
```

Parses `text` as a float written in `culture`: digits grouped by its rules if separators appear, an optional decimal part after its decimal separator, and an optional exponent. Otherwise the grammar is `Float.parse`'s.

**Parameters**

  - `text` — the text to read
  - `culture` — whose decimal and group separators to accept

**Returns**: the float, or why not; `NumberParseError.BadCulture` for an invalid culture

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Float.parse("1,44", culture: hu)   # => Ok(1.44)
```

## module `Culture.Number`

### `parse`

```kex
parse(text: String, culture: Culture) -> Result<Number, NumberParseError<Number>>
```

Parses `text` as an `Integer` or a `Float` written in `culture`, whichever it describes: a fraction or an exponent makes it a `Float`.

**Parameters**

  - `text` — the text to read
  - `culture` — whose decimal and group separators to accept

**Returns**: the number, or why not; `NumberParseError.BadCulture` for an invalid culture

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Number.parse("1 500,5", culture: hu)   # => Ok(1500.5)
Number.parse("1 500", culture: hu)     # => Ok(1500)
```

## extends `Number`

More functions for [`Number`](number.md#make-number), added by this module.

Number rendering in a culture, for `using Culture`.

### `to`

```kex
to(String: Type, format: NumberFormat, culture: Culture) -> String?
```

Writes the number with a culture's decimal separator and digit grouping. An exponent passes through unchanged. Returns `None` for an invalid culture (see `Culture.valid?`).

**Parameters**

  - `String` — the target type
  - `culture` — the culture to render with

**Returns**: the text, or `None` for an invalid culture

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
(1500.5).to(String, culture: hu)              # => Just("1\u{A0}500,5")
42.to(String, culture: hu)                    # => Just("42")
```

## extends `Rational`

More functions for [`Rational`](rational.md#record-rational-rational), added by this module.

### `to`

```kex
to(String: Type, format: NumberFormat, culture: Culture) -> String?
```

Writes the fraction as a decimal by a digit pattern, then with a culture's separators, as `Number`'s `to(String, format, culture:)` does. The fraction is rounded exactly. Returns `None` for an invalid pattern or culture.

**Parameters**

  - `String` — the target type
  - `format` — the pattern
  - `culture` — the culture to render with

**Returns**: the text, or `None`

**Examples**

```kex
let de = Culture.of("DE_DE").or(Culture.DEFAULT)
Rational.of(10001, 8).to(String, Number.format`#,##0.00`, culture: de)   # => Just("1.250,13")
```

## extends `Date`

More functions for [`Date`](date.md#record-date-date), added by this module.

Date and time rendering in a culture, for `using Culture`.

### `to`

```kex
to(String: Type, format: DateFormat, culture: Culture) -> String?
```

Writes the date by a CLDR pattern, with `culture`'s month and weekday names, or English ones if the culture has none.

**Parameters**

  - `String` — the target type
  - `format` — the pattern
  - `culture` — where the names come from

**Returns**: the text, or `None`

**Examples**

```kex
let hu = Culture.of("HU_HU").or(Culture.DEFAULT)
Date.of(2026, 11, 7).try.to(String, Date.format`yyyy. MMMM d.`, culture: hu)
# => Just("2026. november 7.")
```

## extends `Time`

More functions for [`Time`](time.md#record-time-time), added by this module.

### `to`

```kex
to(String: Type, format: DateFormat, culture: Culture) -> String?
```

Writes the time of day by a CLDR pattern, with `culture`'s day-period names.

**Parameters**

  - `String` — the target type
  - `format` — the pattern
  - `culture` — where the names come from

**Returns**: the text, or `None`

## extends `DateTime`

More functions for [`DateTime`](date_time.md#record-datetime-datetime), added by this module.

### `to`

```kex
to(String: Type, format: DateFormat, culture: Culture) -> String?
```

Writes the instant by a CLDR pattern, with `culture`'s names.

**Parameters**

  - `String` — the target type
  - `format` — the pattern
  - `culture` — where the names come from

**Returns**: the text, or `None`
