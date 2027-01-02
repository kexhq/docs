---
package: prelude
version: "0.5.0-alpha.1-dev"
source: integer.kex
title: Integer
entities:
  - { kind: make, name: "Integer" }
  - { kind: module, name: "Integer" }
---

# Integer

## type `Integer`

Implements [`Group`](algebra.md#trait-group), [`Blankable`](blankable.md#trait-blankable), [`Discrete`](range.md#trait-discrete).

Whole numbers, of arbitrary size.

`Integer` has no width limit, so a factorial or a cryptographic modulus is an `Integer` like any other.

`Integer` and `Float` compare and sort together: `0 == 0.0` is `true` and `[1, 2.5, 3].sort` works. Their arithmetic differs. `/` on two integers is integer division, and `sqrt` always returns a `Float`.

Integer `/` and `%` truncate toward zero, like Erlang and C: the quotient drops its fraction and the remainder takes the sign of the dividend. Ruby floors them instead. `div`, `modulo` and `divmod` are the flooring ones: the quotient rounds toward negative infinity and the remainder takes the sign of the divisor. The two agree when the signs agree or nothing is left over.

```kex
7 / 2          # => 3      (integer division)
7.0 / 2.0      # => 3.5
16.sqrt        # => 4.0    (a Float, even from an Integer)
(-7) / 2       # => -3     (truncated toward zero)
(-7) % 2       # => -1     (sign of the dividend)
(-7).div(2)    # => -4     (floored, as in Ruby)
(-7).modulo(3) # => 2      (sign of the divisor, as in Ruby)
```

The sized integers `Int8`, `Int16`, `Int32`, `Int64`, `UInt8`, `UInt16`, `UInt32`, `UInt64` and `Byte` (another name for `UInt8`) are integers that stay in their type's range, checked where a value enters the type:

- A literal written for one must be in its range: `let b: Int8 = 200` is
  a type error.
- `to` answers `None` for a value outside the range, alike for every sized
  type: `5.to(Int8)` is `Just(5)`, `200.to(Int8)` is `None`.
- Arithmetic on sized values answers an `Integer`, which never wraps, and
  goes back into a sized type only explicitly, through `to`. `.as` only
  widens, from a narrower sized type.

```kex
let high: Int8 = Int8.MAX
high + 1                 # => 128, an Integer
(high + 1).to(Int8)      # => None
(high - 1).to(Int8)      # => Just(126)
```

Where a result should wrap around instead, as in a checksum or an emulator, each sized type has `truncate`, which keeps the low bits:

```kex
Int8.truncate(high + 1)      # => -128
UInt8.truncate(250 + 10)     # => 4
```

### `even?`

```kex
even? -> Bool
```

Returns `true` when the integer is divisible by two. Zero is even, and negative numbers follow the same rule.

**Returns**: `true` for an even integer

**Examples**

```kex
4.even?      # => true
3.even?      # => false
(-2).even?   # => true
```

_Splitting a list into evens and odds_

```kex
[1, 2, 3, 4].partition { |n| n.even? }   # => ([2, 4], [1, 3])
```

### `odd?`

```kex
odd? -> Bool
```

Returns `true` when the integer is not divisible by two. The opposite of `even?`.

**Returns**: `true` for an odd integer

**Examples**

```kex
3.odd?   # => true
4.odd?   # => false
```

### `dividesBy?`

```kex
dividesBy?(n: Integer) -> Bool
```

Returns `true` when the integer divides evenly by `n`.

Zero is divisible by every non-zero integer. Nothing is divisible by zero, not even zero.

**Parameters**

  - `n` — the divisor

**Returns**: `true` when the integer divides evenly by `n`

**Examples**

```kex
10.dividesBy?(5)   # => true
10.dividesBy?(3)   # => false
5.dividesBy?(0)    # => false
```

_FizzBuzz without spelling out the remainder_

```kex
if i.dividesBy?(15)
  IO.printLine("FizzBuzz")
elif i.dividesBy?(3)
  IO.printLine("Fizz")
elif i.dividesBy?(5)
  IO.printLine("Buzz")
end
```

### `abs`

```kex
abs -> Integer
```

Returns the magnitude of the integer, discarding its sign.

**Returns**: the absolute value

**Examples**

```kex
(-5).abs   # => 5
5.abs      # => 5
```

_Distance between two positions_

```kex
(a - b).abs
```

### `sqrt`

```kex
sqrt -> Float
```

Returns the square root as a `Float`.

The result is a `Float` even when the root is exact. Round or floor it to get an integer back.

**Returns**: the square root

**Examples**

```kex
16.sqrt          # => 4.0
2.sqrt           # => 1.4142135623730951
16.sqrt.round    # => 4
```

### `modulo`

```kex
modulo(n: Integer) -> Integer
```

Returns `this` modulo `n`.

The result takes the sign of `n`, unlike `%`, which truncates like C and Erlang and takes the sign of `this`: `(-1).modulo(3)` is `2` where `(-1) % 3` is `-1`. That makes it the one to use for wrapping an index that may have gone negative. It pairs with `div`.

**Parameters**

  - `n` — the modulus

**Returns**: the remainder, with the sign of `n`

**Examples**

```kex
7.modulo(3)      # => 1
(-7).modulo(3)   # => 2
```

_Wrapping an index around a list_

```kex
let items = ["a", "b", "c"]
items.at((-1).modulo(items.count))   # => Just("c")
```

### `in?`

```kex
in?(range: Range<Integer>) -> Bool
```

Returns `true` when the integer falls inside `range`, endpoints included.

**Parameters**

  - `range` — the inclusive range

**Returns**: `true` when the integer is in range

**Examples**

```kex
5.in?(1..10)    # => true
11.in?(1..10)   # => false
```

_Validating a port number_

```kex
port.in?(1..65535)
```

### `times`

```kex
times(block: (Integer -> Void)) -> Void
times(block: Block<Void>) -> Void
times -> Range<Integer>
```

Calls `f` exactly `this` times, passing the 0-based iteration index.

When the loop is about the numbers themselves, `(1..n).each` often reads better.

**Parameters**

  - `f` — called once per iteration with the index

**Examples**

```kex
3.times { |i| IO.printLine(i) }   # prints 0, then 1, then 2
```

_Repeating an action_

```kex
retries.times { |_| attemptConnection }
```

_Repeating an action that needs no index_

```kex
3.times do
  IO.printLine("hi")
end
```

### `downTo`

```kex
downTo(last: Integer) -> Range<Integer>
```

Returns the range from this integer down to `last`, both included, counting by -1. It is empty when `last` is larger.

**Parameters**

  - `last` — the last element

**Returns**: the descending range

**Examples**

```kex
10.downTo(7).items   # => [10, 9, 8, 7]
1.downTo(3).items    # => []
```

_Counting down_

```kex
3.downTo(1).each { |n| IO.printLine(n) }   # prints 3, 2, 1
```

### `step`

```kex
step(to: Integer, by: Integer, block: (Integer -> Void)) -> Void
```

Calls `block` with this integer, then every `by` after it, up to and including `to`, as Ruby's `step` does. A negative `by` counts down. Nothing runs when `to` lies the other way, and a `by` of 0 is a run-time error. `Float.step` steps by fractions.

**Parameters**

  - `to` — the last value, if a step lands on it
  - `by` — the distance between values

**Examples**

```kex
1.step(10, 3) { |i| IO.printLine(i) }   # prints 1, 4, 7, 10
3.step(1, -1) { |i| IO.printLine(i) }   # prints 3, 2, 1
1.step(0, 1) { |i| IO.printLine(i) }    # prints nothing
```

### `floor`

```kex
floor -> Integer
```

Returns the integer unchanged, so code that floors a `Number` works on integers too.

**Returns**: the same integer

**Examples**

```kex
7.floor   # => 7
```

### `ceil`

```kex
ceil -> Integer
```

Returns the integer unchanged. The `Integer` counterpart of `Float.ceil`.

**Returns**: the same integer

**Examples**

```kex
7.ceil   # => 7
```

### `round`

```kex
round -> Integer
```

Returns the integer unchanged. The `Integer` counterpart of `Float.round`.

**Returns**: the same integer

**Examples**

```kex
7.round   # => 7
```

### `pow`

```kex
pow(exponent: Integer) -> Integer | Rational
```

Raises the integer to an integer power, exactly. `2.pow(100)` is the whole 31-digit number; `Math.pow` returns a `Float`.

A negative exponent gives the exact reciprocal, a `Rational`, as Ruby's `2 ** -1` does: `2.pow(-1)` is `1/2`. Zero to a negative power raises the division-by-zero error `1 / 0` raises.

The result type is `Integer | Rational`. With an exponent the checker knows, such as a literal, it is the one the call answers: `2.pow(10)` is an `Integer` and `2.pow(-1)` a `Rational`. With any other exponent, `match` on the result. `^` answers a `Float` for a negative exponent instead: `2 ^ -1` is `0.5`.

**Parameters**

  - `exponent` — the power to raise to

**Returns**: `this` multiplied by itself `exponent` times, or the reciprocal of that for a negative `exponent`

**Examples**

```kex
2.pow(10)    # => 1024
2.pow(100)   # => 1267650600228229401496703205376
(-3).pow(3)  # => -27
2.pow(-1).showValue      # => "1/2"
(-2).pow(-3).showValue   # => "-1/8"
```

### `per`

```kex
per(other: Integer) -> Rational
```

Divides exactly: the fraction `this/other` as a `Rational`, in lowest terms. `/` truncates instead (`7 / 2` is `3`), and `Float` division rounds. A zero `other` raises the division-by-zero error `1 / 0` raises.

**Parameters**

  - `other` — the divisor, not zero

**Returns**: the exact quotient

**Examples**

```kex
7.per(2)           # => (7/2)
6.per(3).whole?    # => true
1.per(3) * 3       # => (1/1)
```

_An exact share_

```kex
hits.per(shots).round(2)
```

### `div`

```kex
div(n: Integer) -> Integer
```

Divides and rounds toward negative infinity, the quotient that goes with `modulo`. Plain `/` truncates toward zero, so the two differ when the signs differ. Ruby's `/` on integers behaves like this one.

**Parameters**

  - `n` — the divisor, non-zero

**Returns**: the floored quotient

**Examples**

```kex
7.div(2)      # => 3
(-7).div(2)   # => -4   (-7 / 2 is -3)
```

### `divmod`

```kex
divmod(n: Integer) -> (Integer, Integer)
```

Returns the floored quotient and the `modulo` remainder together, so +q * n + r == this+ always holds.

**Parameters**

  - `n` — the divisor, non-zero

**Returns**: `(this.div(n), this.modulo(n))`

**Examples**

```kex
7.divmod(2)      # => (3, 1)
(-7).divmod(2)   # => (-4, 1)
```

### `gcd`

```kex
gcd(n: Integer) -> Integer
```

Returns the greatest common divisor, never negative. `0.gcd(0)` is `0`.

**Parameters**

  - `n` — the other integer

**Returns**: the largest integer dividing both

**Examples**

```kex
12.gcd(18)    # => 6
(-4).gcd(6)   # => 2
```

### `lcm`

```kex
lcm(n: Integer) -> Integer
```

Returns the least common multiple, never negative. It is `0` when either integer is zero.

**Parameters**

  - `n` — the other integer

**Returns**: the smallest positive integer both divide

**Examples**

```kex
4.lcm(6)   # => 12
```

### `digits`

```kex
digits -> [Integer]
```

Returns the decimal digits of the integer's magnitude, least significant first, as Ruby's `digits` does. `.reverse` gives reading order.

**Returns**: the digits, ones place first

**Examples**

```kex
1234.digits           # => [4, 3, 2, 1]
0.digits              # => [0]
1234.digits.reverse   # => [1, 2, 3, 4]
```

### `zero?`

```kex
zero? -> Bool
```

Returns `true` for zero.

**Examples**

```kex
0.zero?   # => true
```

### `positive?`

```kex
positive? -> Bool
```

Returns `true` when the number is greater than zero.

**Examples**

```kex
0.positive?   # => false
```

### `negative?`

```kex
negative? -> Bool
```

Returns `true` when the number is less than zero.

**Examples**

```kex
0.negative?   # => false
```

### `power`

```kex
power(exponent: Integer) -> Integer
```

`this` to the non-negative `exponent`, by squaring.

### `countTo`

```kex
countTo(limit, block)
```

`times` when compiled: `block` applied to each index from this one up to `limit`, a recursion the specialize-blocks pass copies into the caller with the block in place.

### Defined in other modules

  - [Algebra](algebra.md#make-integer): [`identity`](algebra.md#integer-identity), [`combine`](algebra.md#integer-combine), [`inverse`](algebra.md#integer-inverse)
  - [Blankable](blankable.md#make-integer): [`blank?`](blankable.md#integer-blank?)
  - [Duration](duration.md#make-integer): [`nanosecond`](duration.md#integer-nanosecond), [`microsecond`](duration.md#integer-microsecond), [`millisecond`](duration.md#integer-millisecond), [`second`](duration.md#integer-second), [`minute`](duration.md#integer-minute), [`hour`](duration.md#integer-hour), [`day`](duration.md#integer-day), [`week`](duration.md#integer-week), [`month`](duration.md#integer-month), [`year`](duration.md#integer-year), [`timeMeasure`](duration.md#integer-timemeasure)
  - [Rational](rational.md#make-integer): [`to`](rational.md#integer-to)
  - [Units.Data](units/data.md#make-integer): [`<`](units/data.md#integer-op-lt), [`>`](units/data.md#integer-op-gt), [`<=`](units/data.md#integer-op-lt-eq), [`>=`](units/data.md#integer-op-gt-eq)

## module `Integer`

Reading integers out of text.

`"42".to(Integer)` returns an `Optional`. Use `parse` when the caller needs to know why the text is not a number: its `NumberParseError` has one case per reason.

### `parse`

```kex
parse(text: String, radix: Integer = …) -> Result<Integer, NumberParseError<Integer>>
```

Parses `text` as an integer: an optional sign, then digits in `radix`. For text written with a culture's digit grouping, see `Culture`'s `parse(Integer, text)`.

A number followed by other text is a `NumberParseError.Trailing` error carrying the number and the rest, so matching on it reads a number off the front of `"10 USD"`.

**Parameters**

  - `text` — the text to read
  - `radix` — the base, 2 to 36; digits above 9 in either case

**Returns**: the integer, or why not

**Examples**

```kex
Integer.parse("42")                 # => Ok(42)
Integer.parse("ff", radix: 16)      # => Ok(255)
Integer.parse("10 USD")             # => Error(NumberParseError.Trailing(10, " USD"))
Integer.parse("abc")                # => Error(NumberParseError.NoDigits(0))
```

_Reading a setting with a fallback_

```kex
let port = Integer.parse(raw).or(8080)
```
