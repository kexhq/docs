---
package: prelude
version: "0.4.0-rc.5-dev"
source: optional.kex
title: Optional
entities:
  - { kind: type, name: "Optional" }
  - { kind: make, name: "Optional<X>" }
---

# Optional

## type `Optional<X>`

An optional value: `Just(x)` carries a value, `None` says there is none.

`X?` is shorthand for `Optional<X>` and is the usual spelling. Kex has no `null`; a function that may have nothing to return returns an `Optional`, and the caller has to decide what happens when it is empty. Usually that is an `.or(default)` at the end of a chain.

When a default is not enough, match on the two cases:

**Examples**

```kex
let names = ["ada", "grace"]
names.first.or("nobody")        # => "ada"
names.at(9).or("nobody")        # => "nobody"
names.first.map(~upperCase)     # => Just("ADA")
```

```kex
match config.get("port") do
  Just(port) => IO.printLine("listening on ${port}")
  None       => IO.printLine("no port configured")
end
```

**Variants**

  - `Just(X)`
  - `None`

Implements [`Blankable`](blankable.md#trait-blankable), [`Functor`](algebra.md#trait-functor), [`Bindable`](algebra.md#trait-bindable), [`Monad`](algebra.md#trait-monad), [`Applicable`](algebra.md#trait-applicable), [`Showable`](showable.md#trait-showable).

### Functions

#### `set?`

```kex
set? -> Bool
```

Returns `true` when a value is present.

**Examples**

```kex
Just(42).set?   # => true
None.set?       # => false
```

_Guarding on presence_

```kex
let cached = lookup(key)
if cached.set?
  IO.printLine("hit")
end
```

#### `none?`

```kex
none? -> Bool
```

Returns `true` when there is no value; the opposite of `set?`.

**Examples**

```kex
None.none?       # => true
Just(42).none?   # => false
```

_Reporting a missing entry_

```kex
if config.get("host").none?
  IO.printError("host is required")
end
```

#### `or`

```kex
or(_compute: Block<X>) -> X
or(_compute: X) -> X
```

Returns the wrapped value, or what `compute` answers when there is none. `compute` runs only on `None`, so the default may be costly to build or have effects, which a plain default, evaluated first, cannot.

**Parameters**

  - `compute` — computes the default

**Returns**: the wrapped value, or what `compute` answers

**Examples**

```kex
Just(1).or { 0 }   # => 1
None.or { 0 }      # => 0
```

_A default worth computing only when needed_

```kex
cache.get(key).or { expensiveLookup(key) }
```

#### `map` (from Functor)

```kex
map(f: (X -> Y)) -> Y?
```

Applies `f` to the wrapped value and wraps the result. On `None`, `f` is not called and `None` is returned.

**Parameters**

  - `f` — applied to the value when present

**Returns**: `Just(f(x))`, or `None`

**Examples**

```kex
Just(2).map { |x| x * 3 }   # => Just(6)
None.map { |x| x * 3 }      # => None
```

_Transforming before supplying a default_

```kex
["ada"].first.map(~upperCase).or("ANON")   # => "ADA"
[].first.map(~upperCase).or("ANON")        # => "ANON"
```

#### `into` (from Bindable, Monad)

```kex
into(f: (X -> Y?)) -> Y?
```

Applies `f`, which itself returns an optional, and returns its result.

Use it for a step that can come up empty: `map` would give a nested `Just(Just(x))`. Once a step returns `None`, the later steps do not run.

**Parameters**

  - `f` — the next optional-returning step

**Returns**: the result of `f`, or `None`

**Examples**

```kex
Just(4).into { |x| x > 0 then Just(x * 2) else None }   # => Just(8)
Just(-4).into { |x| x > 0 then Just(x * 2) else None }  # => None
None.into { |x| Just(x * 2) }                           # => None
```

_Chaining lookups that may each come up empty_

```kex
users.get(id)
  .into { |user| user.address }
  .into { |address| address.postcode }
  .or("unknown")
```

#### `with` (from Applicable)

```kex
with(other: Y?, f: (X -> Y -> Z)) -> Z?
```

Applies `f` to this value and `other`'s when both are present, and returns `None` otherwise. This is `Applicable`'s `with`.

**Parameters**

  - `other` — the second optional
  - `f` — combines the two values

**Returns**: `Just` the combined value, or `None`

**Examples**

```kex
Just(1).with(Just(2)) { |a, b| a + b }   # => Just(3)
Just(1).with(None) { |a, b| a + b }      # => None
```

#### `wrap` (from Monad, Applicable)

```kex
wrap(value: Y) -> Y?
```

Returns `Just(value)`. This is `Monad`'s `wrap`.

**Parameters**

  - `value` — the value to wrap

**Returns**: `Just(value)`

**Examples**

```kex
Optional.wrap(1)   # => Just(1)
```

#### `filter`

```kex
filter(pred: (X -> Bool)) -> X?
```

Keeps the value only when `pred` accepts it, and returns `None` otherwise.

**Parameters**

  - `pred` — the test the value must pass

**Returns**: the value, or `None`

**Examples**

```kex
Just(4).filter { |n| n.even? }   # => Just(4)
Just(3).filter { |n| n.even? }   # => None
```

#### `result`

```kex
result(error: E) -> Result<X, E>
```

Converts to a `Result`, with `error` standing in for a missing value: the counterpart of `Result`'s `optional`.

**Parameters**

  - `error` — the error when there is no value

**Returns**: `Ok` of the value, or `Error(error)`

**Examples**

```kex
Just(1).result("missing")   # => Ok(1)
None.result("missing")      # => Error("missing")
```

_Turning a lookup into a step of a +Result+ chain_

```kex
ENV.get("PORT").result("PORT is not set").into { |raw| Integer.parse(raw).mapError(~message) }
```

### From [`Showable`](showable.md#trait-showable)

  - [`to`](showable.md#showable-to) — 

### Defined in other modules

  - [Blankable](blankable.md#make-optional): [`blank?`](blankable.md#optional-blank?)
  - [Showable](showable.md#make-optional-showable): [`showValue`](showable.md#optional-showable-showvalue)
