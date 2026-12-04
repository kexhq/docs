---
package: prelude
version: "0.4.0-rc.5-dev"
source: date_format.kex
title: DateFormat
entities:
  - { kind: record, name: "DateFormat" }
  - { kind: record, name: "TimeNames" }
  - { kind: module, name: "DateFormat" }
  - { kind: make, name: "Date" }
  - { kind: make, name: "Time" }
  - { kind: make, name: "DateTime" }
  - { kind: record, name: "PatternError" }
---

# DateFormat

## record `DateFormat`

A CLDR pattern such as `"yyyy-MM-dd HH:mm"` for `to(String, format)` on a date, a time of day or an instant. The patterns are described at `Date.format`. Build one with the `Date.format` tagged literal, or with `DateFormat.parse` for a pattern known only at run time.

**Fields**

  - `pattern` : [String](string.md#make-string)



## record `TimeNames`

The words dates and times are written with, which `MMMM`, `MMM`, `EEEE`, `EEE` and `a` in a `Date.format` pattern produce.

**Fields**

  - `months` : [[String](string.md#make-string)]
  - `shortMonths` : [[String](string.md#make-string)]
  - `weekdays` : [[String](string.md#make-string)]
  - `shortWeekdays` : [[String](string.md#make-string)]
  - `dayPeriods` : ([String](string.md#make-string), [String](string.md#make-string))



## module `DateFormat`

### `ENGLISH_NAMES` (constant)

```kex
ENGLISH_NAMES : TimeNames
```

The English month, weekday and day-period names, which `to(String, format)` writes with.



### `parse`

```kex
parse(pattern: String) -> Result<DateFormat, PatternError>
```

Checks a pattern known only at run time and returns it as a `DateFormat`. `Date.format` describes the patterns.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format, or where the pattern goes wrong

**Examples**

```kex
DateFormat.parse("yyyy-MM-dd")   # => Ok(DateFormat { pattern: "yyyy-MM-dd" })
DateFormat.parse("yyyy-QQ")      # => Error(PatternError { message: "...", position: 5 })
```

### `pieces`

```kex
pieces(pattern: String) -> Result<[Piece], (Integer, String)>
```

Splits a pattern into its fields and its literal text. For a bad pattern it returns the index of the first problem and a message.

**Parameters**

  - `pattern` — the pattern

**Returns**: the pieces, or the problem

**Examples**

```kex
DateFormat.pieces("d MMM")   # => Ok([PatternField('d', 1), PatternText(" "), PatternField('M', 3)])
```

### `renderParts`

```kex
renderParts(format: DateFormat, date: Date?, time: Time?, offset: Duration?, names: TimeNames) -> String?
```

Writes whichever of `date`, `time` and `offset` are given by a pattern, with `names`. Returns `None` for a bad pattern or when the pattern asks for a field that is missing, such as an hour of a `Date`.

Callers normally use `to(String, format)` on `Date`, `Time` or `DateTime` instead.

**Parameters**

  - `format` — the pattern
  - `date` — the calendar date, when the value has one
  - `time` — the time of day, when the value has one
  - `offset` — the offset from UTC, when the value has one
  - `names` — the month, weekday and day-period names

**Returns**: the text, or `None`

## type `Piece`

One piece of a pattern: a field letter written `width` times, or text written as it stands.

**Variants**

  - `PatternField(Char, Integer)`
  - `PatternText(String)`



## extends `Date`

More functions for [`Date`](date.md#record-date), added by this module.

### `to`

```kex
to(String: Type, format: DateFormat) -> String?
```

Writes the date by a CLDR pattern, with English month and weekday names. Patterns are described at `Date.format`.

**Parameters**

  - `String` — the target type
  - `format` — the pattern

**Returns**: the text, or `None` when the pattern asks for a time field, which a date does not have

**Examples**

```kex
Date.of(2026, 11, 7).try.to(String, Date.format`yyyy-MM-dd`)   # => Just("2026-11-07")
Date.of(2026, 11, 7).try.to(String, Date.format`EEEE, d MMMM yyyy`)
# => Just("Saturday, 7 November 2026")
```

## extends `Time`

More functions for [`Time`](time.md#record-time), added by this module.

### `to`

```kex
to(String: Type, format: DateFormat) -> String?
```

Writes the time of day by a CLDR pattern. Patterns are described at `Date.format`.

**Parameters**

  - `String` — the target type
  - `format` — the pattern

**Returns**: the text, or `None` when the pattern asks for a date or an offset field, which a time of day does not have

**Examples**

```kex
Time.of(14, 3, 0).try.to(String, Date.format`HH:mm`)     # => Just("14:03")
Time.of(14, 3, 0).try.to(String, Date.format`h:mm a`)    # => Just("2:03 PM")
```

## extends `DateTime`

More functions for [`DateTime`](date_time.md#record-datetime), added by this module.

### `to`

```kex
to(String: Type, format: DateFormat) -> String?
```

Writes the instant by a CLDR pattern, at its own offset. Patterns are described at `Date.format`.

**Parameters**

  - `String` — the target type
  - `format` — the pattern

**Returns**: the text, or `None` for a pattern that is not valid

**Examples**

```kex
DateTime.parse("2026-07-30T14:03:00+02:00").try.to(String, Date.format`yyyy-MM-dd HH:mm XXX`)
# => Just("2026-07-30 14:03 +02:00")
```

## record `PatternError`

The error `NumberFormat.parse` and `DateFormat.parse` return for a pattern they cannot read. It says where the pattern goes wrong and why, for the pattern's author to fix.

**Fields**

  - `position` : [Integer](integer.md#make-integer)
  - `message` : [String](string.md#make-string)


