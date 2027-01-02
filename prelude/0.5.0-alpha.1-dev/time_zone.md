---
package: prelude
version: "0.5.0-alpha.1-dev"
source: time_zone.kex
title: TimeZone
entities:
  - { kind: module, name: "TimeZone" }
---

# TimeZone

## module `TimeZone`

### `UTC` (constant)

Coordinated Universal Time: offset 0, no daylight-saving time.



### `named`

```kex
named(name: String) -> Result<TimeZone, TimeError>
```

Returns the zone tzdata names `name`, or a link to one, such as `"Europe/Budapest"` or `"US/Eastern"`.

A link keeps its own name: `TimeZone.named("US/Eastern").try.name` is `"US/Eastern"`, with `America/New_York`'s rules.

**Parameters**

  - `name` — a tzdata zone name, matched exactly

**Returns**: the zone, or `UnknownZone`

**Examples**

```kex
TimeZone.named("Asia/Tokyo").try.name   # => "Asia/Tokyo"
TimeZone.named("Mars/Olympus")          # => Error(UnknownZone("Mars/Olympus"))
```

### `names` (constant)

```kex
names : [String]
```

Returns every name `TimeZone.named` takes, zones and links, sorted.

**Examples**

```kex
TimeZone.names.contains?("Europe/Budapest")   # => true
```



### `version` (constant)

```kex
version : String
```

Returns the tzdata release the zones come from, such as `"2026f"`.



## record `ZoneType`

Named IANA time zones: the offset from UTC that `Europe/Budapest` or `America/New_York` has at any instant, daylight-saving time included.

```kex
let zone = TimeZone.named("Europe/Budapest").try
let instant = DateTime.parse("2026-07-30T12:00:00Z").try
zone.offsetAt(instant)          # => 2.hour (CEST)
instant.at(zone).iso            # => "2026-07-30T14:00:00+02:00"
zone.abbreviationAt(instant)    # => "CEST"
```

The rules are the IANA tzdata release bundled with Kex, `TimeZone.version`, not the machine's own zoneinfo: every backend and every machine answers the same for the same instant. A zone's past changes are kept as they happened, and the years after the last one follow the yearly rule tzdata gives for them.

Going the other way, from a local date and time to an instant, a zone can skip a local time (clocks going forward) or show one twice (clocks going back). `dateTime` answers both: a skipped time is moved forward by the length of the gap, and a repeated one is the earlier of the two instants.

One of the offsets a zone keeps: seconds east of UTC, whether it is daylight-saving time, and the abbreviation its clocks show then.

**Fields**

  - `offset` : [Integer](integer.md#make-integer)
  - `daylightSaving` : [Bool](bool.md#make-bool)
  - `abbreviation` : [String](string.md#make-string)



## type `RuleDay`

The day a yearly rule changes clocks on: the +n+th day of the year counting 1 to 365 and never February 29th (`NoLeapDay`), the +n+th counting from 0 with it (`YearDay`), or the +week+th `weekday` (0 for Sunday) of a month, 5 for its last (`MonthWeekDay(month, week, weekday)`).

**Variants**

  - `NoLeapDay(Integer)`
  - `YearDay(Integer)`
  - `MonthWeekDay(Integer, Integer, Integer)`



## record `RuleChange`

When a yearly rule changes clocks: its day, and the local time that day in seconds after midnight, which may be negative or past a day.

**Fields**

  - `day` : [RuleDay](#type-timezone-ruleday)
  - `time` : [Integer](integer.md#make-integer)



## record `YearlyRule`

A zone's yearly daylight-saving rule: its standard and daylight offsets, and when daylight-saving time begins and ends.

**Fields**

  - `standard` : [ZoneType](#record-timezone-zonetype)
  - `daylight` : [ZoneType](#record-timezone-zonetype)
  - `begins` : [RuleChange](#record-timezone-rulechange)
  - `ends` : [RuleChange](#record-timezone-rulechange)



## type `LaterRule`

What a zone does after its last recorded change: keep its last offset, keep a fixed one, or follow a yearly rule.

**Variants**

  - `KeepLast`
  - `Fixed(ZoneType)`
  - `Yearly(YearlyRule)`



## record `TimeZone`

A named time zone. `TimeZone.named` makes one from its tzdata name.

Its other fields are the zone's rules as tzdata gives them; read them through `offsetAt` and `abbreviationAt`.

**Fields**

  - `name` : [String](string.md#make-string)
  - `types` : [[ZoneType](#record-timezone-zonetype)]
  - `transitions` : [([Integer](integer.md#make-integer), [Integer](integer.md#make-integer))]
  - `later` : [LaterRule](#type-timezone-laterrule)

### Functions

#### `offsetAt`

```kex
offsetAt(instant: DateTime) -> Duration
```

Returns the zone's offset from UTC at `instant`, east positive.

**Parameters**

  - `instant` — the instant, at any offset

**Returns**: the offset

**Examples**

```kex
let zone = TimeZone.named("America/New_York").try
zone.offsetAt(DateTime.parse("2026-01-15T12:00:00Z").try)   # => -5.hour
zone.offsetAt(DateTime.parse("2026-07-15T12:00:00Z").try)   # => -4.hour
```

#### `abbreviationAt`

```kex
abbreviationAt(instant: DateTime) -> String
```

Returns the abbreviation the zone's clocks show at `instant`, such as `"CET"` or `"CEST"`. Where tzdata has none, it is the offset, such as +"`0530"`.

**Parameters**

  - `instant` — the instant, at any offset

**Returns**: the abbreviation

#### `daylightSaving?`

```kex
daylightSaving?(instant: DateTime) -> Bool
```

Returns whether the zone is on daylight-saving time at `instant`.

**Parameters**

  - `instant` — the instant, at any offset

**Returns**: `true` on daylight-saving time

#### `dateTime`

```kex
dateTime(date: Date, time: Time) -> DateTime
```

Returns the instant the zone's clocks show `date` and `time`, at the zone's offset then.

A time the clocks skip, going forward, is moved forward by the length of the gap. A time they show twice, going back, is the earlier instant.

**Parameters**

  - `date` — the local date
  - `time` — the local time of day

**Returns**: the instant

**Examples**

```kex
let zone = TimeZone.named("Europe/Budapest").try
zone.dateTime(Date.of(2026, 7, 30).try, Time.of(9, 0, 0).try).iso
# => "2026-07-30T09:00:00+02:00"
zone.dateTime(Date.of(2026, 3, 29).try, Time.of(2, 30, 0).try).iso
# => "2026-03-29T03:30:00+02:00", the hour clocks skip
```

#### `showValue`

```kex
showValue -> String
```

Returns the zone's name.

#### `typeAt`

```kex
typeAt(seconds: Integer) -> ZoneType
```

The offset in force `seconds` after the Unix epoch.

## extends `DateTime`

More functions for [`DateTime`](date_time.md#record-datetime-datetime), added by this module.

### `at`

```kex
at(zone: TimeZone) -> DateTime
```

Returns the same instant at `zone`'s offset then.

**Parameters**

  - `zone` — the zone to render in

**Returns**: the same instant, at the zone's offset

**Examples**

```kex
let zone = TimeZone.named("Europe/Budapest").try
DateTime.parse("2026-07-30T12:00:00Z").try.at(zone).iso
# => "2026-07-30T14:00:00+02:00"
```
