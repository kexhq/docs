---
package: prelude
version: "0.5.0-alpha.1-dev"
source: float.kex
title: Float
entities:
  - { kind: make, name: "Float" }
  - { kind: module, name: "Float" }
---

# Float

## type `Float`

Implements [`Blankable`](blankable.md#trait-blankable).

Double-precision floating-point numbers.

A Kex `Float` is always finite. An operation that would produce `NaN` or `Infinity` raises, so there is no `nan?` to check for.

`Float` and `Integer` compare and sort together; see `Integer`.

```kex
3.7.floor      # => 3
3.7.round      # => 4
(-3.7).toInteger  # => -3   (truncates toward zero)
```

### `abs`

```kex
abs -> Float
```

Returns the magnitude of the float, discarding its sign.

**Returns**: the absolute value

**Examples**

```kex
(-3.14).abs   # => 3.14
3.14.abs      # => 3.14
```

_An approximate-equality test_

```kex
(a - b).abs < 0.0001
```

### `sqrt`

```kex
sqrt -> Float
```

Returns the square root. Raises for a negative float.

**Returns**: the square root

**Examples**

```kex
25.0.sqrt   # => 5.0
2.0.sqrt    # => 1.4142135623730951
```

### `in?`

```kex
in?(range: Range<Float>) -> Bool
```

Returns `true` when the float falls inside `range`, endpoints included.

**Parameters**

  - `range` — the inclusive range

**Returns**: `true` when the float is in range

**Examples**

```kex
0.75.in?(0.0..1.0)   # => true
1.5.in?(0.0..1.0)    # => false
```

### `step`

```kex
step(to: Number, by: Float, block: (Float -> Void)) -> Void
```

Calls `block` with this float, then every `by` after it, up to and including `to`, as Ruby's `step` does. A negative `by` counts down. Nothing runs when `to` lies the other way, and a `by` of 0 is a run-time error. `Integer.step` counts Integers.

The n-th value is +this + n * by+, not `by` added over and over, so rounding errors do not pile up. The count allows for rounding, so a `to` the steps should reach is reached, and no value passes `to`.

**Parameters**

  - `to` — the last value, if a step lands on it
  - `by` — the distance between values

**Examples**

```kex
0.0.step(1, 0.25) { |x| IO.printLine(x) }   # prints 0.0, 0.25, 0.5, 0.75, 1.0
1.0.step(0, -0.5) { |x| IO.printLine(x) }   # prints 1.0, 0.5, 0.0
```

_Walking a grid of points_

```kex
1.0.step(-1, -0.05) do |y|
  -2.0.step(0.5, 0.0315) { |x| plot(x, y) }
end
```

### `floor`

```kex
floor -> Integer
```

Returns the largest integer not greater than the float. It rounds toward negative infinity, so for negative values it differs from `toInteger`.

**Returns**: the floor

**Examples**

```kex
3.7.floor      # => 3
3.2.floor      # => 3
(-3.2).floor   # => -4
```

### `ceil`

```kex
ceil -> Integer
```

Returns the smallest integer not less than the float.

**Returns**: the ceiling

**Examples**

```kex
3.2.ceil       # => 4
3.0.ceil       # => 3
(-3.7).ceil    # => -3
```

_How many pages of a fixed size a list needs_

```kex
(items.count.to(Float).or(0.0) / 20.0).ceil
```

### `round`

```kex
round -> Integer
```

Returns the nearest integer, with halves rounding away from zero.

**Returns**: the rounded value

**Examples**

```kex
3.2.round    # => 3
3.5.round    # => 4
3.7.round    # => 4
```

### `toInteger`

```kex
toInteger -> Integer
```

Drops the fractional part and returns an `Integer`. For negative values this differs from `floor`.

**Returns**: the truncated value

**Examples**

```kex
3.7.toInteger      # => 3
(-3.7).toInteger   # => -3   (floor would give -4)
```

### `zero?`

```kex
zero? -> Bool
```

Returns `true` for zero.

**Examples**

```kex
2.5.zero?   # => false
```

### `positive?`

```kex
positive? -> Bool
```

Returns `true` when the number is greater than zero.

**Examples**

```kex
2.5.positive?   # => true
```

### `negative?`

```kex
negative? -> Bool
```

Returns `true` when the number is less than zero.

**Examples**

```kex
2.5.negative?   # => false
```

### Defined in other modules

  - [Blankable](blankable.md#make-float): [`blank?`](blankable.md#float-blank?)
  - [Duration](duration.md#make-float): [`nanosecond`](duration.md#float-nanosecond), [`microsecond`](duration.md#float-microsecond), [`millisecond`](duration.md#float-millisecond), [`second`](duration.md#float-second), [`minute`](duration.md#float-minute), [`hour`](duration.md#float-hour), [`day`](duration.md#float-day), [`week`](duration.md#float-week), [`timeMeasure`](duration.md#float-timemeasure)
  - [Rational](rational.md#make-float): [`-`](rational.md#float-op-minus), [`/`](rational.md#float-op-div)

## module `Float`

Reading floating-point numbers out of text.

### `parse`

```kex
parse(text: String) -> Result<Float, NumberParseError<Float>>
```

Parses `text` as a float: an optional sign, digits, an optional decimal part after a `.`, and an optional exponent (`e3`, `E-2`). A whole number parses too: `"5"` gives `5.0`. For text written with a culture's separators, see `Culture`'s `parse(Float, text)`.

**Parameters**

  - `text` — the text to read

**Returns**: the float, or why not

**Examples**

```kex
Float.parse("3.5")       # => Ok(3.5)
Float.parse("1e3")       # => Ok(1000.0)
Float.parse("12.5kg")    # => Error(NumberParseError.Trailing(12.5, "kg"))
Float.parse("1e999")     # => Error(NumberParseError.OutOfRange)
```

### `MAX` (constant)

```kex
MAX : Float
```

The largest finite `Float`.

Kex has no float infinity, so this is the starting value for a running minimum.

**Examples**

```kex
let smallest = readings.reduce(Float.MAX) { |low, x| x < low then x else low }
```



### `MIN` (constant)

```kex
MIN : Float
```

The most negative finite `Float`, `-Float.MAX`. Some languages use MIN for the smallest positive float; Kex does not.


