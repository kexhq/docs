---
package: prelude
version: "0.4.0-rc.6-dev"
source: validation.kex
title: Validation
entities:
  - { kind: module, name: "Validation" }
---

# Validation

## module `Validation`

Checks that report every failure, not only the first.

Nothing here is in scope until `using Validation`.

```kex
using Validation

Valid(1).mapWith(Invalid(["b"])) { |a, b| a + b }   # => Invalid(["b"])
```



## type `Validation<T, E>`

The outcome of several independent checks: `Valid` with the value, or `Invalid` with every failure. Combining +Result+s stops at the first error; combining +Validation+s with `mapWith` collects all of them, so a form or a config file can report every problem at once:

```kex
let checkedName(name: String) -> Validation<String, String> do
  return name.empty? then Invalid(["name is empty"]) else Valid(name)
end

checkedName("").mapWith(checkedEmail("x")) do |n, e|
  Signup { name: n, email: e }
end
# => Invalid(["name is empty", "email has no @"])
```

`Validation` is `Applicable` but not a `Monad`. A chained step needs the previous value, which a failure does not have, so chaining could only stop at the first failure.

**Variants**

  - `Valid(T)`
  - `Invalid([E])`

Implements [`Functor`](algebra.md#trait-functor), [`Applicable`](algebra.md#trait-applicable).

### Functions

#### `map`

```kex
map(f: (X -> Y)) -> Validation<Y, E>
```

Applies `f` to the value when valid, and leaves the failures of an `Invalid` as they are.

**Parameters**

  - `f` — applied to a valid value

**Returns**: `Valid(f(x))`, or the same failures

**Examples**

```kex
Valid(2).map { |n| n * 10 }   # => Valid(20)
```

#### `mapWith`

```kex
mapWith(other: Validation<Y, E>, f: (X -> Y -> Z)) -> Validation<Z, E>
```

Applies `f` to this value and `other`'s when both are valid. Otherwise it returns the failures of both, this one's first. This is `Applicable`'s `mapWith`.

**Parameters**

  - `other` — the second validation
  - `f` — combines the two values

**Returns**: `Valid` the combined value, or every failure

**Examples**

```kex
Valid(1).mapWith(Valid(2)) { |a, b| a + b }                   # => Valid(3)
Invalid(["a"]).mapWith(Invalid(["b"])) { |a, b| a + b }       # => Invalid(["a", "b"])
```

#### `to`

```kex
to(Result) -> Result<X, [E]>
```

Converts to a `Result`: `Ok` with the value, or `Error` with the list of failures.

**Returns**: the value, or every failure

**Examples**

```kex
Invalid(["a", "b"]).to(Result)   # => Error(["a", "b"])
```

### On `Validation<_, E>`

#### `wrap` (from Applicable)

```kex
wrap(value: Y) -> Validation<Y, E>
```

Returns `Valid(value)`. This is `Applicable`'s `wrap`.

**Parameters**

  - `value` — the value

**Returns**: `Valid(value)`

**Examples**

```kex
Validation.wrap(1)   # => Valid(1)
```

## module `Validation.Validation`

The type's own functions: `Validation.Validation.wrap`, or `Validation.wrap` under `using Validation`.

### `wrap`

```kex
wrap(value: Y) -> Validation<Y, E>
```

Returns `Valid(value)`, the same as `Applicable`'s `wrap`.

**Parameters**

  - `value` — the value

**Returns**: `Valid(value)`

**Examples**

```kex
Validation.wrap(1)   # => Valid(1)
```
