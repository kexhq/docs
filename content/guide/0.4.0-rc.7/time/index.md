---
id: "guide-0-4-0-rc-7-time"
title: "Time and units"
description: "Measure elapsed time, step through the calendar, and keep dates, times, instants and physical units apart."
path: "/guide/0.4.0-rc.7/time/"
draft: false
template: "page"
---
"How long does it take?", "What day is it?" and "When is one month from now?" sound like the same kind of question, but they are not. The first one asks about elapsed time, the second about a calendar, and the third about both. Many date bugs come from mixing these up, so Kex gives each of them its own type.

Our running example is a small orchard: the apples are harvested, they rest in the cold store for a while, and then they get baked into strudel just in time for a New Year's Eve party.

## Spans of time

The simplest thing to describe is an amount of elapsed time. Write a number, a dot and a unit:

```kex filename="spans.kex"
main do
  IO.printLine(5.second)
  IO.printLine(90.minute)
  IO.printLine(2.5.hour)
  IO.printLine(500.millisecond)
  IO.printLine(2.week)
end
```

```output filename="OUTPUT"
5.0 s
90.0 min
2.5 h
500.0 ms
2.0 wk
```

These look like special syntax, but they are ordinary functions on numbers, called through [UFCS](../functions/#uniform-function-call-syntax-and-chaining): `5.second` is the same as `second(5)`. Both integers and floats have them, so `2.5.hour` is just as valid as `2.hour`.

The available units are:

| Spelling | Unit | Shown as |
| --- | --- | --- |
| `n.nanosecond` | nanoseconds | `ns` |
| `n.microsecond` | microseconds | `μs` |
| `n.millisecond` | milliseconds | `ms` |
| `n.second` | seconds | `s` |
| `n.minute` | minutes | `min` |
| `n.hour` | hours | `h` |
| `n.day` | days of exactly 24 hours | `d` |
| `n.week` | weeks of exactly 7 days | `wk` |

The unit names are always singular, even for `5.second`. Coming from Ruby on Rails, you might try `5.seconds` or a shorter `5.sec`. Neither of them compiles:

```kex filename="plural.kex"
main do
  let a = 5.seconds # ERROR: `seconds` expects argument 1 to be Measure<Quantity.Time>, but got Integer
  let b = 5.sec     # ERROR: undefined function `sec` for `Integer`
end
```

`sec` doesn't exist at all. `seconds` does, but it goes the other way: it turns a span back into a `Float`, which is why the compiler complains that it got an `Integer`.

### Calculating with spans

Each of these values is a `Duration`. A duration remembers the unit it was written in, but underneath it counts whole nanoseconds, so you can freely mix units and nothing gets lost to rounding:

```kex filename="durations.kex"
main do
  let rest = 1.hour + 30.minute

  IO.printLine(rest)
  IO.printLine(30.minute + 1.hour)
  IO.printLine(rest * 2)
  IO.printLine(rest > 1.hour)
  IO.printLine(rest >= 2.hour)
end
```

```output filename="OUTPUT"
1.5 h
90.0 min
3.0 h
true
false
```

The result of `+` is shown in the unit of its left side: `1.hour + 30.minute` is `1.5 h`, while `30.minute + 1.hour` is `90.0 min`. They are the same amount of time, written differently.

Durations compare with the usual `<`, `>`, `<=` and `>=`. Multiply one by a plain number on either side (`rest * 2` or `2 * rest`), or divide it by one: `rest / 2`.

To get a number back out of a duration, ask for it in the unit you need:

```kex filename="read_back.kex"
main do
  let rest = 90.minute

  IO.printLine(rest.seconds)          # Float, with fractions
  IO.printLine(rest.wholeMinutes)     # Integer
  IO.printLine(rest.wholeHours)       # truncated: 1.5 hours is 1 whole hour
  IO.printLine(rest.convertTo(TimeUnit.Hour))  # the same span, shown in hours
  IO.printLine(7200.second.scaled)    # the largest unit that still fits
  IO.printLine(rest.iso)
end
```

```output filename="OUTPUT"
5400.0
90
1
1.5 h
2.0 h
PT1H30M
```

The units themselves live in the `TimeUnit` module, and they are always written with that name in front: `TimeUnit.Hour`, never a bare `Hour`. That way they never get mixed up with an `Hour` of your own.

`iso` writes the [ISO 8601 duration](https://en.wikipedia.org/wiki/ISO_8601#Durations) form, which is what most protocols and APIs expect.

> [!TIP]
> **Pass `Duration` values instead of bare numbers.** A function taking `timeout: Integer` makes every caller guess whether it means seconds or milliseconds. `timeout: Duration` lets the caller write `500.millisecond` or `2.second`, and the function reads back whichever unit it needs.

### Durations are measures

A `Duration` is really a `Measure<Quantity.Time>`: a number with a unit of time. Measures exist for other kinds of quantities too, like lengths or data sizes (shown at the [end of this chapter](#other-units)). The kind is part of the type, so adding a distance to a time is a compile error, not a silently wrong number:

```kex filename="mixed_units.kex"
using Units.SI

main do
  let nonsense = 1.hour + 1.meter
  # ERROR: `+` expects argument 2 to be Measure<A>, but got Measure<Quantity.Length>
end
```

## Calendar dates

A `Date` is a day on the calendar: a year, a month and a day, without a time or a time zone. `Date.of` builds one, but not every combination of numbers is a real date, so it returns a [`Result`](../types/result/):

```kex filename="harvest.kex"
main do
  let harvest = Date.of(2026, 9, 27).try

  IO.printLine(harvest)
  IO.printLine(harvest.weekday)
  IO.printLine(harvest.weekday == Date.Weekday.Sunday)
  IO.printLine(harvest.dayOfYear)
  IO.inspect(Date.of(2026, 2, 30))
end
```

```output filename="OUTPUT"
2026-09-27
Sunday
true
270
Error(InvalidDate(2026, 2, 30)) : Result<?, TimeError>
```

Dates print in the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) form, year first, which also sorts correctly as text. There is no February 30th, so `Date.of` returns an `Error` for that one.

`weekday` returns the `Weekday` sum type you met in the [Types chapter](../types/#sum-types). The standard library's version lives in the `Date` module. Like `TimeUnit`, its days are written with the type name in front, so Sunday is `Date.Weekday.Sunday`, and a bare `Sunday` won't compile.

You can move a date by a number of days or weeks, or ask how far apart two dates are:

```kex filename="dates.kex"
main do
  let harvest = Date.of(2026, 9, 27).try
  let party = Date.parse("2026-12-31").try

  IO.printLine(harvest + 10.day)
  IO.printLine(harvest - 1.week)
  IO.printLine(harvest.addDays(100))
  IO.printLine(harvest.daysUntil(party))
  IO.printLine(harvest.until(party))
  IO.printLine(harvest.before?(party))
  IO.printLine(harvest.endOfMonth)
  IO.printLine(harvest.startOfWeek)  # the Monday of its week
end
```

```output filename="OUTPUT"
2026-10-07
2026-09-20
2027-01-05
95
95.0 d
true
2026-09-30
2026-09-21
```

`daysUntil` returns a plain `Integer`, while `until` returns a `Duration`, so you can keep calculating with it. Both are negative when the other date is earlier.

Dates compare with `<`, `>` and the rest, just like numbers. Subtracting one date from another gives the `Duration` between them, and `min`, `max` and `sort` work on lists of dates:

```kex filename="compare_dates.kex"
main do
  let harvest = Date.of(2026, 9, 27).try
  let party = Date.of(2026, 12, 31).try

  IO.printLine(harvest < party)
  IO.printLine(party - harvest)
  IO.printLine([party, harvest].min)
  IO.printLine(harvest.compare(party))
end
```

```output filename="OUTPUT"
true
95.0 d
2026-09-27
Less
```

`party - harvest` is the same as `harvest.until(party)`. `compare` returns an `Ordering`, which is handy when you sort by something more complicated. If you prefer words, `harvest.before?(party)` reads well too.

> [!CAUTION]
> Adding a `Duration` to a `Date` only moves it by whole days, since a `Date` has no time to put the rest into. `harvest + 36.hour` is one day later, not one and a half.

## Calendar spans

Now for the tricky part. The apples have to rest in the cold store for three months. How many days is that? It depends on which months: a month is 28, 29, 30 or 31 days long. That's why `.month` and `.year` do not give a `Duration` at all, but a `Period`, which only the calendar can turn into days:

```kex filename="period.kex"
main do
  let harvest = Date.of(2026, 9, 27).try

  IO.printLine(3.month)
  IO.printLine(harvest + 3.month)
  IO.printLine(Date.of(2026, 1, 31).try + 1.month)
  IO.printLine(Date.of(2026, 1, 31).try + 30.day)
  IO.printLine(Date.of(2024, 2, 29).try + 1.year)
end
```

```output filename="OUTPUT"
P3M
2026-12-27
2026-02-28
2026-03-02
2025-02-28
```

Adding a month keeps the day of the month where it can. January 31st plus one month would be February 31st, which doesn't exist, so the day is clamped to the last day of February. Adding `30.day` instead counts exact days and lands in March. Leap days get the same treatment when adding years.

Which one to use depends on the question you are asking:

| Spelling | Type | Length |
| --- | --- | --- |
| `n.second` ... `n.week` | `Duration` | Always the same number of seconds |
| `n.month`, `n.year` | `Period` | Decided by the calendar it is added to |
| `Period.days(n)`, `Period.weeks(n)` | `Period` | Calendar days |
| `Period.of(years, months, days)` | `Period` | All three at once |

Periods can be added to each other, but not to durations, since the result would have no meaningful length:

```kex filename="period_mix.kex"
main do
  let tooLong = 1.hour + 1.month
  # ERROR: `+` expects argument 2 to be Measure<A>, but got Period.Period
end
```

```kex filename="period_sum.kex"
main do
  IO.printLine(1.year + 2.month + Period.days(3))
  IO.printLine(14.month.normalized)
end
```

```output filename="OUTPUT"
P1Y2M3D
P1Y2M
```

> [!TIP]
> **Use a `Period` for things people put in a calendar, and a `Duration` for things a stopwatch measures.** A monthly subscription renews after `1.month`. A session that times out after an hour of inactivity uses `1.hour`.

## Times of day

A `Time` is what a wall clock shows: hours, minutes, seconds and nanoseconds, without a date. The orchard shop is open from nine to half past five:

```kex filename="opening_hours.kex"
main do
  let opening = Time.of(9, 0, 0).try
  let closing = Time.parse("17:30").try

  IO.printLine(opening)
  IO.printLine(closing)
  IO.printLine(opening.until(closing).scaled)
  IO.printLine(opening.until(closing).wholeMinutes)
  IO.printLine(closing + 8.hour)
  IO.printLine(opening.before?(closing))
  IO.inspect(Time.of(25, 0, 0))
end
```

```output filename="OUTPUT"
09:00:00
17:30:00
8.5 h
510
01:30:00
true
Error(InvalidTime(25, 0, 0)) : Result<?, TimeError>
```

Since a `Time` has no date, arithmetic wraps around midnight: eight hours after closing is half past one at night, and there is no "next day" to report. If the day rolling over matters, you need a `DateTime`.

## Instants

A `DateTime` names one exact moment. It combines a `Date`, a `Time` and an offset from [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time). The party starts at ten in the evening, Budapest time (UTC+1 in winter):

```kex filename="party.kex"
main do
  let party = DateTime.parse("2026-12-31T22:00:00+01:00").try

  IO.printLine(party)
  IO.printLine(party.date)
  IO.printLine(party.time)
  IO.printLine(party.utc)
  IO.printLine(party.at(Duration.utcOffset(-5, 0)))
  IO.printLine(party + 3.hour)
end
```

```output filename="OUTPUT"
2026-12-31T22:00:00+01:00
2026-12-31
22:00:00
2026-12-31T21:00:00Z
2026-12-31T16:00:00-05:00
2027-01-01T01:00:00+01:00
```

`utc` and `at` don't change the moment, only the clock it is shown on: when the party starts in Budapest, it is 9 PM in London and 4 PM in New York. Unlike `Time`, adding three hours to a `DateTime` rolls over into the next year.

You can also build an instant from its parts, and measure the time between two of them:

```kex filename="countdown.kex"
main do
  let party = DateTime.parse("2026-12-31T22:00:00+01:00").try
  let midnight = Date.of(2027, 1, 1).try.at(Time.midnight, Duration.utcOffset(1, 0))

  IO.printLine(midnight)
  IO.printLine(party.until(midnight).scaled)
  IO.printLine(party.until(midnight).wholeMinutes)
end
```

```output filename="OUTPUT"
2027-01-01T00:00:00+01:00
2.0 h
120
```

Two hours of strudel before the fireworks. Sounds like a plan.

### Comparing instants

The same moment can be written with different offsets. `==`, `<`, `>`, `before?` and `after?` all compare the moments, not the way they are written:

```kex filename="same_instant.kex"
main do
  let budapest = DateTime.parse("2026-12-31T22:00:00+01:00").try
  let london = DateTime.parse("2026-12-31T21:00:00Z").try

  IO.printLine(budapest == london)
  IO.printLine(budapest.compare(london))
  IO.printLine(budapest.offset == london.offset)
  IO.printLine(budapest.epochSeconds)
end
```

```output filename="OUTPUT"
true
Equal
false
1798750800
```

When it's ten in Budapest, it's nine in London, so the two are equal. If you need to know whether they are also written the same way, compare their `offset` too. `epochSeconds` counts the seconds since the [Unix epoch](https://en.wikipedia.org/wiki/Unix_time), January 1st 1970 at UTC, so it is the same number for both.

### Time zones

An offset like `+01:00` is not a time zone. Budapest is `+01:00` in winter and `+02:00` in summer, and a `DateTime` only remembers the offset it was given. To find the right offset for a date, ask the zone itself. `TimeZone.named` looks one up by its name in the [tz database](https://en.wikipedia.org/wiki/Tz_database), which is a region and a city:

```kex filename="zones.kex"
using TimeZone

main do
  let budapest = TimeZone.named("Europe/Budapest").try
  let newYork = TimeZone.named("America/New_York").try
  let evening = Time.of(22, 0, 0).try

  let winterParty = budapest.dateTime(Date.of(2026, 12, 31).try, evening)
  let summerParty = budapest.dateTime(Date.of(2026, 7, 1).try, evening)

  IO.printLine(winterParty)
  IO.printLine(summerParty)
  IO.printLine(winterParty.at(newYork))
  IO.inspect(TimeZone.named("Budapest"))
end
```

```output filename="OUTPUT"
2026-12-31T22:00:00+01:00
2026-07-01T22:00:00+02:00
2026-12-31T16:00:00-05:00
Error(UnknownZone("Budapest")) : Result<?, TimeError>
```

`dateTime` turns a local date and time into a moment, with the offset the zone has on that day. `at` goes the other way: it shows a moment on that zone's clocks. The zones aren't in the prelude, and passing one to `at` needs the `using TimeZone` at the top.

> [!CAUTION]
> **Don't use today's offset to calculate a local time months from now.** The clocks may change in between. Keep the zone's name, and let `dateTime` find the offset for the day you need.

## Formatting and parsing

`iso` and printing always use the ISO 8601 forms. For people you usually want something friendlier. `Date.format` takes a [CLDR](https://en.wikipedia.org/wiki/Common_Locale_Data_Repository)-style pattern, where letters stand for fields:

| Pattern | Meaning | Example |
| --- | --- | --- |
| `yyyy`, `yy` | Year | `2026`, `26` |
| `M`, `MM` | Month number | `9`, `09` |
| `MMM`, `MMMM` | Month name | `Sep`, `September` |
| `d`, `dd` | Day of the month | `7`, `07` |
| `EEE`, `EEEE` | Weekday name | `Sun`, `Sunday` |
| `H`, `HH` | Hour (0-23) | `9`, `09` |
| `h`, `hh`, `a` | Hour (1-12) and AM/PM | `5`, `05`, `PM` |
| `mm`, `ss` | Minutes, seconds | `30`, `00` |
| `XXX` | Offset | `+01:00` or `Z` |
| `'text'` | Literal text | |

The same formats work on `Date`, `Time` and `DateTime`, through `to(String, ...)`. Month and weekday names in other languages come from a `Culture`, which needs `using Culture`:

```kex filename="date_formats.kex"
using Culture

main do
  let harvest = Date.of(2026, 9, 27).try
  let closing = Time.of(17, 30, 0).try
  let hungarian = Culture.of("HU_HU").or(Culture.DEFAULT)

  IO.printLine(harvest.to(String, Date.format`EEEE, d MMMM yyyy`))
  IO.printLine(harvest.to(String, Date.format`d MMMM yyyy`, culture: hungarian))
  IO.printLine(harvest.to(String, culture: hungarian))
  IO.printLine(closing.to(String, Date.format`h:mm a`))
end
```

```output filename="OUTPUT"
Sunday, 27 September 2026
27 szeptember 2026
2026.09.27
5:30 PM
```

Names are English unless you pass a `culture:`. Given only a culture, `to(String, culture:)` writes the date the way that culture usually does, which is year first with dots in Hungary.

`` Date.format`...` `` is a [tagged literal](../strings/#tagged-literals), so the pattern is checked while compiling. Letters outside quotes are fields, so forgetting to quote a word is caught:

```kex filename="bad_date_format.kex"
main do
  let harvest = Date.of(2026, 9, 27).try
  IO.printLine(harvest.to(String, Date.format`yyyy-MM-dd at HH`))
  # ERROR: `t` is not a date or time field; quote literal text, as in `'at'`
end
```

Going the other way, `Date.parse`, `Time.parse` and `DateTime.parse` read ISO 8601 text and return a `Result`. Every error has a `message`, which turns it into a sentence for the user:

```kex filename="parse_dates.kex"
describeDate : String -> String
let describeDate(text) do
  match Date.parse(text) do
    Ok(d)    => "${d} is a ${d.weekday.name}"
    Error(e) => "can't read ${text}: ${e.message}"
  end
end

main do
  IO.printLine(describeDate("2026-09-27"))
  IO.printLine(describeDate("2026-02-30"))
  IO.printLine(describeDate("27/09/2026"))
end
```

```output filename="OUTPUT"
2026-09-27 is a Sunday
can't read 2026-02-30: not a calendar date: 2026-2-30
can't read 27/09/2026: cannot parse as a date/time: 27/09/2026
```

## Reading the clock

Everything so far was pure: the same input always gave the same date. Asking what time it is *now* is different, since the answer changes every time you ask. Reading the clock is a side effect, so the functions doing it are `foul`, and a pure function can't call them. This example won't compile:

```kex filename="days_left.kex"
using Date

let daysLeft(deadline: Date) -> Integer = Date.today.daysUntil(deadline)
# ERROR: cannot call foul function 'Date.today' from pure context
```

> [!NOTE]
> This is the first time we write `Date` as a type. Calls like `Date.of` and `Date.today` work anywhere, but the type itself lives inside the `Date` module, so its full name is `Date.Date`, and writing just `Date` gets you "undefined constructor or type: `Date`". Just like with [`Regex`](../strings/#regular-expressions), a `using Date` at the top of the file fixes that, and the weekdays become `Weekday.Sunday` as well.

You could make `daysLeft` `foul` as well, but there is a better fix: let the caller read the clock and pass the date in. The function stays pure and easy to test with any date you like:

```kex filename="days_left.kex"
using Date

daysLeft : Date -> Date -> Integer
let daysLeft(today, deadline) = today.daysUntil(deadline)

main do
  let party = Date.of(2026, 12, 31).try

  IO.printLine(daysLeft(Date.of(2026, 9, 27).try, party))
  IO.printLine("${daysLeft(Date.today, party)} days left")  # depends on when you run it :)
end
```

```output filename="EXAMPLE OUTPUT"
95
34 days left
```

The clock functions are:

| Spelling | Returns |
| --- | --- |
| `Date.today` | Today's `Date` in this machine's time zone |
| `Date.utcToday` | Today's `Date` at UTC |
| `Time.now`, `Time.utcNow` | The current `Time` of day |
| `DateTime.now` | The current instant, at this machine's offset |
| `DateTime.utcNow` | The current instant, at UTC |

To measure how long something takes, read the clock twice and subtract. `Task.sleep` waits for a `Duration`:

```kex filename="stopwatch.kex"
main do
  let start = DateTime.utcNow
  Task.sleep(200.millisecond)
  let elapsed = DateTime.utcNow - start

  IO.printLine(elapsed.wholeMilliseconds >= 200)
  IO.printLine(elapsed < 1.second)
end
```

```output filename="OUTPUT"
true
true
```

## Other units

Time is not the only thing with units. The `Units.SI` module adds the [SI units](https://en.wikipedia.org/wiki/International_System_of_Units) and `Units.Data` adds data sizes. They are not loaded by default, and unit functions like `100.meter` only work after a `using`. Every value is a `Measure`, so everything you saw with durations works the same way:

```kex filename="speed.kex"
using Units.SI

main do
  let sprint = 100.meter
  let time = 9.58.second
  let speed = sprint / time

  IO.printLine(speed)
  IO.printLine(speed.to(String, format: Number.format`#.00`))
  IO.printLine((36.kilometer / 1.hour).to(String, in: Meter / TimeUnit.Second).or(""))
  IO.printLine(1.kilometer + 300.meter)
  IO.printLine(5000.meter.to(String, in: kilo(Meter)).or(""))
  IO.printLine(0.7.liter)
end
```

```output filename="OUTPUT"
10.438413361169102 m/s
10.44 m/s
10.0 m/s
1.3 km
5.0 km
0.7 L
```

Dividing a length by a time gives a speed. Kex keeps track of the dimensions for you, and `in:` picks the unit to show the result in. Units combine just like the measures do: `Meter / TimeUnit.Second` is meters per second, and `kilo(Meter)` is the kilometer (`mega`, `milli` and the other prefixes work the same way). Asking for a length in watts doesn't compile.

`format:` controls the digits. It's the same `Number.format` you saw in the [Strings chapter](../strings/#formatting-output).

Data sizes come in two families: `KB` is 1000 bytes, while `KiB` is 1024. Both count bytes underneath, so they convert freely:

```kex filename="data_sizes.kex"
using Units.Data

main do
  IO.printLine(1500.megabyte)
  IO.printLine(1500000000.byte.to(String, in: GB).or(""))
  IO.printLine(1.gibibyte.convertTo(MiB))
  IO.printLine("crème".byteSize.byte)
end
```

```output filename="OUTPUT"
1500.0 MB
1.5 GB
1024.0 MiB
6.0 B
```

File and network APIs report sizes as plain `Integer` byte counts. Wrapping them with `.byte` makes them easy to convert and display.

Continue with [Files and structured data](../io/).
