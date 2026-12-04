---
package: prelude
version: "0.4.0-rc.5-dev"
source: result.kex
title: Result
entities:
  - { kind: type, name: "Result" }
  - { kind: make, name: "Result<X, E>" }
  - { kind: make, name: "Result<_, E>" }
---

# Result

## type `Result<X, E>`

The outcome of an operation that can fail: `Ok(x)` on success, `Error(e)` on failure with a reason.

Use `Result` when the caller needs to know why something failed, and `Optional` when it only needs to know whether it did. `"12x".to(Integer)` returns `None`, while `Integer.parse("12x")` returns `Error(Trailing(12, "x"))`, which says where parsing stopped and on what.

**Examples**

```kex
Integer.parse("42").or(0)     # => 42
Integer.parse("4x").or(0)     # => 0

match Integer.parse(input) do
  Ok(n)    => IO.printLine("got ${n}")
  Error(e) => IO.printError("bad number: ${e.message}")
end
```

**Variants**

  - `Ok(X)`
  - `Error(E)`

Implements [`Functor`](algebra.md#trait-functor), [`Bindable`](algebra.md#trait-bindable), [`Monad`](algebra.md#trait-monad), [`Applicable`](algebra.md#trait-applicable), [`Showable`](showable.md#trait-showable).

### Functions

#### `ok?`

```kex
ok? -> Bool
```

Returns `true` when the result is `Ok`.

**Examples**

```kex
Ok(42).ok?         # => true
Error("!").ok?     # => false
```

_Counting successes_

```kex
inputs.map(~Integer.parse).count(~ok?)
```

#### `error?`

```kex
error? -> Bool
```

Returns `true` when the result is `Error`; the opposite of `ok?`.

**Examples**

```kex
Error("oops").error?   # => true
Ok(42).error?          # => false
```

#### `or`

```kex
or(_compute: (E -> X)) -> X
or(_compute: X) -> X
```

Returns the `Ok` value, or what `compute` answers from the error. `compute` runs only on an `Error`.

**Parameters**

  - `compute` — computes a value from the error

**Returns**: the `Ok` value, or `compute(e)`

**Examples**

```kex
Ok(1).or { |e| 0 }                  # => 1
Error("bad").or { |e| e.count }     # => 3
```

#### `map`

```kex
map(f: (X -> Y)) -> Result<Y, E>
```

Applies `f` to the `Ok` value. An `Error` is returned as it is, and `f` is not called.

**Parameters**

  - `f` — applied to the value on success

**Returns**: `Ok(f(x))`, or the original `Error`

**Examples**

```kex
Ok(2).map { |x| x * 3 }        # => Ok(6)
Error("oops").map { |x| x }    # => Error("oops")
```

_Converting a parsed value_

```kex
Integer.parse("21").map { |n| n * 2 }   # => Ok(42)
```

#### `into`

```kex
into(f: (X -> Result<Y, E>)) -> Result<Y, E>
```

Applies `f`, which itself returns a `Result`, and returns its result.

Use it to chain steps that can each fail. The first `Error` ends the chain and is what the chain returns.

**Parameters**

  - `f` — the next fallible step

**Returns**: the result of `f`, or the original `Error`

**Examples**

```kex
Ok(4).into { |x| x > 0 then Ok(x * 2) else Error("neg") }    # => Ok(8)
Ok(-4).into { |x| x > 0 then Ok(x * 2) else Error("neg") }   # => Error("neg")
```

_A pipeline where each stage may fail_

```kex
Integer.parse(raw)
  .into { |n| n > 0 then Ok(n) else Error("must be positive") }
  .into { |n| n < 65536 then Ok(n) else Error("out of range") }
```

#### `with`

```kex
with(other: Result<Y, E>, f: (X -> Y -> Z)) -> Result<Z, E>
```

Applies `f` to this success and `other`'s, or returns the first error. This is `Applicable`'s `with`.

**Parameters**

  - `other` — the second result
  - `f` — combines the two values

**Returns**: `Ok` the combined value, or the first `Error`

**Examples**

```kex
Ok(1).with(Ok(2)) { |a, b| a + b }           # => Ok(3)
Ok(1).with(Error("no")) { |a, b| a + b }     # => Error("no")
```

#### `optional`

```kex
optional -> X?
```

Converts the result to an `Optional`, dropping the error.

Use it when the caller only cares whether there is a value, or the code that follows works with optionals.

**Returns**: `Just` of the `Ok` value, or `None`

**Examples**

```kex
Ok(42).optional          # => Just(42)
Error("oops").optional   # => None
```

_Keeping only the values that parsed_

```kex
["1", "x", "3"]
  .map { |s| Integer.parse(s).optional }
  .filter(~set?)
  .map { |o| o.or(0) }    # => [1, 3]
```

#### `mapError`

```kex
mapError(f: (E -> F)) -> Result<X, F>
```

Applies `f` to the error and leaves a success alone; `map` for the error side.

**Parameters**

  - `f` — applied to the error

**Returns**: the same `Ok`, or `Error(f(e))`

**Examples**

```kex
Error(404).mapError { |code| "HTTP ${code}" }   # => Error("HTTP 404")
Ok(1).mapError { |code| "HTTP ${code}" }        # => Ok(1)
```

#### `error`

```kex
error -> E?
```

Returns the error wrapped in `Just`, or `None` for a success; the counterpart of `optional`.

**Returns**: the error, or `None`

**Examples**

```kex
Error("bad").error   # => Just("bad")
Ok(1).error          # => None
```

#### `filter`

```kex
filter(error: E, pred: (X -> Bool)) -> Result<X, E>
```

Keeps a success only when `pred` accepts its value, and turns it into `Error(error)` otherwise. An `Error` stays as it is.

**Parameters**

  - `pred` — the test the value must pass
  - `error` — the error for a value that fails it

**Returns**: the same result, or `Error(error)`

**Examples**

```kex
Ok(4).filter("not even") { |n| n.even? }          # => Ok(4)
Ok(3).filter("not even") { |n| n.even? }          # => Error("not even")
Error("bad").filter("not even") { |n| n.even? }   # => Error("bad")
```

#### `recover`

```kex
recover(f: (E -> Result<X, F>)) -> Result<X, F>
```

Tries `f` on an error, which may succeed or fail in turn; a success is left alone. The error-side counterpart of `into`.

**Parameters**

  - `f` — the recovery step

**Returns**: the same success, or what `f` returns

**Examples**

```kex
Error("missing").recover { |e| Ok(0) }    # => Ok(0)
Error("missing").recover { |e| Error("still ${e}") }   # => Error("still missing")
Ok(1).recover { |e| Ok(0) }               # => Ok(1)
```

### On `Result<_, E>`

Makes `Result` a `Functor`, `Bindable`, `Monad` and `Applicable` over its success value, with the error type `E` fixed. The `map` and `into` above are the ones these traits use.

#### `wrap` (from Monad, Applicable)

```kex
wrap(value: Y) -> Result<Y, E>
```

Returns `Ok(value)`. This is `Monad`'s `wrap`.

**Parameters**

  - `value` — the success value

**Returns**: `Ok(value)`

**Examples**

```kex
Result.wrap(1)   # => Ok(1)
```

### From [`Showable`](showable.md#trait-showable)

  - [`to`](showable.md#showable-to) — 

### Defined in other modules

  - [Showable](showable.md#make-result): [`showValue`](showable.md#result-showvalue)
