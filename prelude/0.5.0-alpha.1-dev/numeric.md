---
package: prelude
version: "0.5.0-alpha.1-dev"
source: numeric.kex
title: Numeric
entities:
  - { kind: trait, name: "Numeric" }
---

# Numeric

Numeric: the `Numeric` trait for number-like types that contain the plain numbers.

A plain number on the left of an operator whose right operand is `Numeric` is lifted into that type with `fromNumber`, then the type's own operator applies:

```kex
2 - Complex.I                        # => Complex.fromNumber(2) - Complex.I
Math.E ^ (Complex.I * Math.PI) + 1   # => about 0+0i
```

A comparison lifts a plain number on either side, and so do `sort`, `min` and `max` for a list that holds both:

```kex
Rational.of(1, 2) < 1                # => true
[1, Rational.of(1, 2), 0.25].sort    # => [0.25, (1/2), 1]
```

`Number` (`Integer` and `Float`) is `Numeric` too, with the operators built in: two plain numbers are never lifted.

## trait `Numeric`

Number-like types that contain the plain numbers, with arithmetic among their own values.

`Complex` and `Rational` implement it. A plain number meeting one in `-`, `/` or `^` (or in a +++ or `*` the type declares only for its own values) is lifted with `fromNumber`. A +++ or `*` the type declares for a `Number` applies with the operands swapped, since both commute.

Implemented by [`Complex`](complex.md#make-complex), [`Rational`](rational.md#make-rational).

### Required functions

#### `fromNumber`

```kex
fromNumber(n: Number) -> This
```

Returns `n` as a value of this type.

**Parameters**

  - `n` — the number to lift

**Returns**: the same number, as this type

**Examples**

```kex
Complex.fromNumber(2)   # => 2+0i
```

#### `+`

```kex
+(other: This) -> This
```

Adds `other` to this value.

**Parameters**

  - `other` — the value to add

**Returns**: the sum

#### `-`

```kex
-(other: This) -> This
```

Subtracts `other` from this value.

**Parameters**

  - `other` — the value to subtract

**Returns**: the difference

#### `*`

```kex
*(other: This) -> This
```

Multiplies this value by `other`.

**Parameters**

  - `other` — the factor

**Returns**: the product

#### `/`

```kex
/(other: This) -> This
```

Divides this value by `other`.

**Parameters**

  - `other` — the divisor

**Returns**: the quotient


