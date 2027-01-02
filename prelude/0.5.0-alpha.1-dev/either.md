---
package: prelude
version: "0.5.0-alpha.1-dev"
source: either.kex
title: Either
entities:
  - { kind: type, name: "Either" }
  - { kind: make, name: "Either<L, R>" }
---

# Either

## type `Either<L, R>`

One of two values, of possibly different types: `Left(l)` or `Right(r)`.

Neither side means failure, as `Error` does in a `Result`. Use `Either` for a value that can take one of two shapes.

**Examples**

```kex
type Id = Either<Integer, String>

let describe(id: Id) -> String do
  match id do
    Left(n)  => "numeric id ${n}"
    Right(s) => "slug id ${s}"
  end
end
```

**Variants**

  - `Left(L)`
  - `Right(R)`

### Functions

#### `either`

```kex
either(onLeft: (L -> A), onRight: (R -> A)) -> A
```

Applies `onLeft` to a `Left` or `onRight` to a `Right` and returns the result.

Use it to turn an `Either` into one value without a `match`. Both functions return the same type `A`.

**Parameters**

  - `onLeft` — applied to a `Left`
  - `onRight` — applied to a `Right`

**Returns**: whichever branch ran

**Examples**

```kex
Left(2).either(~showValue, ~upperCase)       # => "2"
Right("ok").either(~showValue, ~upperCase)   # => "OK"
```

_Collapsing an id to text_

```kex
let render(id: Either<Integer, String>) -> String do
  id.either({ |n| "#${n}" }, { |slug| slug })
end
```

#### `left?`

```kex
left? -> Bool
```

Returns `true` for a `Left`.

**Examples**

```kex
Left(1).left?    # => true
Right(1).left?   # => false
```

#### `right?`

```kex
right? -> Bool
```

Returns `true` for a `Right`; the opposite of `left?`.

**Examples**

```kex
Right(1).right?   # => true
Left(1).right?    # => false
```
