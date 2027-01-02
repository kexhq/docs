---
package: prelude
version: "0.5.0-alpha.1-dev"
source: showable.kex
title: Showable
entities:
  - { kind: trait, name: "Inspectable" }
  - { kind: trait, name: "Showable" }
  - { kind: make, name: "Inspectable" }
  - { kind: make, name: "Showable" }
  - { kind: make, name: "String" }
  - { kind: make, name: "Optional<Showable>" }
  - { kind: make, name: "Result<X, E>" }
  - { kind: function, name: "inspected" }
  - { kind: function, name: "inspect" }
---

# Showable

## trait `Inspectable`

Types that can be written out structurally, for debugging.

The output shows how the value is built: strings in quotes, `Just(...)` around an optional. Use `Showable` for text meant for users.

Every type is inspectable, so `inspected` and `IO.inspect` work on any value. A type that wants a different rendering overrides `inspectValue`.

```kex
[1, 2].inspected       # => "[1, 2]"
Just("hi").inspected   # => "Just(\"hi\")"
```

Implemented by [`Binary`](binary.md#make-binary), [`Date`](date.md#make-date), [`DateTime`](date_time.md#make-datetime), [`Period`](period.md#make-period), [`Time`](time.md#make-time), [`URI`](uri.md#make-uri), [`URL`](uri.md#make-url), [`Headers`](net/http.md#make-headers).

### Provided functions

#### `inspectValue`

```kex
inspectValue(colors: Bool) -> String
```

Writes the value structurally, with ANSI colors when `colors` is true.

`inspected` and `IO.inspect` call it with the console's color setting. Call it directly only to force colors on or off.

**Parameters**

  - `colors` — whether to include ANSI color escapes

**Returns**: the rendered value

**Examples**

```kex
[1, 2].inspectValue(false)   # => "[1, 2]"
```



## trait `Showable`

Types with a short text form for users.

Interpolation, printing and `to(String)` use `Showable`. A string on its own shows without quotes, `Just(x)` and `Ok(x)` as `x`, and `None` as nothing. What a value holds (the elements of a list, tuple or map, a record's fields, a constructor's payload) is written as it inspects, strings in quotes. Use `Inspectable` to see a value's whole structure.

```kex
"hello".showValue            # => "hello"
Just("hello").showValue      # => "hello"
Error("no").showValue        # => "Error(\"no\")"
["a", "b"].showValue         # => "[\"a\", \"b\"]"
```

Implemented by [`Binary`](binary.md#make-binary), [`Complex`](complex.md#make-complex), [`Date`](date.md#make-date), [`DateTime`](date_time.md#make-datetime), [`Port`](net.md#make-port), [`Period`](period.md#make-period), [`Crash`](process.md#make-crash), [`Rational`](rational.md#make-rational), [`Regex`](regex.md#make-regex), [`String`](#make-string), [`Optional<Showable>`](#make-optional-showable), [`Result<X, E>`](#make-result), [`Time`](time.md#make-time), [`TimeError`](time.md#make-timeerror), [`Measure<D>`](units.md#make-measure), [`URI`](uri.md#make-uri), [`URL`](uri.md#make-url), [`Queue<A>`](data/queue.md#make-queue), [`Set<A>`](data/set.md#make-set), [`Stack<A>`](data/stack.md#make-stack), [`UnorderedSet<A>`](data/unordered_set.md#make-unorderedset), [`Headers`](net/http.md#make-headers), [`Net.Socket.TCP.Endpoint`](net/socket/tcp.md#make-net-socket-tcp-endpoint), [`Net.Socket.UDP.Endpoint`](net/socket/udp.md#make-net-socket-udp-endpoint).

### Provided functions

#### `showValue`

```kex
showValue -> String
```

Returns the value's text for users.

Implement it for a type whose useful text differs from its structure. Leave out ANSI styling: the text also goes to files and logs.

**Returns**: the display text

#### `to`

```kex
to(String) -> String?
```



## extends `String`

More functions for [`String`](string.md#make-string), added by this module.

Implements [`Showable`](#trait-showable).

A String is its own text. It is valid UTF-8 wherever it came from: files, sockets and the rest check as they read. The default above checked again on every show, as long as the String.

### `showValue` (from Showable)

```kex
showValue -> String
```

## extends `Optional<Showable>`

More functions for [`Optional`](optional.md#type-optional), added by this module.

Implements [`Showable`](#trait-showable).

An `Optional` on its own shows what it holds, and `None` shows as nothing: `Just("a")` shows as `a`. Inside another value it is written as it inspects, `[Just("a")]`.

### `showValue` (from Showable)

```kex
showValue -> String
```

## extends `Result<X, E>`

More functions for [`Result`](result.md#type-result), added by this module.

Implements [`Showable`](#trait-showable).

Showing a `Result` shows what it carries, so `Ok(42)` shows as `42`, but an `Error` keeps its marker: `Error(Bad("x"))`. Without it a failure and a success would print alike. Its payload is written as it inspects, as everything a value holds is, so a String in it keeps its quotes.

### `showValue` (from Showable)

```kex
showValue -> String
```

## function `inspected`

```kex
inspected(value: Inspectable) -> String
```

Returns the structural text of any value, the form the REPL echoes.

To print a value in the middle of a pipeline, use `inspect` instead.

**Parameters**

  - `value` — any value

**Returns**: its rendered form

**Examples**

```kex
[1, 2].inspected            # => "[1, 2]"
{ a: 1 }.inspected          # => "{ a: 1 }"
{ "a": 1 }.inspected        # => "{ \"a\": 1 }"
Just("hi").inspected        # => "Just(\"hi\")"
```

_Putting a rendering into a message_

```kex
IO.printError("unexpected value: ${value.inspected}")
```

## function `inspect`

```kex
inspect(value: A) -> A
```

Prints `value` and its type to stderr and returns `value` unchanged, so it can go anywhere in a pipeline. The same as `IO.inspect`.

**Parameters**

  - `value` — the value to show

**Returns**: the same value, unchanged

**Examples**

```kex
[1, 2, 3, 4].map { |n| n * 3 }.inspect.filter(~even?)
# stderr: [3, 6, 9, 12] : [Integer]
# => [6, 12]
```
