---
package: prelude
version: "0.4.0-rc.6-dev"
source: conversion.kex
title: Conversion
entities:
  - { kind: function, name: "to" }
---

# Conversion

## function `to`

```kex
to(value: A, t: Type<T>) -> T?
to(value: A, t: Type<T>, radix: Integer) -> T?
```

Converts `value` to the type `t`, or `None` if it cannot be represented.

Pass the type name itself as `t`: `String`, `Integer`, `Float`, `List`. Conversion to `String` uses `showValue`, so it works for every value.

Most failed conversions need no explanation, so `to` returns an `Optional`. When you need to know where a parse gave up and on what, use `Integer.parse` or `Float.parse`, which return a `Result` with a `NumberParseError`.

**Parameters**

  - `t` — the target type

**Returns**: the converted value, or `None`

**Examples**

_Numbers and strings_

```kex
42.to(String)        # => Just("42")
"42".to(Integer)     # => Just(42)
"4x".to(Integer)     # => None
"3.5".to(Float)      # => Just(3.5)
```

_Closing the conversion immediately_

```kex
let port = env.get("PORT").into { |s| s.to(Integer) }.or(8080)
```
