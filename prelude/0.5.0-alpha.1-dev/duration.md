---
package: prelude
version: "0.5.0-alpha.1-dev"
source: duration.kex
title: Duration
entities:
  - { kind: type, name: "Duration" }
  - { kind: module, name: "TimeUnit" }
  - { kind: make, name: "Integer" }
  - { kind: make, name: "Float" }
  - { kind: make, name: "Measure<Quantity.Time>" }
  - { kind: module, name: "Duration" }
---

# Duration

Elapsed time. A `Duration` is a `Measure<Quantity.Time>` (see units.kex) whose `canonical` value is an exact `Integer` count of nanoseconds, so a span of centuries adds back to the nanosecond it came from. This file declares the type, the time units (`TimeUnit`) and their factors, the `5.second` constructors, the functions a span has beyond those of every measure, its ISO 8601 form, and the `Duration` module for zero spans and UTC offsets.

## type `Duration`

A span of time, which is any measure of time.

`Time`, `Date` and `DateTime` take one: +Date.today() + 3.day+. Every timeout takes one too: `Task.sleep(500.millisecond)`.

**Variants**

  - `Measure(Quantity.Time)`



## module `TimeUnit`

The units of time, from nanoseconds to weeks. The base unit is the nanosecond: a time measure holds a whole number of them.

They live in the module `TimeUnit`, so they are always written with it, `TimeUnit.Hour`, and never collide with an `Hour` or a `Second` of your own. The receivers `5.second` through `2.week` below build measures in them.

```kex
90.minute.to(String, in: TimeUnit.Hour)   # => Just("1.5 h")
```

### `Nanosecond` (constant)

```kex
Nanosecond : Unit<Quantity.Time>
```



### `Microsecond` (constant)

```kex
Microsecond : Unit<Quantity.Time>
```



### `Millisecond` (constant)

```kex
Millisecond : Unit<Quantity.Time>
```



### `Second` (constant)

```kex
Second : Unit<Quantity.Time>
```



### `Minute` (constant)

```kex
Minute : Unit<Quantity.Time>
```



### `Hour` (constant)

```kex
Hour : Unit<Quantity.Time>
```



### `Day` (constant)

```kex
Day : Unit<Quantity.Time>
```



### `Week` (constant)

```kex
Week : Unit<Quantity.Time>
```



## extends `Integer`

More functions for [`Integer`](integer.md#make-integer), added by this module.

Time measures from an `Integer`: `5.second`, `90.minute`, `2.week`, and the calendar spans `1.month` and `2.year`.

The measure is shown in the unit you named, so `90.minute` prints as minutes, though it holds 5,400,000,000,000 nanoseconds. `1.month` and `2.year` answer a `Period` (period.kex) instead: a month or a year has no fixed length, so it is not a `Duration`.

### `nanosecond`

```kex
nanosecond -> Duration
```

This many nanoseconds, as a `Duration`.

**Returns**: the span, displayed in nanoseconds

**Examples**

```kex
100.nanosecond.to(String)   # => Just("100.0 ns")
```

### `microsecond`

```kex
microsecond -> Duration
```

This many microseconds, as a `Duration`.

**Returns**: the span, displayed in microseconds

**Examples**

```kex
250.microsecond.to(String)   # => Just("250.0 μs")
```

### `millisecond`

```kex
millisecond -> Duration
```

This many milliseconds, as a `Duration`.

**Returns**: the span, displayed in milliseconds

**Examples**

```kex
500.millisecond.to(String)   # => Just("500.0 ms")
```

### `second`

```kex
second -> Duration
```

This many seconds, as a `Duration`.

**Returns**: the span, displayed in seconds

**Examples**

```kex
5.second.to(String)   # => Just("5.0 s")
```

### `minute`

```kex
minute -> Duration
```

This many minutes, as a `Duration`.

**Returns**: the span, displayed in minutes

**Examples**

```kex
90.minute.to(String, in: TimeUnit.Hour)   # => Just("1.5 h")
```

### `hour`

```kex
hour -> Duration
```

This many hours, as a `Duration`.

**Returns**: the span, displayed in hours

**Examples**

```kex
(1.hour + 30.minute).showValue   # => "1.5 h"
```

### `day`

```kex
day -> Duration
```

This many days, as a `Duration`.

**Returns**: the span, displayed in days

**Examples**

```kex
1.day.convertTo(TimeUnit.Hour).showValue   # => "24.0 h"
```

### `week`

```kex
week -> Duration
```

This many weeks, as a `Duration`.

**Returns**: the span, displayed in weeks

**Examples**

```kex
2.week.to(String)   # => Just("2.0 wk")
```

### `month`

```kex
month -> Period.Period
```

Returns a `Period` of this many calendar months. A month has no fixed length, so this is a calendar span rather than a `Duration`.

**Returns**: the calendar span

**Examples**

```kex
(Date.of(2026, 7, 30).try + 1.month).iso   # => "2026-08-30"
```

_The calendar clamps a day that does not exist_

```kex
(Date.of(2026, 1, 31).try + 1.month).iso   # => "2026-02-28"
```

### `year`

```kex
year -> Period.Period
```

Returns a `Period` of this many calendar years.

**Returns**: the calendar span

**Examples**

```kex
(Date.of(2024, 2, 29).try + 1.year).iso   # => "2025-02-28"
```

### `timeMeasure`

```kex
timeMeasure(nanosPerUnit: Integer, unit: Unit<Quantity.Time>) -> Duration
```

This many units of `nanosPerUnit` nanoseconds each, shown in `unit`.

## extends `Float`

More functions for [`Float`](float.md#make-float), added by this module.

Time measures from a `Float`, for fractional amounts: `1.5.hour`, `0.25.second`. The span is rounded to the nearest nanosecond.

### `nanosecond`

```kex
nanosecond -> Duration
```

This many nanoseconds, as a `Duration`.

**Returns**: the span, displayed in nanoseconds

### `microsecond`

```kex
microsecond -> Duration
```

This many microseconds, as a `Duration`.

**Returns**: the span, displayed in microseconds

### `millisecond`

```kex
millisecond -> Duration
```

This many milliseconds, as a `Duration`.

**Returns**: the span, displayed in milliseconds

**Examples**

```kex
2.5.millisecond.to(String)   # => Just("2.5 ms")
```

### `second`

```kex
second -> Duration
```

This many seconds, as a `Duration`.

**Returns**: the span, displayed in seconds

**Examples**

```kex
0.25.second.to(String)   # => Just("0.25 s")
```

### `minute`

```kex
minute -> Duration
```

This many minutes, as a `Duration`.

**Returns**: the span, displayed in minutes

### `hour`

```kex
hour -> Duration
```

This many hours, as a `Duration`.

**Returns**: the span, displayed in hours

**Examples**

```kex
1.5.hour.to(String)   # => Just("1.5 h")
```

### `day`

```kex
day -> Duration
```

This many days, as a `Duration`.

**Returns**: the span, displayed in days

### `week`

```kex
week -> Duration
```

This many weeks, as a `Duration`.

**Returns**: the span, displayed in weeks

### `timeMeasure`

```kex
timeMeasure(unit: Unit<Quantity.Time>) -> Duration
```

This many +unit+s, rounded to the nearest nanosecond.

## extends `Measure<Quantity.Time>`

More functions for [`Measure`](units.md#record-measure), added by this module.

Functions on a `Duration` beyond those every measure has.

### `wholeNanoseconds`

```kex
wholeNanoseconds -> Integer
```

Returns the span as a whole number of nanoseconds, exactly.

**Returns**: the nanoseconds

**Examples**

```kex
7.nanosecond.wholeNanoseconds   # => 7
1.5.second.wholeNanoseconds     # => 1500000000
```

### `wholeMicroseconds`

```kex
wholeMicroseconds -> Integer
```

Returns the whole microseconds in the span, truncated toward zero.

**Returns**: the microseconds

### `wholeMilliseconds`

```kex
wholeMilliseconds -> Integer
```

Returns the whole milliseconds in the span, truncated toward zero.

**Returns**: the milliseconds

**Examples**

```kex
500.millisecond.wholeMilliseconds   # => 500
```

### `wholeSeconds`

```kex
wholeSeconds -> Integer
```

Returns the whole seconds in the span, truncated toward zero.

**Returns**: the seconds

**Examples**

```kex
2.hour.wholeSeconds   # => 7200
```

### `wholeMinutes`

```kex
wholeMinutes -> Integer
```

Returns the whole minutes in the span, truncated toward zero.

**Returns**: the minutes

**Examples**

```kex
90.minute.wholeMinutes   # => 90
1.5.hour.wholeMinutes    # => 90
```

### `wholeHours`

```kex
wholeHours -> Integer
```

Returns the whole hours in the span, truncated toward zero, so a partial hour does not count.

**Returns**: the hours

**Examples**

```kex
90.minute.wholeHours   # => 1
```

### `wholeDays`

```kex
wholeDays -> Integer
```

Returns the whole days in the span, truncated toward zero.

Adding a span to a `Date` uses this, so +date + 36.hour+ moves one day forward.

**Returns**: the days

**Examples**

```kex
36.hour.wholeDays   # => 1
2.week.wholeDays    # => 14
```

### `wholeWeeks`

```kex
wholeWeeks -> Integer
```

Returns the whole weeks in the span, truncated toward zero.

**Returns**: the weeks

**Examples**

```kex
14.day.wholeWeeks   # => 2
```

### `seconds`

```kex
seconds -> Float
```

Returns the span's length in seconds, fraction included. `wholeSeconds` gives an Integer.

**Returns**: the seconds

**Examples**

```kex
1.5.minute.seconds        # => 90.0
500.millisecond.seconds   # => 0.5
```

### `negated`

```kex
negated -> Duration
```

Returns the same span with its sign flipped.

**Returns**: the negated span

**Examples**

```kex
90.minute.negated.negative?   # => true
```

### `abs`

```kex
abs -> Duration
```

Returns the span's length without its sign.

**Returns**: the absolute span

**Examples**

```kex
(1.hour - 90.minute).abs.wholeMinutes   # => 30
```

### `zero?`

```kex
zero? -> Bool
```

Returns `true` when the span is exactly zero.

**Returns**: `true` for a zero span

**Examples**

```kex
Duration.zero().zero?   # => true
```

### `negative?`

```kex
negative? -> Bool
```

Returns `true` when the span points backwards.

`until` returns a negative span when the other moment is earlier, so this tells you which came first.

**Returns**: `true` for a negative span

**Examples**

```kex
date.until(other).negative?   # => true when `other` is earlier
```

### `positive?`

```kex
positive? -> Bool
```

Returns `true` when the span points forwards.

**Returns**: `true` for a positive span

**Examples**

```kex
90.minute.positive?   # => true
```

### `*`

```kex
*(factor: Number) -> Duration
```

Multiplies the span by a plain number.

The span must come first: write `1.day * 3`, not `3 * 1.day`. The result is rounded to the nearest nanosecond.

**Parameters**

  - `factor` — the factor to multiply by

**Returns**: the scaled span

**Examples**

```kex
(90.minute * 2).wholeHours   # => 3
(1.day * 0.5).showValue      # => "0.5 d"
```

### `/`

```kex
/(divisor: Number) -> Duration
```

Divides the span by a plain number.

An Integer divisor truncates toward zero, as Integer `/` does; a Float one rounds to the nearest nanosecond.

**Parameters**

  - `divisor` — the number to divide by

**Returns**: the scaled span

**Examples**

```kex
(90.minute / 2).wholeMinutes   # => 45
```

### `iso`

```kex
iso -> String
```

Returns the span in ISO 8601 form, in hours, minutes and seconds.

Fractions of a second are written as a `Time`'s `iso` writes them. A zero span is `PT0S`, and a negative one starts with `-`.

String interpolation shows a span as every measure shows, as value and unit (`"90.0 s"`); `iso` gives the standard form.

**Returns**: the ISO 8601 duration

**Examples**

```kex
90.minute.iso          # => "PT1H30M"
500.millisecond.iso    # => "PT0.500S"
(-2).second.iso        # => "-PT2S"
Duration.zero().iso    # => "PT0S"
```

### `nearestNanosecond`

```kex
nearestNanosecond(total: Number) -> Integer
```

A nanosecond count as an Integer: a span's canonical value always is one, and a Float (from a fractional factor, or a Measure built by hand) is rounded to the nearest.

### `isoFraction`

```kex
isoFraction(nanosecond: Integer) -> String
```

A fraction of a second as ISO 8601 writes it: 3, 6 or 9 digits, whichever is the shortest that loses nothing, after a `.`. A fraction of 0 gives `""`.

## module `Duration`

Building elapsed spans, and UTC offsets.

### `zero`

```kex
zero -> Duration
```

Returns a span of zero length, which is also the UTC offset.

**Returns**: the zero span

**Examples**

```kex
Duration.zero().zero?   # => true
date.at(time, Duration.zero()).iso   # => "...T09:00:00Z"
```

### `utcOffset`

```kex
utcOffset(hours: Integer, minutes: Integer) -> Duration
```

Returns a UTC offset of `hours` and `minutes`.

If either part is negative the whole offset is west of UTC, so `utcOffset(-5, 30)` is five and a half hours behind UTC.

**Parameters**

  - `hours` — the hour part of the offset
  - `minutes` — the minute part of the offset

**Returns**: the offset

**Examples**

```kex
Duration.utcOffset(2, 0).wholeSeconds     # => 7200
Duration.utcOffset(-5, 0).wholeSeconds    # => -18000
```

_Rendering an instant at another offset_

```kex
moment.at(Duration.utcOffset(-5, 0)).iso
```
