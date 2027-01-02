---
package: prelude
version: "0.5.0-alpha.1-dev"
source: algebra.kex
title: Algebra
entities:
  - { kind: trait, name: "Semigroup" }
  - { kind: trait, name: "Monoid" }
  - { kind: trait, name: "Group" }
  - { kind: make, name: "Integer" }
  - { kind: make, name: "String" }
  - { kind: make, name: "[A]" }
  - { kind: trait, name: "Functor" }
  - { kind: trait, name: "Applicable" }
  - { kind: trait, name: "Monad" }
  - { kind: module, name: "Algebra" }
---

# Algebra

Algebraic structures, in two lines that each build on the one before:

```kex
Semigroup   combine values associatively
└ Monoid    ... with a neutral identity
  └ Group   ... where every value has an inverse

Functor      map over a container's values
└ Applicable ... make one from a value, combine two
  └ Monad    ... chain steps that each make one
```

A trait that builds on another requires it (`trait Monoid, require: Semigroup`): a type implementing `Monoid` implements `Semigroup` too, and defines what both require; a function bound by `Monoid` may call `combine`. So `make Integer, implement: Group` is all a group needs.

Integers, strings and lists are all monoids, so one `repeat` serves all three:

```kex
"ab".repeat(3)   # => "ababab"
[1].repeat(2)    # => [1, 1]
5.repeat(3)      # => 15
```

`Ordering` and `Comparable` are in `comparable.kex`.

## trait `Semigroup`

Types whose values combine associatively.

Every `Monoid` is one, so it is implemented by the types listed there.

### Required functions

#### `combine`

```kex
combine(other: This) -> This
```

Combines this value with `other`.

It must be associative: `a.combine(b).combine(c)` must equal `a.combine(b.combine(c))`.

**Parameters**

  - `other` — the value to combine with

**Returns**: the combined value

**Examples**

```kex
5.combine(3)          # => 8
"ab".combine("cd")    # => "abcd"
[1].combine([2])      # => [1, 2]
```

_Folding a list of values into one_

```kex
parts.reduce(String.identity) { |acc, s| acc.combine(s) }
```



## trait `Monoid`

A `Semigroup` with a neutral element.

Implemented by `Integer` and `Rational` (addition), `String` and `List` (concatenation), `Map` (merge), `Set` and `UnorderedSet` (union), `Stack`, `Queue`, and `Ordering`, where the first decision that is not `Equal` wins.

Implemented by [`String`](#make-string), [`[A]`](#make-list), [`Ordering`](comparable.md#make-ordering), [`Map<K, V>`](map.md#make-map), [`Queue<A>`](data/queue.md#make-queue), [`Set<A>`](data/set.md#make-set), [`Stack<A>`](data/stack.md#make-stack), [`UnorderedSet<A>`](data/unordered_set.md#make-unorderedset).

### Required functions

#### `identity`

```kex
identity -> This
```

Returns the neutral element: combining it with any value, on either side, gives that value back.

**Returns**: the identity

**Examples**

```kex
Integer.identity   # => 0
String.identity    # => ""
```

### Provided functions

#### `repeat`

```kex
repeat(n: Integer) -> This
```

Combines this value with itself `n` times.

Zero or a negative `n` gives the identity: `""` for a string, `0` for an integer, `[]` for a list. For strings, this is Ruby's `*`.

**Parameters**

  - `n` — how many copies to combine

**Returns**: the repeated value

**Examples**

```kex
"ab".repeat(3)   # => "ababab"
[1].repeat(2)    # => [1, 1]
5.repeat(3)      # => 15
"x".repeat(0)    # => ""
```

_Drawing a separator line_

```kex
IO.printLine("-".repeat(40))
```



## trait `Group`

A `Monoid` in which every value has an inverse that combines with it to give the identity.

Implemented by `Integer` and `Rational`, where the inverse is negation.

Implemented by [`Integer`](#make-integer), [`Rational`](rational.md#make-rational).

### Required functions

#### `inverse`

```kex
inverse -> This
```

Returns the value that combines with this one to give the identity.

**Returns**: the inverse

**Examples**

```kex
5.inverse             # => -5
5.combine(5.inverse)  # => 0
```



## extends `Integer`

More functions for [`Integer`](integer.md#make-integer), added by this module.

Implements [`Group`](#trait-group).

Makes `Integer` a `Monoid` and a `Group` under addition.

### `identity`

Returns `0`, the neutral element for addition.

**Returns**: `Integer` — zero

**Examples**

```kex
Integer.identity   # => 0
```

### `combine`

```kex
combine(other: This) -> This
```

Returns the sum of this integer and `other`.

**Parameters**

  - `other` — the integer to add

**Returns**: the sum

**Examples**

```kex
5.combine(3)   # => 8
```

### `inverse` (from Group)

```kex
inverse -> This
```

Returns this integer negated, its additive inverse.

**Returns**: the negation

**Examples**

```kex
5.inverse    # => -5
(-5).inverse # => 5
```

## extends `String`

More functions for [`String`](string.md#make-string), added by this module.

Implements [`Monoid`](#trait-monoid).

Makes `String` a `Monoid` under concatenation.

### `identity` (from Monoid)

```kex
identity -> String
```

Returns `""`, the neutral element for concatenation.

**Returns**: the empty string

**Examples**

```kex
String.identity   # => ""
```

### `combine`

```kex
combine(other: This) -> This
```

Returns this string followed by `other`.

**Parameters**

  - `other` — the string to append

**Returns**: the concatenation

**Examples**

```kex
"ab".combine("cd")   # => "abcd"
```

## extends `[A]`

More functions for [`List`](list.md#type-list), added by this module.

Implements [`Monoid`](#trait-monoid).

Makes lists a `Monoid` under concatenation.

### `identity` (from Monoid)

```kex
identity -> This
```

Returns `[]`, the neutral element for concatenation.

**Returns**: the empty list

**Examples**

```kex
[1, 2].identity   # => []
```

### `combine`

```kex
combine(other: This) -> This
```

Returns this list followed by `other`.

**Parameters**

  - `other` — the list to append

**Returns**: the concatenation

**Examples**

```kex
[1].combine([2, 3])   # => [1, 2, 3]
```

_Flattening a list of lists_

```kex
groups.reduce([]) { |acc, g| acc.combine(g) }
```

## trait `Functor<F>`

Containers whose values can be transformed while the container keeps its shape: a list's elements, an optional's value, a result's success. The trait ranges over the container type, so a function written once works on any of them:

```kex
let bumped(F is Functor => xs: F<Integer>) -> F<Integer> = xs.map { |x| x + 1 }

bumped([1, 2])     # => [2, 3]
bumped(Just(1))    # => Just(2)
bumped(Ok(1))      # => Ok(2)
```

Implemented by `List`, `Optional` and `Result`, where an error is left as it is.

### Required functions

#### `map`

```kex
map(f: F<A>) -> (A -> B) -> F<B>
```

Applies `f` to each value the container holds, keeping its shape.

**Parameters**

  - `f` — the transformation

**Returns**: the container of results



## trait `Applicable<F>`

A `Functor` whose containers can be made from one plain value with `wrap`, and whose values can be combined with another container's when neither depends on the other. `mapWith` applies a function to the values of both. A list combines every pair. An `Optional` or a `Result` combines the two values or returns the first failure. A `Validation` combines the values or collects every failure, which suits checking several independent inputs.

```kex
[1, 2].mapWith([10, 20]) { |a, b| a + b }       # => [11, 21, 12, 22]
Just(1).mapWith(Just(2)) { |a, b| a + b }       # => Just(3)
name.checked.mapWith(email.checked) do |n, e|
  Signup { name: n, email: e }                  # every failed check, or a Signup
end
```

Generic code calls `wrap` through the type parameter, as `F.wrap(x)`; for a concrete type, `List.wrap(1)` is `[1]`, `Optional.wrap(1)` is `Just(1)` and `Result.wrap(1)` is `Ok(1)`. `Algebra.traverse` and `Algebra.sequence` work with any of them.

Implemented by `List`, `Optional`, `Result` and `Validation`.

Implemented by [`Validation<_, E>`](validation.md#make-validation-_).

### Required functions

#### `wrap`

```kex
wrap(value: A) -> F<A>
```

Returns the container holding only `value`.

**Parameters**

  - `value` — the value to hold

**Returns**: the container

#### `mapWith`

```kex
mapWith(other: F<A>, f: F<B>) -> (A -> B -> C) -> F<C>
```

Applies `f` to this container's values and `other`'s.

**Parameters**

  - `other` — the other container
  - `f` — combines one value from each

**Returns**: the results



## trait `Monad<F>`

An `Applicable` container whose values can each produce another container of the same kind, flattened into one: the chaining step of a list, an optional or a result.

```kex
let incremented(M is Monad => xs: M<Integer>) -> M<Integer> = xs.into { |x| M.wrap(x + 1) }

incremented([1, 2])   # => [2, 3]
incremented(Just(1))  # => Just(2)
```

Implemented by `List`, `Optional` and `Result`, where an error is left as it is.

Implemented by [`[X]`](list.md#make-list), [`Optional<X>`](optional.md#make-optional), [`Result<_, E>`](result.md#make-result-_).

### Required functions

#### `into`

```kex
into(f: F<A>) -> (A -> F<B>) -> F<B>
```

Applies `f` to each value and joins the containers it returns.

**Parameters**

  - `f` — the step

**Returns**: the joined result



## module `Algebra`

Functions written once over `Applicable`, for any container that implements it: a `List`, `Optional`, `Result` or `Validation`.

### `traverse`

```kex
traverse(xs: [A], f: (A -> F<B>)) -> F<[B]>
```

Applies `f` to every element and gathers the results into one container. If any step fails, the result is a failure: the first one for an `Optional` or `Result`, all of them for a `Validation`.

**Parameters**

  - `xs` — the elements
  - `f` — the step for one element

**Returns**: the results, gathered

**Examples**

```kex
Algebra.traverse(["1", "2"]) { |s| s.to(Integer) }   # => Just([1, 2])
Algebra.traverse(["1", "x"]) { |s| s.to(Integer) }   # => None
```

### `sequence`

```kex
sequence(xs: [F<A>]) -> F<[A]>
```

Turns a list of containers into one container of a list; `traverse` with nothing to apply.

**Parameters**

  - `xs` — the containers

**Returns**: their values, gathered

**Examples**

```kex
Algebra.sequence([Ok(1), Ok(2)])           # => Ok([1, 2])
Algebra.sequence([Ok(1), Error("no")])     # => Error("no")
```
