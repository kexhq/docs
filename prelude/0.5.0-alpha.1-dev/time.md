---
package: prelude
version: "0.5.0-alpha.1-dev"
source: time.kex
title: Time
entities:
  - { kind: module, name: "Time" }
---

# Time

## module `Time`

### `of`

```kex
of(hour: Integer, minute: Integer, second: Integer, nanosecond: Integer) -> Result<Time, TimeError>
```

Builds a time of day, checking every field.

A second of 60 is rejected, since leap seconds are not modeled.

**Parameters**

  - `hour` — the hour, 0 through 23
  - `minute` — the minute, 0 through 59
  - `second` — the second, 0 through 59
  - `nanosecond` — the fraction of a second, 0 through 999999999; 0 if omitted

**Returns**: the time, or an `InvalidTime` error

**Examples**

```kex
Time.of(14, 3, 0).map { |t| t.iso }   # => Ok("14:03:00")
Time.of(25, 0, 0)                     # => Error(InvalidTime(25, 0, 0))
```

_With a fraction of a second_

```kex
Time.of(14, 3, 0, 123456789).map { |t| t.iso }
# => Ok("14:03:00.123456789")
```

### `midnight`

```kex
midnight -> Time
```

Returns midnight, 00:00:00.

**Returns**: 00:00:00

**Examples**

```kex
Time.midnight().iso                   # => "00:00:00"
(Time.midnight() - 1.second).iso     # => "23:59:59"
```

### `fromSecondsSinceMidnight`

```kex
fromSecondsSinceMidnight(count: Integer, nanosecond: Integer) -> Time
```

The one-argument form is declared first: the interpreter resolves an overloaded module function to its last definition regardless of arity, so a delegating overload placed second would call itself.

Builds a time of day from a number of seconds since midnight.

The count wraps around the day, so 86400 is midnight again and -1 is 23:59:59. Unlike `Time.of`, it cannot fail.

**Parameters**

  - `count` — seconds since midnight
  - `nanosecond` — the fraction of a second; 0 if omitted. Whole seconds in it carry into `count`.

**Returns**: the time of day

**Examples**

```kex
Time.fromSecondsSinceMidnight(50580).iso   # => "14:03:00"
Time.fromSecondsSinceMidnight(86400).iso   # => "00:00:00"
Time.fromSecondsSinceMidnight(-1).iso      # => "23:59:59"
```

### `parse`

```kex
parse(text: String) -> Result<Time, TimeError>
```

Parses an ISO 8601 time of day: `14:03`, `14:03:00` or `14:03:00.123456789`.

Each field must have two digits. Anything else is an `InvalidFormat` error, and an out-of-range field is `InvalidTime`.

**Parameters**

  - `text` — the text to parse

**Returns**: the time, or why it could not be read

**Examples**

```kex
Time.parse("14:03").map { |t| t.iso }   # => Ok("14:03:00")
Time.parse("xx")                        # => Error(InvalidFormat("xx"))
```

### `now` (foul)

```kex
now -> Time
```

Returns the current time of day in this machine's zone.

It reads `Time.Clock`, so a test can fix it by replacing that capability.

**Returns**: the current time of day

**Examples**

```kex
Time.now().iso   # such as "14:03:00"
```

### `utcNow` (foul)

```kex
utcNow -> Time
```

Returns the current time of day in UTC.

**Returns**: the current UTC time of day

**Examples**

```kex
Time.utcNow().iso   # such as "12:03:00"
```

### `monotonicNanos` (foul)

```kex
monotonicNanos -> Integer
```

Returns a reading of a clock that only moves forward, in nanoseconds.

Use it to measure how long something took. A single reading means nothing: it is not counted from the epoch, and it differs between runs. Only the difference between two readings taken in the same run is meaningful. Unlike `Time.now`, it does not jump when the system time is changed or corrected.

It does not read `Time.Clock`, so replacing that capability, as `Mock.Clock` does, freezes the time of day but not intervals.

**Returns**: the reading, in nanoseconds

**Examples**

_Timing a piece of work_

```kex
let started = Time.monotonicNanos()
runTheThing()
let elapsedMs = (Time.monotonicNanos() - started) / 1000000
```

## type `TimeError`

Calendar dates, times of day, and instants.

There are three calendar types, each a plain record:

```kex
Date      a calendar day, with no time or zone      (2026-07-30)
Time      a time of day, with no date or zone       (14:03:00)
DateTime  both, plus a fixed offset from UTC        (2026-07-30T14:03:00+02:00)
```

and two kinds of span:

```kex
Duration  a fixed amount of elapsed time            (36.hour, 10.day)
Period    a calendar step, sized by the calendar    (1.month, 2.year)
```

`36.hour` is always 129600 seconds, while `1.month` is as long as the month it lands in. So +date + 1.month+ takes January 31st to the last day of February, and +date + 30.day+ counts thirty days.

```kex
let due = Date.of(2026, 7, 30).try
due.weekday.name            # => "Thursday"
(due + 10.day).iso          # => "2026-08-09"
(due + 1.month).iso         # => "2026-08-30"
Time.now().iso              # the current time, such as "14:03:00"
```

Everything that reads the clock goes through the `Time.Clock` capability, so a test can fix the time with `with Time.Clock = Mock.Clock { at: ... }`.

A DateTime carries a fixed offset: UTC, an explicit one such as `02:00`, or the offset this machine's zone has at a given instant. Named IANA zones, with their daylight-saving rules past and future, are +TimeZone+s (time_zone.kex): `TimeZone.named("Europe/Budapest")` says the offset at any instant, and `dateTime.at(zone)` moves a DateTime to it. Their data is bundled (time_zone_data.kex), so every backend and machine agrees.

`Date` and `Weekday` are in date.kex, `DateTime` in date_time.kex, `Period` in period.kex, `Duration`'s functions in duration.kex and pattern formatting in date_format.kex. This file has `Time` and `TimeError`; the clock, `Time.Clock`, is in time/clock.kex.

The error for a date or time field out of range, or for text that is not a date or time, or for a time zone name the bundled tzdata does not have.

**Variants**

  - `InvalidDate(Integer, Integer, Integer)`
  - `InvalidTime(Integer, Integer, Integer)`
  - `InvalidFormat(String)`
  - `UnknownZone(String)`

Implements [`Showable`](showable.md#trait-showable), [`Errorable`](errorable.md#trait-errorable-errorable).

### Functions

#### `message` (from Errorable)

```kex
message -> String
```

Returns the error as a sentence for a person to read. It is the `Errorable` message (`using Errorable`).

**Returns**: the message

**Examples**

```kex
InvalidDate(2026, 13, 1).message   # => "not a calendar date: 2026-13-1"
```

_Reporting a rejected date_

```kex
match Date.parse(input) do
  Ok(date) => IO.printLine(date.iso)
  Error(e) => IO.printError(e.message)
end
```

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the error as its `message`, so `"${e}"` reads as a sentence.

**Returns**: the message

**Examples**

```kex
"${InvalidDate(2026, 13, 1)}"   # => "not a calendar date: 2026-13-1"
```

### From [`Showable`](showable.md#trait-showable)

  - [`to`](showable.md#showable-to) — 

## record `Time`

A time of day, with no date and no zone.

```kex
let t = Time.of(14, 3, 0).try
t.iso                  # => "14:03:00"
(t + 2.hour).iso       # => "16:03:00"
```

Arithmetic wraps around midnight, since there is no date to carry into. Use `DateTime` when crossing into the next day matters.

**Fields**

  - `hour` : [Integer](integer.md#make-integer)
  - `minute` : [Integer](integer.md#make-integer)
  - `second` : [Integer](integer.md#make-integer)
  - `nanosecond` : [Integer](integer.md#make-integer)

Implements [`Inspectable`](showable.md#trait-inspectable), [`Showable`](showable.md#trait-showable), [`Comparable`](comparable.md#trait-comparable).

### Functions

#### `inspectValue` (from Inspectable)

```kex
inspectValue(colors: Bool) -> String
```

Renders the time structurally, for debugging output.

**Parameters**

  - `colors` — whether to include ANSI color escapes

**Returns**: the rendered time

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the time in ISO 8601 form, which is what interpolation and `IO.printLine` show.

**Returns**: the ISO 8601 time

**Examples**

```kex
"starts at ${Time.of(14, 3, 0).try}"   # => "starts at 14:03:00"
```

#### `secondsSinceMidnight`

```kex
secondsSinceMidnight -> Integer
```

Returns the number of whole seconds from midnight to this time of day.

**Returns**: seconds since midnight

**Examples**

```kex
Time.of(14, 3, 0).try.secondsSinceMidnight   # => 50580
```

#### `before?`

```kex
before?(other: Time) -> Bool
```

Returns `true` when this time of day is earlier than `other`.

**Parameters**

  - `other` — the time to compare against

**Returns**: `true` when this time comes first

**Examples**

```kex
Time.of(14, 3, 0).try.before?(Time.of(15, 0, 0).try)   # => true
```

#### `after?`

```kex
after?(other: Time) -> Bool
```

Returns `true` when this time of day is later than `other`.

**Parameters**

  - `other` — the time to compare against

**Returns**: `true` when this time comes after `other`

**Examples**

```kex
Time.of(15, 0, 0).try.after?(Time.of(14, 3, 0).try)   # => true
```

#### `+`

```kex
+(span: Duration) -> Time
```

Returns the time of day `span` later, wrapping around midnight.

A `Time` has no date to carry into, so 23:00 plus 2 hours is 01:00. Use `DateTime` to see the day change. Fractions of a second carry into the seconds.

**Parameters**

  - `span` — the span to add

**Returns**: the later time of day

**Examples**

```kex
(Time.of(14, 3, 0).try + 2.hour).iso            # => "16:03:00"
(Time.of(23, 0, 0).try + 2.hour).iso            # => "01:00:00"
(Time.of(14, 3, 0).try + 500.millisecond).iso   # => "14:03:00.500"
```

#### `-`

```kex
-(span: Duration) -> Time
```

Returns the time of day `span` earlier, wrapping around midnight.

**Parameters**

  - `span` — the elapsed span to subtract

**Returns**: the earlier time of day

**Examples**

```kex
(Time.midnight() - 1.second).iso   # => "23:59:59"
```

#### `addSeconds`

```kex
addSeconds(count: Integer) -> Time
```

Returns the time of day `count` seconds later, wrapping around midnight.

**Parameters**

  - `count` — how many seconds to add

**Returns**: the shifted time of day

**Examples**

```kex
Time.of(14, 3, 0).try.addSeconds(60).iso   # => "14:04:00"
```

#### `addMinutes`

```kex
addMinutes(count: Integer) -> Time
```

Returns the time of day `count` minutes later, wrapping around midnight.

**Parameters**

  - `count` — how many minutes to add

**Returns**: the shifted time of day

**Examples**

```kex
Time.of(14, 3, 0).try.addMinutes(30).iso   # => "14:33:00"
```

#### `addHours`

```kex
addHours(count: Integer) -> Time
```

Returns the time of day `count` hours later, wrapping around midnight.

**Parameters**

  - `count` — how many hours to add

**Returns**: the shifted time of day

**Examples**

```kex
Time.of(23, 0, 0).try.addHours(2).iso   # => "01:00:00"
```

#### `until`

```kex
until(other: Time) -> Duration
```

Returns the time from this time of day to `other` on the same day.

It is negative when `other` is earlier, and keeps fractions of a second.

**Parameters**

  - `other` — the time to measure to

**Returns**: the span between them

**Examples**

```kex
Time.of(14, 3, 0).try.until(Time.of(15, 3, 0).try).wholeMinutes   # => 60
```

#### `iso`

```kex
iso -> String
```

Returns the time of day as ISO 8601 text, with a fraction of a second only when it is not zero.

**Returns**: the ISO 8601 time

**Examples**

```kex
Time.of(14, 3, 0).try.iso              # => "14:03:00"
Time.of(14, 3, 0, 123456789).try.iso   # => "14:03:00.123456789"
```

#### `compare` (from Comparable)

```kex
compare(other: Time) -> Ordering
```

Compares this time of day with `other`, nanoseconds included.

**Parameters**

  - `other` — the time to compare against

**Returns**: `Less`, `Equal` or `Greater`

**Examples**

```kex
Time.of(14, 3, 0).try.compare(Time.of(15, 0, 0).try)   # => Less
```

#### `to`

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

  - [Culture](culture.md#make-time): [`to`](culture.md#time-to)
