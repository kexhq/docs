---
package: prelude
version: "0.5.0-alpha.1-dev"
source: units.kex
title: Quantity
entities:
  - { kind: record, name: "Unit" }
  - { kind: module, name: "Quantity" }
  - { kind: record, name: "Measure" }
  - { kind: make, name: "Measure<D>" }
  - { kind: make, name: "Measure<Quantity.Length>" }
---

# Quantity

Numbers that carry a unit.

`5.second` and `90.minute` are +Measure+s: a number, the unit it was written in, and the same quantity in the base unit of its dimension. Arithmetic and conversion use the base-unit value, so operands can be in different units. The dimension is part of the type, as in `Measure<Quantity.Time>`, so adding a time to a length does not type-check.

```kex
5.second.to(String)                       # => Just("5.0 s")
1.5.hour.to(String)                       # => Just("1.5 h")
(1.hour + 30.minute).to(String)           # => Just("1.5 h")
90.minute.to(String, in: TimeUnit.Hour)   # => Just("1.5 h")
```

The time units, `nanosecond` through `week`, are in the prelude (see duration.kex). Units for other dimensions are in opt-in modules under `Units`, such as `Units.SI` and `Units.Data`, and use the same `Measure`.

A time measure is a `Duration`, the span type that `Time`, `Date` and `DateTime` take: +Date.today() + 3.day+. Its `canonical` value is an exact Integer count of nanoseconds; every other dimension holds a Float.

## record `Unit<D>`

A unit of dimension `D`, one of the `Quantity` types.

What a unit measures is part of its type: `TimeUnit.Hour` is a `Unit<Quantity.Time>`, and with `Units.SI` `Watt` is a `Unit<Quantity.Power>`. Converting a measure to a unit of another dimension, or showing it in one, does not type-check.

A unit of your own is a value of this record:

```kex
let Fortnight: Unit<Quantity.Time> = Unit {
  factor: 1209600000000000.0, dimension: :time, symbol: "fn"
}

6.week.to(String, in: Fortnight)   # => Just("3.0 fn")
```

**Fields**

  - `factor` : [Float](float.md#make-float)
  - `dimension` : [Atom](atom.md#make-atom)
  - `symbol` : [String](string.md#make-string)

### Defined in other modules

  - [Units.SI](units/si.md#make-unit-quantity-mass): [`*`](units/si.md#unit-quantity-mass-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-acceleration): [`*`](units/si.md#unit-quantity-acceleration-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-force): [`*`](units/si.md#unit-quantity-force-op-times), [`/`](units/si.md#unit-quantity-force-op-div)
  - [Units.SI](units/si.md#make-unit-quantity-length): [`*`](units/si.md#unit-quantity-length-op-times), [`/`](units/si.md#unit-quantity-length-op-div)
  - [Units.SI](units/si.md#make-unit-quantity-area): [`*`](units/si.md#unit-quantity-area-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-speed): [`/`](units/si.md#unit-quantity-speed-op-div)
  - [Units.SI](units/si.md#make-unit-quantity-voltage): [`*`](units/si.md#unit-quantity-voltage-op-times), [`/`](units/si.md#unit-quantity-voltage-op-div)
  - [Units.SI](units/si.md#make-unit-quantity-current): [`*`](units/si.md#unit-quantity-current-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-resistance): [`*`](units/si.md#unit-quantity-resistance-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-power): [`*`](units/si.md#unit-quantity-power-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-time): [`*`](units/si.md#unit-quantity-time-op-times)
  - [Units.SI](units/si.md#make-unit-quantity-energy): [`/`](units/si.md#unit-quantity-energy-op-div)

## module `Quantity`

The dimensions a measure can have, as types: the `D` of `Measure<D>`.

Each unit fixes its dimension: `1.second` is a `Measure<Quantity.Time>` and `1.meter` a `Measure<Quantity.Length>`, so adding, comparing or ordering measures of different dimensions is a type error. These types have no values. Unit arithmetic gives a dimension too: `1.watt * 1.hour` is a `Measure<Quantity.Energy>`, from the products `Units.SI` declares, and a product it does not declare is a type error.



## record `Time`

Implements [`Inspectable`](showable.md#trait-inspectable), [`Showable`](showable.md#trait-showable), [`Comparable`](comparable.md#trait-comparable).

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
  - [Time](time.md#make-time): [`inspectValue`](time.md#time-inspectvalue), [`showValue`](time.md#time-showvalue), [`secondsSinceMidnight`](time.md#time-secondssincemidnight), [`before?`](time.md#time-before?), [`after?`](time.md#time-after?), [`+`](time.md#time-op-plus), [`-`](time.md#time-op-minus), [`addSeconds`](time.md#time-addseconds), [`addMinutes`](time.md#time-addminutes), [`addHours`](time.md#time-addhours), [`until`](time.md#time-until), [`iso`](time.md#time-iso), [`compare`](time.md#time-compare), [`to`](time.md#time-to)

## record `Data`



## record `Length`



## record `Mass`



## record `Volume`



## record `Temperature`



## record `Force`



## record `Energy`



## record `Power`



## record `Voltage`



## record `Current`



## record `Resistance`



## record `Charge`



## record `Area`

Dimensions derived from others by the products and quotients in `Units.SI`: length over time is speed, speed over time acceleration, force over length pressure, and length squared area.



## record `Speed`



## record `Acceleration`



## record `Pressure`



## record `Measure<D>`

A quantity with a unit, of dimension `D`, one of the `Quantity` types.

Every unit module uses this record. `canonical` holds the value in the dimension's base unit and `unit` decides how it is shown, which is how +1.hour + 30.minute+ comes out right and still prints in hours.

**Fields**

  - `canonical` : [Number](number.md#make-number)
  - `value` : [Float](float.md#make-float)
  - `unit` : [Unit](#record-unit)<D>

Implements [`Showable`](showable.md#trait-showable), [`Comparable`](comparable.md#trait-comparable).

### Functions

Equality and ordering of measures by quantity: `1.minute == 60.second` and `1.kilometer == 1000.meter`, whatever units each was written in.

Comparing measures of different dimensions, as in `1.second < 1.meter`, is a type error.

#### `factor`

```kex
factor -> Float
```

Returns the conversion factor of the measure's unit to its base unit.

**Returns**: the conversion factor

**Examples**

```kex
5.minute.factor   # => 60.0
```

#### `kind`

```kex
kind -> Atom
```

Returns the dimension of the measure, as an atom.

**Returns**: the dimension tag

**Examples**

```kex
5.second.kind   # => :time
```

#### `symbol`

```kex
symbol -> String
```

Returns the symbol of the measure's unit.

**Returns**: the unit's symbol

**Examples**

```kex
5.minute.symbol   # => "min"
```

#### `to`

```kex
to(String: Type, in: Unit<D>, format: NumberFormat) -> String?
```

Renders the measure in its own unit.

**Parameters**

  - `String` — the target type

**Returns**: the rendered measure

**Examples**

```kex
90.second.to(String)   # => Just("90.0 s")
```

#### `scaled`

```kex
scaled -> This
```

Returns the measure in the largest unit in which its size is at least 1.

Time picks from nanoseconds through weeks, data from bytes through terabytes, and SI dimensions from the decimal prefixes nano through giga. Zero is shown in the base unit, and a value smaller than the smallest unit in that unit. Measures of other dimensions keep their unit.

**Examples**

```kex
90.second.scaled.to(String, Number.format`#.#`)   # => Just("1.5 min")
```

```kex
scaled(binary: Bool) -> This
```

Returns the measure in the largest unit in which its size is at least 1, as `scaled` does. With `binary` true, data uses KiB through TiB.

**Parameters**

  - `binary` — whether data uses powers of 1024

**Returns**: the measure in the chosen unit

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the measure as its number and unit symbol, which is what `IO.printLine` and interpolation show. `inspected` and the REPL show the record's fields instead.

**Returns**: the value and the unit's symbol

**Examples**

```kex
"drawn: ${1.volt * 5.ampere}"   # => "drawn: 5.0 W"
```

#### `scale`

```kex
scale(multiplier: Number) -> This
```

Multiplies the measure by a plain number, keeping its unit.

Three times a two-second span is six seconds, shown in seconds. A time measure stays a whole number of nanoseconds, rounded to the nearest; a `Duration` is usually scaled with `*` instead (duration.kex).

**Parameters**

  - `multiplier` — the factor to multiply by

**Returns**: the scaled measure

**Examples**

```kex
2.second.scale(3).to(String)    # => Just("6.0 s")
1.hour.scale(0.5).to(String)    # => Just("0.5 h")
```

#### `convertTo`

```kex
convertTo(unit: Unit<D>) -> Measure<D>
```

Converts the measure to another unit of its dimension: the same quantity, shown in `unit`.

A unit of another dimension, such as seconds to metres, does not type-check.

**Parameters**

  - `unit` — the unit to convert to

**Returns**: the same quantity in `unit`

**Examples**

```kex
1.day.convertTo(TimeUnit.Hour).showValue       # => "24.0 h"
90.minute.convertTo(TimeUnit.Hour).showValue   # => "1.5 h"
```

#### `+`

```kex
+(other: Measure<D>) -> Measure<D>
```

Adds two measures of the same dimension.

The units can differ. The sum is shown in the left operand's unit. Adding measures of different dimensions does not type-check.

**Parameters**

  - `other` — a measure of the same dimension

**Returns**: the sum, in this measure's unit

**Examples**

```kex
(1.hour + 30.minute).showValue   # => "1.5 h"
(30.minute + 1.hour).showValue   # => "90.0 min"
```

#### `-`

```kex
-(other: Measure<D>) -> Measure<D>
```

Subtracts a measure of the same dimension.

As with +++, the result is shown in the left operand's unit.

**Parameters**

  - `other` — a measure of the same dimension

**Returns**: the difference, in this measure's unit

**Examples**

```kex
(1.hour - 30.minute).showValue   # => "0.5 h"
```

#### `inOwnUnit`

```kex
inOwnUnit(total: Number) -> This
```

Returns a measure of `total` base units, shown in this measure's unit.

#### `floatOf`

```kex
floatOf(canonical: Number) -> Float
```

A canonical value as a Float, for display and conversion.

#### `exactIn`

```kex
exactIn(unit: Unit<D>, total: Number) -> Number
```

A scaled canonical value kept exact where the dimension is: time holds whole nanoseconds, so a fractional product is rounded to the nearest.

#### `scaledValue`

```kex
scaledValue(canonical: Float, factor: Float) -> Float
```

Divides a canonical value by a unit factor. The conversion is exact in principle (0.000005 W is 5 μW), but neither number is exactly representable in binary, so the quotient can land an ulp or two off (5.000000000000001). Round back to 15 significant digits, comfortably inside a double's ~15.95, so converted measures read the way they were written.

#### `scaledMeasureBase`

```kex
scaledMeasureBase(unit: Unit<D>) -> Unit<D>
```

#### `scaledMeasureFamily`

```kex
scaledMeasureFamily(base: Unit<D>, binary: Bool) -> [Unit<D>]
```

#### `==` (from Comparable)

```kex
==(other: Measure<D>) -> Bool
```

Returns `true` when `other` is the same quantity of the same dimension.

**Parameters**

  - `other` — the measure to compare with

**Returns**: `true` when both measure the same amount of the same thing

**Examples**

```kex
1.minute == 60.second   # => true
1.hour == 59.minute     # => false
```

#### `compare` (from Comparable)

```kex
compare(other: Measure<D>) -> Ordering
```

Compares this quantity with `other`, a measure of the same dimension.

**Parameters**

  - `other` — a measure of the same dimension

**Returns**: `Less`, `Equal` or `Greater`

**Examples**

```kex
90.second.compare(1.minute)   # => Greater
1.minute < 1.hour             # => true
```

#### `<` (from Comparable)

```kex
<(other: Measure<D>) -> Bool
```

The ordering operators of `Comparable`, typed to take only a measure of the same dimension.

#### `>` (from Comparable)

```kex
>(other: Measure<D>) -> Bool
```

#### `<=` (from Comparable)

```kex
<=(other: Measure<D>) -> Bool
```

#### `>=` (from Comparable)

```kex
>=(other: Measure<D>) -> Bool
```

### On `Measure<Quantity.Length>`

Powers of a length that have a dimension: `3.meter ^ 2` is an area and `2.meter ^ 3` a volume, the exponent literal choosing which. Other powers go through `pow` in `Units.Dynamic`, which checks them at run time.

#### `^`

```kex
^(_) -> Measure<Quantity.Area>
```

Returns the length squared, the same as `squared`.

**Examples**

```kex
(3.meter ^ 2).to(String)   # => Just("9.0 m^2")
```

#### `squared`

```kex
squared -> Measure<Quantity.Area>
```

Returns the length squared, which is an area.

**Returns**: the area, displayed as the unit squared

**Examples**

```kex
3.meter.squared.to(String)   # => Just("9.0 m^2")
```

#### `cubed`

```kex
cubed -> Measure<Quantity.Volume>
```

Returns the length cubed, which is a volume and converts to litres.

**Returns**: the volume, displayed as the unit cubed

**Examples**

```kex
2.meter.cubed.canonical   # => 8.0
```

#### `raised`

```kex
raised(unit: Unit<Quantity.Length>, exponent: Integer, dimension: Atom)
```

The unit of a length raised to a power: `m^2`, `km^3`.

### From [`Comparable`](comparable.md#trait-comparable)

  - [`max`](comparable.md#comparable-max) — Returns the larger of this value and `other`, or this value when they are equal.
  - [`min`](comparable.md#comparable-min) — Returns the smaller of this value and `other`, or this value when they are equal.
  - [`clamp`](comparable.md#comparable-clamp) — Returns this value limited to `low`..`high`: `low` when it is below, `high` when it is above, and the value itself otherwise.

### Defined in other modules

  - [Duration](duration.md#make-measure-quantity-time): [`wholeNanoseconds`](duration.md#measure-quantity-time-wholenanoseconds), [`wholeMicroseconds`](duration.md#measure-quantity-time-wholemicroseconds), [`wholeMilliseconds`](duration.md#measure-quantity-time-wholemilliseconds), [`wholeSeconds`](duration.md#measure-quantity-time-wholeseconds), [`wholeMinutes`](duration.md#measure-quantity-time-wholeminutes), [`wholeHours`](duration.md#measure-quantity-time-wholehours), [`wholeDays`](duration.md#measure-quantity-time-wholedays), [`wholeWeeks`](duration.md#measure-quantity-time-wholeweeks), [`seconds`](duration.md#measure-quantity-time-seconds), [`negated`](duration.md#measure-quantity-time-negated), [`abs`](duration.md#measure-quantity-time-abs), [`zero?`](duration.md#measure-quantity-time-zero?), [`negative?`](duration.md#measure-quantity-time-negative?), [`positive?`](duration.md#measure-quantity-time-positive?), [`*`](duration.md#measure-quantity-time-op-times), [`/`](duration.md#measure-quantity-time-op-div), [`iso`](duration.md#measure-quantity-time-iso), [`nearestNanosecond`](duration.md#measure-quantity-time-nearestnanosecond), [`isoFraction`](duration.md#measure-quantity-time-isofraction)
  - [Units.Data](units/data.md#make-measure-quantity-data): [`<`](units/data.md#measure-quantity-data-op-lt), [`>`](units/data.md#measure-quantity-data-op-gt), [`<=`](units/data.md#measure-quantity-data-op-lt-eq), [`>=`](units/data.md#measure-quantity-data-op-gt-eq)
  - [Units.SI](units/si.md#make-measure-quantity-mass): [`*`](units/si.md#measure-quantity-mass-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-acceleration): [`*`](units/si.md#measure-quantity-acceleration-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-force): [`*`](units/si.md#measure-quantity-force-op-times), [`/`](units/si.md#measure-quantity-force-op-div)
  - [Units.SI](units/si.md#make-measure-quantity-length): [`*`](units/si.md#measure-quantity-length-op-times), [`/`](units/si.md#measure-quantity-length-op-div)
  - [Units.SI](units/si.md#make-measure-quantity-area): [`*`](units/si.md#measure-quantity-area-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-speed): [`/`](units/si.md#measure-quantity-speed-op-div)
  - [Units.SI](units/si.md#make-measure-quantity-voltage): [`*`](units/si.md#measure-quantity-voltage-op-times), [`/`](units/si.md#measure-quantity-voltage-op-div)
  - [Units.SI](units/si.md#make-measure-quantity-current): [`*`](units/si.md#measure-quantity-current-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-resistance): [`*`](units/si.md#measure-quantity-resistance-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-power): [`*`](units/si.md#measure-quantity-power-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-time): [`*`](units/si.md#measure-quantity-time-op-times)
  - [Units.SI](units/si.md#make-measure-quantity-energy): [`/`](units/si.md#measure-quantity-energy-op-div)
