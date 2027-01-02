---
package: prelude
version: "0.5.0-alpha.1-dev"
source: units/si.kex
title: Units.SI
entities:
  - { kind: module, name: "Units.SI" }
---

# Units.SI

## module `Units.SI`

SI units such as metres, grams, watts and volts, with prefixes and dimensional arithmetic.

Nothing here is in scope until `using Units.SI`.

```kex
using Units.SI

main do
  IO.printLine(3.kilowatt.to(String))           # prints: 3.0 kW
  IO.printLine(5000.meter.to(String, in: kilo(Meter)).or("")) # prints: 5.0 km
  IO.printLine((100.meter / 10.second).to(String)) # prints: 10.0 m/s
end
```

Every value is a prelude `Measure`, with its arithmetic, conversion and comparison. This module adds the SI unit names, including prefixed ones such as `kilometer`; the units themselves (`Meter`, `kilo(Meter)`, `Watt * TimeUnit.Hour`) for `convertTo` and `to(String, in:)`; and the dimension of each product and quotient, so `2.newton * 3.meter` is in joules and `100.meter / 10.second` in metres per second.

### `Meter` (constant)

```kex
Meter : Unit<Quantity.Length>
```

The SI units this module names, each typed by what it measures.

```kex
5.kilometer.convertTo(Meter).showValue   # => "5000.0 m"
```



### `Gram` (constant)

```kex
Gram : Unit<Quantity.Mass>
```



### `Kelvin` (constant)

```kex
Kelvin : Unit<Quantity.Temperature>
```



### `Liter` (constant)

```kex
Liter : Unit<Quantity.Volume>
```



### `Newton` (constant)

```kex
Newton : Unit<Quantity.Force>
```



### `Joule` (constant)

```kex
Joule : Unit<Quantity.Energy>
```



### `Watt` (constant)

```kex
Watt : Unit<Quantity.Power>
```



### `Volt` (constant)

```kex
Volt : Unit<Quantity.Voltage>
```



### `Ampere` (constant)

```kex
Ampere : Unit<Quantity.Current>
```



### `Ohm` (constant)

```kex
Ohm : Unit<Quantity.Resistance>
```



### `Coulomb` (constant)

```kex
Coulomb : Unit<Quantity.Charge>
```



### `kilo`

```kex
kilo(unit: Unit<D>) -> Unit<D>
```

Decimal prefixes. Each takes a unit and returns a unit of the same dimension: `kilo(Meter)` is the kilometre and `kilo(Watt * TimeUnit.Hour)` the kilowatt-hour. To write a measure in a prefixed unit, use the prefixed name: `5.kilometer`.

  5000.meter.convertTo(kilo(Meter)).showValue   # => "5.0 km"   1500.watt.to(String, in: kilo(Watt))          # => Just("1.5 kW") Returns the unit of a thousand of `unit`.

### `mega`

```kex
mega(unit: Unit<D>) -> Unit<D>
```

Returns the unit of a million of `unit`.

### `giga`

```kex
giga(unit: Unit<D>) -> Unit<D>
```

Returns the unit of a billion of `unit`.

### `milli`

```kex
milli(unit: Unit<D>) -> Unit<D>
```

Returns the unit a thousandth of `unit`.

### `micro`

```kex
micro(unit: Unit<D>) -> Unit<D>
```

Returns the unit a millionth of `unit`.

### `nano`

```kex
nano(unit: Unit<D>) -> Unit<D>
```

Returns the unit a billionth of `unit`.

### `meter`

```kex
meter(value: Number) -> Measure<Quantity.Length>
```

Returns `value` metres as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the length

**Examples**

```kex
5000.meter.to(String)        # => Just("5000.0 m")
5000.meter.to(String, in: kilo(Meter))   # => Just("5.0 km")
```

### `gram`

```kex
gram(value: Number) -> Measure<Quantity.Mass>
```

Returns `value` grams as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the mass

**Examples**

```kex
500.gram.to(String)   # => Just("500.0 g")
```

### `kelvin`

```kex
kelvin(value: Number) -> Measure<Quantity.Temperature>
```

Returns `value` kelvin as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the temperature

**Examples**

```kex
300.kelvin.to(String)   # => Just("300.0 K")
```

### `liter`

```kex
liter(value: Number) -> Measure<Quantity.Volume>
```

Returns `value` litres as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the volume

**Examples**

```kex
2.liter.to(String)   # => Just("2.0 L")
```

### `newton`

```kex
newton(value: Number) -> Measure<Quantity.Force>
```

Returns `value` newtons as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the force

**Examples**

_Force times distance is energy_

```kex
(2.newton * 3.meter).to(String)   # => Just("6.0 J")
```

### `joule`

```kex
joule(value: Number) -> Measure<Quantity.Energy>
```

Returns `value` joules as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the energy

**Examples**

```kex
100.joule.to(String)   # => Just("100.0 J")
```

### `watt`

```kex
watt(value: Number) -> Measure<Quantity.Power>
```

Returns `value` watts as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the power

**Examples**

```kex
3.kilowatt.to(String)                  # => Just("3.0 kW")
1500.watt.to(String, in: kilo(Watt))   # => Just("1.5 kW")
```

_Power times time is energy_

```kex
(3.kilowatt * 2.hour).to(String)   # => Just("21600000.0 J")
```

### `volt`

```kex
volt(value: Number) -> Measure<Quantity.Voltage>
```

Returns `value` volts as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the voltage

**Examples**

```kex
12.volt.to(String)   # => Just("12.0 V")
```

### `ampere`

```kex
ampere(value: Number) -> Measure<Quantity.Current>
```

Returns `value` amperes as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the current

**Examples**

_Voltage times current is power_

```kex
(12.volt * 2.ampere).to(String)   # => Just("24.0 W")
```

### `ohm`

```kex
ohm(value: Number) -> Measure<Quantity.Resistance>
```

Returns `value` ohms as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the resistance

**Examples**

```kex
470.ohm.to(String)   # => Just("470.0 Ω")
```

### `coulomb`

```kex
coulomb(value: Number) -> Measure<Quantity.Charge>
```

Returns `value` coulombs as a `Measure`.

**Parameters**

  - `value` — the quantity

**Returns**: the charge

**Examples**

```kex
3.coulomb.to(String)   # => Just("3.0 C")
```

## extends `Measure<Quantity.Mass>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

Products and quotients of measures, by dimension.

Each is declared with the dimension of its result, so the checker knows that `2.newton * 3.meter` is a `Measure<Quantity.Energy>`. A product with no dimension declared here, such as `2.meter * 3.second`, is a type error. A dimension of your own declares its products the same way, in its own module.

**Examples**

```kex
(2.newton * 3.meter).to(String)         # => Just("6.0 J")
(100.meter / 10.second).to(String)      # => Just("10.0 m/s")
(12.volt * 2.ampere).to(String)         # => Just("24.0 W")
(40.meter * 51.meter).to(String)        # => Just("2040.0 m^2")
(2.meter * (3.meter * 4.meter)).to(String)   # => Just("24.0 m^3")
```

### `*`

```kex
*(other: Measure<Quantity.Acceleration>) -> Measure<Quantity.Force>
```

## extends `Measure<Quantity.Acceleration>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Mass>) -> Measure<Quantity.Force>
```

## extends `Measure<Quantity.Force>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Length>) -> Measure<Quantity.Energy>
```

### `/`

```kex
/(other: Measure<Quantity.Length>) -> Measure<Quantity.Pressure>
```

## extends `Measure<Quantity.Length>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Force>) -> Measure<Quantity.Energy>
```

### `/`

```kex
/(other: Measure<Quantity.Time>) -> Measure<Quantity.Speed>
```

## extends `Measure<Quantity.Area>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Length>) -> Measure<Quantity.Volume>
```

## extends `Measure<Quantity.Speed>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `/`

```kex
/(other: Measure<Quantity.Time>) -> Measure<Quantity.Acceleration>
```

## extends `Measure<Quantity.Voltage>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Current>) -> Measure<Quantity.Power>
```

### `/`

```kex
/(other: Measure<Quantity.Current>) -> Measure<Quantity.Resistance>
```

## extends `Measure<Quantity.Current>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Voltage>) -> Measure<Quantity.Power>
```

## extends `Measure<Quantity.Resistance>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Current>) -> Measure<Quantity.Voltage>
```

## extends `Measure<Quantity.Power>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Time>) -> Measure<Quantity.Energy>
```

## extends `Measure<Quantity.Time>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `*`

```kex
*(other: Measure<Quantity.Power>) -> Measure<Quantity.Energy>
```

## extends `Measure<Quantity.Energy>`

More functions for [`Measure`](../units.md#record-measure), added by this module.

### `/`

```kex
/(other: Measure<Quantity.Time>) -> Measure<Quantity.Power>
```

## extends `Unit<Quantity.Mass>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

Products and quotients of units, by dimension: the unit a product of measures can be converted to or shown in.

They are the products measures have. One with no dimension declared, such as `Volt * TimeUnit.Hour`, is a type error.

**Examples**

```kex
(3.kilowatt * 2.hour).to(String, in: kilo(Watt * TimeUnit.Hour))           # => Just("6.0 kWh")
(2.ampere * 1.hour).to(String, in: Ampere * TimeUnit.Hour)                 # => Just("2.0 Ah")
(10.meter / 1.second).to(String, in: kilo(Meter) / TimeUnit.Hour)          # => Just("36.0 km/h")
```

### `*`

```kex
*(other: Unit<Quantity.Acceleration>) -> Unit<Quantity.Force>
```

## extends `Unit<Quantity.Acceleration>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Mass>) -> Unit<Quantity.Force>
```

## extends `Unit<Quantity.Force>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Length>) -> Unit<Quantity.Energy>
```

### `/`

```kex
/(other: Unit<Quantity.Length>) -> Unit<Quantity.Pressure>
```

## extends `Unit<Quantity.Length>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Force>) -> Unit<Quantity.Energy>
```

### `/`

```kex
/(other: Unit<Quantity.Time>) -> Unit<Quantity.Speed>
```

## extends `Unit<Quantity.Area>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Length>) -> Unit<Quantity.Volume>
```

## extends `Unit<Quantity.Speed>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `/`

```kex
/(other: Unit<Quantity.Time>) -> Unit<Quantity.Acceleration>
```

## extends `Unit<Quantity.Voltage>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Current>) -> Unit<Quantity.Power>
```

### `/`

```kex
/(other: Unit<Quantity.Current>) -> Unit<Quantity.Resistance>
```

## extends `Unit<Quantity.Current>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Voltage>) -> Unit<Quantity.Power>
```

## extends `Unit<Quantity.Resistance>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Current>) -> Unit<Quantity.Voltage>
```

## extends `Unit<Quantity.Power>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Time>) -> Unit<Quantity.Energy>
```

## extends `Unit<Quantity.Time>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `*`

```kex
*(other: Unit<Quantity.Power>) -> Unit<Quantity.Energy>
```

## extends `Unit<Quantity.Energy>`

More functions for [`Unit`](../units.md#record-unit), added by this module.

### `/`

```kex
/(other: Unit<Quantity.Time>) -> Unit<Quantity.Power>
```
