---
package: prelude
version: "0.5.0-alpha.1-dev"
source: date_format.kex
title: DateFormat
entities:
  - { kind: module, name: "DateFormat" }
---

# DateFormat

## module `DateFormat`

### `ENGLISH_NAMES` (constant)

```kex
ENGLISH_NAMES : TimeNames
```

The English month, weekday and day-period names, which `to(String, format)` writes with.



### `parse`

```kex
parse(pattern: String) -> Result<DateFormat, Format.PatternError>
```

Checks a pattern known only at run time and returns it as a `DateFormat`. `Date.format` describes the patterns.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format, or where the pattern goes wrong

**Examples**

```kex
DateFormat.parse("yyyy-MM-dd").map(&.pattern)   # => Ok("yyyy-MM-dd")
DateFormat.parse("yyyy-QQ")      # => Error(Format.PatternError { position: 5, message: "..." })
```

### `prepare`

```kex
prepare(pattern: String) -> DateFormat
```

Returns `pattern` as a `DateFormat`, read now so it is not read again each time it writes a value. A pattern that is not valid makes a format that writes nothing: `to(String, format)` answers `None`.

**Parameters**

  - `pattern` — the pattern

**Returns**: the format

**Examples**

```kex
Date.of(2026, 11, 7).try.to(String, DateFormat.prepare("d MMM"))   # => Just("7 Nov")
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

## record `DateFormat`

A CLDR pattern such as `"yyyy-MM-dd HH:mm"` for `to(String, format)` on a date, a time of day or an instant. The patterns are described at `Date.format`. Build one with the `Date.format` tagged literal, or with `DateFormat.parse` for a pattern known only at run time.

**Fields**

  - `pattern` : [String](string.md#make-string)
  - `parsed` : [[Piece](#type-dateformat-piece)]? (optional)



## type `Piece`

One piece of a pattern: a field letter written `width` times, or text written as it stands.

**Variants**

  - `PatternField(Char, Integer)`
  - `PatternText(String)`



## record `TimeNames`

The words dates and times are written with, which `MMMM`, `MMM`, `EEEE`, `EEE` and `a` in a `Date.format` pattern produce.

**Fields**

  - `months` : [[String](string.md#make-string)]
  - `shortMonths` : [[String](string.md#make-string)]
  - `weekdays` : [[String](string.md#make-string)]
  - `shortWeekdays` : [[String](string.md#make-string)]
  - `dayPeriods` : ([String](string.md#make-string), [String](string.md#make-string))


