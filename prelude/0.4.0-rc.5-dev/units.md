---
package: prelude
version: "0.4.0-rc.5-dev"
source: units.kex
title: Units
entities:
  - { kind: trait, name: "Unit" }
  - { kind: record, name: "UnitDefinition" }
  - { kind: make, name: "UnitDefinition" }
  - { kind: module, name: "Quantity" }
  - { kind: record, name: "Measure" }
  - { kind: make, name: "Measure<D>" }
  - { kind: make, name: "Measure<Quantity.Length>" }
  - { kind: type, name: "TimeUnit" }
  - { kind: module, name: "Units" }
---

# Units

Numbers that carry a unit.

`5.second` and `90.minute` are +Measure+s: a number, the unit it was written in, and the same quantity in the base unit of its dimension. Arithmetic and conversion use the base-unit value, so operands can be in different units. The dimension is part of the type, as in `Measure<Quantity.Time>`, so adding a time to a length does not type-check.

```kex
5.second.to(String)                       # => Just("5.0 s")
1.5.hour.to(String)                       # => Just("1.5 h")
(1.hour + 30.minute).to(String)           # => Just("1.5 h")
90.minute.to(String, in: Hour)            # => Just("1.5 h")
```

The time units, `nanosecond` through `week`, are in the prelude (see duration.kex). Units for other dimensions are in opt-in modules under `Units`, such as `Units.SI` and `Units.Data`, and use the same `Measure`.

A time measure is a `Duration`, the span type that `Time`, `Date` and `DateTime` take: +Date.today() + 3.day+. Its `canonical` value is an exact Integer count of nanoseconds; every other dimension holds a Float.

## trait `Unit`

The trait every unit implements: its conversion factor to the base unit of its dimension, the dimension, and its symbol.

Implemented by [`TimeUnit`](duration.md#make-timeunit), [`UnitDefinition`](#make-unitdefinition), [`DataUnit`](units/data.md#make-dataunit), [`SIPrefix`](units/si.md#make-siprefix), [`SIUnit`](units/si.md#make-siunit).

### Required functions

#### `factor`

```kex
factor -> Float
```

Returns how many base units one of this unit is: `60000000000.0` for a minute, since the base unit of time is the nanosecond, and `1000.0` for a kilometre.

**Returns**: the conversion factor

**Examples**

```kex
Minute.factor   # => 60000000000.0
```

#### `kind`

```kex
kind -> Atom
```

Returns the dimension this unit measures, as an atom. Only measures of the same dimension can be added or converted into each other.

**Returns**: the dimension tag

**Examples**

```kex
Second.kind   # => :time
```

#### `symbol`

```kex
symbol -> String
```

Returns the symbol a measure in this unit is shown with.

**Returns**: the unit's symbol

**Examples**

```kex
Minute.symbol   # => "min"
```



## record `UnitDefinition`

A unit described by its fields instead of a constructor.

Every `Measure` stores its unit this way. Prefixed units and units made by arithmetic, such as `m^2` from squaring a length or a kilo- prefix on a base unit, exist only in this form.

**Fields**

  - `conversionFactor` : [Float](float.md#make-float)
  - `dimension` : [Atom](atom.md#make-atom)
  - `notation` : [String](string.md#make-string)

Implements [`Unit`](#trait-unit).

### Functions

#### `factor` (from Unit)

```kex
factor -> Float
```

How many base units one of this unit is.

**Returns**: the conversion factor

#### `kind` (from Unit)

```kex
kind -> Atom
```

Which dimension this unit measures.

**Returns**: the dimension tag

#### `symbol` (from Unit)

```kex
symbol -> String
```

How the unit is written.

**Returns**: the unit's symbol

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
  - [`>`](comparable.md#comparable-op-gt) — Returns `true` when this value orders after `other`.
  - [`<=`](comparable.md#comparable-op-lt-eq) — Returns `true` when this value orders before `other` or equal to it.
  - [`>=`](comparable.md#comparable-op-gt-eq) — Returns `true` when this value orders after `other` or equal to it.

### Defined in other modules

  - [Culture](culture.md#make-time): [`to`](culture.md#time-to)
  - [DateFormat](date_format.md#make-time): [`to`](date_format.md#time-to)
  - [Time](time.md#make-time): [`inspectValue`](time.md#time-inspectvalue), [`showValue`](time.md#time-showvalue), [`secondsSinceMidnight`](time.md#time-secondssincemidnight), [`before?`](time.md#time-before?), [`after?`](time.md#time-after?), [`+`](time.md#time-op-plus), [`-`](time.md#time-op-minus), [`addSeconds`](time.md#time-addseconds), [`addMinutes`](time.md#time-addminutes), [`addHours`](time.md#time-addhours), [`until`](time.md#time-until), [`iso`](time.md#time-iso), [`compare`](time.md#time-compare)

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
  - `unit` : [UnitDefinition](#record-unitdefinition)

Implements [`Showable`](showable.md#trait-showable), [`Comparable`](comparable.md#trait-comparable).

### Functions

Equality and ordering of measures by quantity: `1.minute == 60.second` and `1.kilometer == 1000.meter`, whatever units each was written in.

Measures of different dimensions are never equal, and ordering them, as in `1.second < 1.meter`, is a type error. A measure whose dimension is only known at run time, made by unit arithmetic, is compared by its base-unit value alone.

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
to(String: Type, in: TimeUnit, format: NumberFormat) -> String?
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

#### `raisedUnit`

```kex
raisedUnit(exponent: Integer, dimension: Atom) -> UnitDefinition
```

Returns this measure's unit raised to `exponent`, for `squared` and `cubed`: the factor raised to that power, a notation such as `m^2`, and the given dimension.

**Parameters**

  - `exponent` — the power
  - `dimension` — the resulting dimension (`:area`, `:volume`)

**Returns**: the raised unit

#### `convertTo`

```kex
convertTo(unit: Unit) -> Result<This, String>
```

Converts the measure to another unit of the same dimension.

Units from opt-in modules such as `Units.SI` and `Units.Data` work too. Converting to a unit of another dimension, such as seconds to meters, is an `Error`.

**Parameters**

  - `unit` — the unit to convert to

**Returns**: the converted measure, or why it could not be

**Examples**

```kex
1.day.convertTo(Hour).map { |m| m.showValue }     # => Ok("24.0 h")
90.minute.convertTo(Hour).map { |m| m.showValue } # => Ok("1.5 h")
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
exactIn(unit: UnitDefinition, total: Number) -> Number
```

A scaled canonical value kept exact where the dimension is: time holds whole nanoseconds, so a fractional product is rounded to the nearest.

#### `scaledValue`

```kex
scaledValue(canonical: Float, factor: Float) -> Float
```

Divides a canonical value by a unit factor. The conversion is exact in principle (0.000005 W is 5 μW), but neither number is exactly representable in binary, so the quotient can land an ulp or two off (5.000000000000001). Round back to 15 significant digits, comfortably inside a double's ~15.95, so converted measures read the way they were written.

#### `scaledMeasureBase`

```kex
scaledMeasureBase(unit: UnitDefinition) -> UnitDefinition
```

#### `scaledMeasureFamily`

```kex
scaledMeasureFamily(base: UnitDefinition, binary: Bool) -> [UnitDefinition]
```

#### `==`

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

### From [`Comparable`](comparable.md#trait-comparable)

  - [`max`](comparable.md#comparable-max) — Returns the larger of this value and `other`, or this value when they are equal.
  - [`min`](comparable.md#comparable-min) — Returns the smaller of this value and `other`, or this value when they are equal.
  - [`clamp`](comparable.md#comparable-clamp) — Returns this value limited to `low`..`high`: `low` when it is below, `high` when it is above, and the value itself otherwise.

### Defined in other modules

  - [Duration](duration.md#make-measure-quantity-time): [`wholeNanoseconds`](duration.md#measure-quantity-time-wholenanoseconds), [`wholeMicroseconds`](duration.md#measure-quantity-time-wholemicroseconds), [`wholeMilliseconds`](duration.md#measure-quantity-time-wholemilliseconds), [`wholeSeconds`](duration.md#measure-quantity-time-wholeseconds), [`wholeMinutes`](duration.md#measure-quantity-time-wholeminutes), [`wholeHours`](duration.md#measure-quantity-time-wholehours), [`wholeDays`](duration.md#measure-quantity-time-wholedays), [`wholeWeeks`](duration.md#measure-quantity-time-wholeweeks), [`seconds`](duration.md#measure-quantity-time-seconds), [`negated`](duration.md#measure-quantity-time-negated), [`abs`](duration.md#measure-quantity-time-abs), [`zero?`](duration.md#measure-quantity-time-zero?), [`negative?`](duration.md#measure-quantity-time-negative?), [`positive?`](duration.md#measure-quantity-time-positive?), [`*`](duration.md#measure-quantity-time-op-times), [`/`](duration.md#measure-quantity-time-op-div), [`iso`](duration.md#measure-quantity-time-iso), [`nearestNanosecond`](duration.md#measure-quantity-time-nearestnanosecond)
  - [Units.Data](units/data.md#make-measure): [`to`](units/data.md#measure-to), [`<`](units/data.md#measure-op-lt), [`>`](units/data.md#measure-op-gt), [`<=`](units/data.md#measure-op-lt-eq), [`>=`](units/data.md#measure-op-gt-eq)
  - [Units.SI](units/si.md#make-measure): [`to`](units/si.md#measure-to), [`rescaled`](units/si.md#measure-rescaled), [`prefixScaled`](units/si.md#measure-prefixscaled)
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

## type `TimeUnit`

The units of time, from nanoseconds to weeks. The base unit is the nanosecond: a time measure holds a whole number of them. Their factors and symbols are in duration.kex; the type is declared here, ahead of the `Units` names below, so that `let Hour = Hour` names the constructor.

**Variants**

  - `Nanosecond`
  - `Microsecond`
  - `Millisecond`
  - `Second`
  - `Minute`
  - `Hour`
  - `Day`
  - `Week`

Implements [`Unit`](#trait-unit).

### Defined in other modules

  - [Duration](duration.md#make-timeunit): [`factor`](duration.md#timeunit-factor), [`kind`](duration.md#timeunit-kind), [`symbol`](duration.md#timeunit-symbol)

## module `Units`

The time units under the `Units` name. They are also in the prelude.

`Units.Hour` and `Hour` are the same constructor: they match the same patterns and compare equal. The qualified name makes the unit family explicit.

```kex
90.minute.to(String, in: Units.Hour)   # => Just("1.5 h")
```

### `Nanosecond` (constant)



### `Microsecond` (constant)



### `Millisecond` (constant)



### `Second` (constant)



### `Minute` (constant)



### `Hour` (constant)



### `Day` (constant)



### `Week` (constant)


