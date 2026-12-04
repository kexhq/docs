---
package: prelude
version: "0.4.0-rc.5-dev"
source: errorable.kex
title: Errorable
entities:
  - { kind: trait, name: "Errorable" }
---

# Errorable

## trait `Errorable`

`Errorable`: the trait for error values that carry a message.

An error type implements it by supplying `message`. A handler that only needs to show or log the error can then take any `Errorable`.

```kex
foul report(e: Errorable) -> Void do
  IO.printError("error: ${e.message}")
end
```

Implemented by [`ParseError<T>`](number.md#make-parseerror), [`TimeError`](time.md#make-timeerror).

### Required functions

#### `message`

```kex
message -> String
```

Returns a description of what went wrong, written for a person to read.

To decide what to do about an error, match on its type or fields; the wording of the message may change.

**Returns**: the failure message

**Examples**

```kex
IO.printError("error: ${e.message}")
```


