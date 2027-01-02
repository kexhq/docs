---
package: prelude
version: "0.5.0-alpha.1-dev"
source: sized_number.kex
title: SizedNumber
entities:
  - { kind: module, name: "Float32" }
  - { kind: module, name: "Float64" }
  - { kind: module, name: "Int8" }
  - { kind: module, name: "Int16" }
  - { kind: module, name: "Int32" }
  - { kind: module, name: "Int64" }
  - { kind: module, name: "UInt8" }
  - { kind: module, name: "UInt16" }
  - { kind: module, name: "UInt32" }
  - { kind: module, name: "UInt64" }
  - { kind: module, name: "Byte" }
---

# SizedNumber

The sized number types' ranges: `MIN` and `MAX` for each of `Float32`, `Float64`, `Int8` to `Int64`, `UInt8` to `UInt64` and `Byte`. The integer types also have `truncate`, which cuts a result to size.

```kex
Int8.MAX    # => 127
Byte.MIN    # => 0
UInt8.truncate(250 + 10)    # => 4
```

## module `Float32`

The range of a 32-bit float. As for every sized float type, `MIN` is the most negative finite value.

### `MAX` (constant)

```kex
MAX : Float32
```

The largest Float32: 3.4028234663852886e38.



### `MIN` (constant)

```kex
MIN : Float32
```

The most negative finite Float32: -3.4028234663852886e38.



### `EPSILON` (constant)

```kex
EPSILON : Float32
```

The gap between 1.0 and the next Float32 above it: 1.1920928955078125e-7. The relative rounding error of one Float32 operation is at most half of it.



## module `Float64`

The range of a 64-bit float, the same as a `Float`.

### `MAX` (constant)

```kex
MAX : Float64
```

The largest Float64: 1.7976931348623157e308.



### `MIN` (constant)

```kex
MIN : Float64
```

The most negative finite Float64: -1.7976931348623157e308.



### `EPSILON` (constant)

```kex
EPSILON : Float64
```

The gap between 1.0 and the next Float64 above it: 2.220446049250313e-16, Ruby's `Float::EPSILON`. The relative rounding error of one Float operation is at most half of it.

**Examples**

_Comparing with a tolerance scaled to the operands_

```kex
(a - b).abs <= Float64.EPSILON * a.abs.max(b.abs)
```



## module `Int8`

The range of a signed 8-bit integer.

### `MAX` (constant)

```kex
MAX : Int8
```

The largest Int8: 127.



### `MIN` (constant)

```kex
MIN : Int8
```

The smallest Int8: -128.



### `truncate`

```kex
truncate(n: Integer) -> Int8
```

Returns the low 8 bits of `n`, read as a signed number: arithmetic that wraps around. Unlike `to(Int8)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of Int8

**Examples**

```kex
Int8.truncate(200)   # => -56
```

## module `Int16`

The range of a signed 16-bit integer.

### `MAX` (constant)

```kex
MAX : Int16
```

The largest Int16: 32767.



### `MIN` (constant)

```kex
MIN : Int16
```

The smallest Int16: -32768.



### `truncate`

```kex
truncate(n: Integer) -> Int16
```

Returns the low 16 bits of `n`, read as a signed number: arithmetic that wraps around. Unlike `to(Int16)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of Int16

**Examples**

```kex
Int16.truncate(40000)   # => -25536
```

## module `Int32`

The range of a signed 32-bit integer.

### `MAX` (constant)

```kex
MAX : Int32
```

The largest Int32: 2147483647.



### `MIN` (constant)

```kex
MIN : Int32
```

The smallest Int32: -2147483648.



### `truncate`

```kex
truncate(n: Integer) -> Int32
```

Returns the low 32 bits of `n`, read as a signed number: arithmetic that wraps around. Unlike `to(Int32)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of Int32

**Examples**

```kex
Int32.truncate(2147483648)   # => -2147483648
```

## module `Int64`

The range of a signed 64-bit integer.

### `MAX` (constant)

```kex
MAX : Int64
```

The largest Int64: 9223372036854775807.



### `MIN` (constant)

```kex
MIN : Int64
```

The smallest Int64: -9223372036854775808.



### `truncate`

```kex
truncate(n: Integer) -> Int64
```

Returns the low 64 bits of `n`, read as a signed number: arithmetic that wraps around. Unlike `to(Int64)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of Int64

**Examples**

```kex
Int64.truncate(9223372036854775808)   # => -9223372036854775808
```

## module `UInt8`

The range of an unsigned 8-bit integer: `UInt8` is another name for `Byte`.

### `MAX` (constant)

```kex
MAX : UInt8
```

The largest UInt8: 255.



### `MIN` (constant)

```kex
MIN : UInt8
```

The smallest UInt8: 0.



### `truncate`

```kex
truncate(n: Integer) -> UInt8
```

Returns the low 8 bits of `n`: arithmetic that wraps around. Unlike `to(UInt8)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of UInt8

**Examples**

```kex
UInt8.truncate(300)   # => 44
```

## module `UInt16`

The range of an unsigned 16-bit integer.

### `MAX` (constant)

```kex
MAX : UInt16
```

The largest UInt16: 65535.



### `MIN` (constant)

```kex
MIN : UInt16
```

The smallest UInt16: 0.



### `truncate`

```kex
truncate(n: Integer) -> UInt16
```

Returns the low 16 bits of `n`: arithmetic that wraps around. Unlike `to(UInt16)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of UInt16

**Examples**

```kex
UInt16.truncate(65537)   # => 1
```

## module `UInt32`

The range of an unsigned 32-bit integer.

### `MAX` (constant)

```kex
MAX : UInt32
```

The largest UInt32: 4294967295.



### `MIN` (constant)

```kex
MIN : UInt32
```

The smallest UInt32: 0.



### `truncate`

```kex
truncate(n: Integer) -> UInt32
```

Returns the low 32 bits of `n`: arithmetic that wraps around. Unlike `to(UInt32)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of UInt32

**Examples**

```kex
UInt32.truncate(4294967297)   # => 1
```

## module `UInt64`

The range of an unsigned 64-bit integer.

### `MAX` (constant)

```kex
MAX : UInt64
```

The largest UInt64: 18446744073709551615.



### `MIN` (constant)

```kex
MIN : UInt64
```

The smallest UInt64: 0.



### `truncate`

```kex
truncate(n: Integer) -> UInt64
```

Returns the low 64 bits of `n`: arithmetic that wraps around. Unlike `to(UInt64)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of UInt64

**Examples**

```kex
UInt64.truncate(-1)   # => 18446744073709551615
```

## module `Byte`

The range of a `Byte`, Kex's unsigned 8-bit integer (also called `UInt8`).

### `MAX` (constant)

```kex
MAX : Byte
```

The largest Byte: 255.



### `MIN` (constant)

```kex
MIN : Byte
```

The smallest Byte: 0.



### `truncate`

```kex
truncate(n: Integer) -> Byte
```

Returns the low 8 bits of `n`: arithmetic that wraps around. Unlike `to(Byte)` it always answers, so truncate only what may overflow.

**Parameters**

  - `n` — any integer

**Returns**: `n`, cut to the range of Byte

**Examples**

```kex
Byte.truncate(300)   # => 44
```
