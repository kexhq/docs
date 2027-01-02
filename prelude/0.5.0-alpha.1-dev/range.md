---
package: prelude
version: "0.5.0-alpha.1-dev"
source: range.kex
title: Range
entities:
  - { kind: type, name: "Range" }
  - { kind: trait, name: "Discrete" }
  - { kind: make, name: "Integer" }
  - { kind: make, name: "Char" }
  - { kind: make, name: "Range<A>" }
  - { kind: make, name: "Range<Integer>" }
---

# Range

## type `Range<A>`

A span between two bounds, written `(1..10)` or `('a'..'z')`.

Both ends are included. A range holds only its endpoints (and a step), so a large one costs nothing until you enumerate it. Integer and character ranges can be enumerated. A Float range such as `(-1.0..1.0)` is a pair of bounds, useful for `contains?` or random sampling, and cannot be enumerated. A range whose lower end is above its upper end is empty, so `(1..count).each` does nothing when `count` is 0.

```kex
(1..5).items          # => [1, 2, 3, 4, 5]
(1..5).sum            # => 15
5.in?(1..10)          # => true
('a'..'e').items      # => ['a', 'b', 'c', 'd', 'e']
```

To count down or by another step, use `by` or `Integer.downTo`:

```kex
(1..10).by(2).items   # => [1, 3, 5, 7, 9]
(10..1).by(-3).items  # => [10, 7, 4, 1]
10.downTo(8).items    # => [10, 9, 8]
(1..4).reverse.items  # => [4, 3, 2, 1]
```

A range of Integers or Chars (a `Discrete` type) is `Enumerable`, so it answers `sortBy`, `groupBy`, `windows` and the rest, as lists. A Float range has only `contains?`. Use `items` to get the elements as a list.

```kex
(1..10).items.filter(~even?)   # => [2, 4, 6, 8, 10]
(1..3).items.each { |n| IO.printLine(n) }
```

Implements [`Enumerable<A>`](enumerable.md#trait-enumerable).

### Functions

Functions every range has, Float ranges included.

#### `contains?` (from Enumerable)

```kex
contains?(value: A) -> Bool
```

Returns `true` when `value` lies between the endpoints, both included.

A range with the default step only compares `value` with the endpoints, so this is cheap for any size of range and works for a `Float` range. A range whose lower end is above its upper end contains nothing. A stepped range contains only the values its step reaches.

**Parameters**

  - `value` — the value to test

**Returns**: `true` when the value is in range

**Examples**

```kex
(1..10).contains?(5)          # => true
(1..10).contains?(11)         # => false
(0.0..1.0).contains?(0.25)    # => true
('a'..'f').contains?('c')     # => true
(1..10).by(3).contains?(7)    # => true
(1..10).by(3).contains?(8)    # => false
```

#### `reduce` (from Enumerable)

```kex
reduce(acc: B, f: (B -> A -> B)) -> B
```

Folds over the range's elements in order.

The `Enumerable` functions are built on it. Compiled, an integer range is counted without building the list of its elements.

**Parameters**

  - `acc` — the initial accumulator
  - `f` — combines the accumulator with each element

**Returns**: the final accumulator

**Examples**

```kex
(1..4).reduce(0) { |sum, n| sum + n }   # => 10
```

#### `each` (from Enumerable)

```kex
each(f: (A -> Void)) -> Void
```

Calls `f` with each element in order, for its side effects.

**Parameters**

  - `f` — called with each element

**Examples**

```kex
(1..3).each { |n| IO.printLine(n) }
```

#### `map` (from Enumerable)

```kex
map(f: (A -> B)) -> [B]
```

Returns a list of `f` applied to each element, in order.

**Parameters**

  - `f` — the transformation

**Returns**: the results, as a list

**Examples**

```kex
(1..3).map { |n| n * n }   # => [1, 4, 9]
```

#### `by`

```kex
by(step: Integer) -> Range<A>
```

Returns the range counted by `step` from its first endpoint towards its last.

A negative step counts down, and a range whose end lies the other way from its start is empty. The last endpoint is included only when the step lands on it.

A step of 0 is a run-time error. `by` on a `Float` range is a type error.

**Parameters**

  - `step` — the distance between consecutive elements

**Returns**: the stepped range

**Examples**

```kex
(1..10).by(2).items      # => [1, 3, 5, 7, 9]
(10..1).by(-1).items     # => [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
(1..10).by(-1).items     # => []
('a'..'g').by(3).items   # => ['a', 'd', 'g']
```

#### `items` (from Enumerable)

```kex
items -> [A]
```

Returns the range's elements as a list.

This builds the whole list, so it costs memory for a very large range.

**Returns**: the elements, in the range's order

**Examples**

```kex
(1..3).items      # => [1, 2, 3]
('a'..'c').items  # => ['a', 'b', 'c']
```

_Building a lookup table_

```kex
(1..12).items.map { |m| (m, monthName(m)) }
```

#### `first`

```kex
first -> A?
```

Returns the first element, or `None` for an empty range.

**Returns**: the first element, or `None`

**Examples**

```kex
(3..7).first   # => Just(3)
```

#### `second`

```kex
second -> A?
```

Returns the second element, or `None` when the range is shorter than two.

**Returns**: the second element, or `None`

**Examples**

```kex
(3..7).second   # => Just(4)
```

#### `third`

```kex
third -> A?
```

Returns the third element, or `None` when the range is shorter than three.

**Returns**: the third element, or `None`

**Examples**

```kex
(3..7).third   # => Just(5)
```

#### `last`

```kex
last -> A?
```

Returns the last element, or `None` for an empty range.

**Returns**: the last element, or `None`

**Examples**

```kex
(3..7).last   # => Just(7)
```

#### `rest`

```kex
rest -> [A]
```

Returns every element after the first, as a list.

**Returns**: the remaining elements

**Examples**

```kex
(1..4).rest   # => [2, 3, 4]
```

#### `length`

```kex
length -> Integer
```

Returns how many elements the range has.

**Returns**: the number of elements

**Examples**

```kex
(1..10).length   # => 10
(5..5).length    # => 1
```

#### `count` (from Enumerable)

```kex
count -> Integer
```

Returns how many elements the range has, as `length` does.

**Returns**: the number of elements

**Examples**

```kex
(1..10).count   # => 10
```

#### `empty?`

```kex
empty? -> Bool
```

Returns `true` when the range has no elements.

**Returns**: `true` for an empty range

**Examples**

```kex
(1..3).empty?   # => false
```

#### `find` (from Enumerable)

```kex
find(pred: (A -> Bool)) -> A?
```

The first value `pred` holds for. A range of Integers is walked without being listed, and only up to that value: `(1..1_000_000_000).find { |n| n > 3 }` looks at four.

#### `any?` (from Enumerable)

```kex
any?(pred: (A -> Bool)) -> Bool
```

#### `all?` (from Enumerable)

```kex
all?(pred: (A -> Bool)) -> Bool
```

#### `reverse`

```kex
reverse -> Range<A>
```

Returns a range of the same elements in the opposite order.

It starts at the last element the step reaches, so `(1..10).by(3).reverse` is `(10..1).by(-3)` and `(1..9).by(3).reverse` is `(7..1).by(-3)`. An empty range stays empty.

**Returns**: the range, reversed

**Examples**

```kex
(1..4).reverse.items   # => [4, 3, 2, 1]
```

_Counting down_

```kex
(1..3).reverse.each { |n| IO.printLine(n) }   # prints 3, 2, 1
```

#### `min`

```kex
min -> A?
```

Returns the smallest element, or `None` for an empty range. It reads the endpoints rather than walking the elements.

**Returns**: the smallest element, or `None`

**Examples**

```kex
(1..10).min           # => Just(1)
(10..1).by(-3).min    # => Just(1)
```

#### `max`

```kex
max -> A?
```

Returns the largest element, or `None` for an empty range. It reads the endpoints rather than walking the elements.

**Returns**: the largest element, or `None`

**Examples**

```kex
(1..10).max           # => Just(10)
(1..10).by(4).max     # => Just(9)
```

#### `sort`

```kex
sort -> [A]
```

Returns the elements as a list in ascending order, whatever the step.

**Returns**: the elements, sorted

**Examples**

```kex
(1..4).sort             # => [1, 2, 3, 4]
(4..1).by(-1).sort      # => [1, 2, 3, 4]
```

```kex
sort(comparator: (A -> A -> Ordering)) -> [A]
```

Returns the elements as a list, ordered by `comparator`.

**Parameters**

  - `comparator` — `Less` when the first should come first

**Returns**: the sorted elements

**Examples**

```kex
(1..4).sort { |a, b| b.compare(a) }   # => [4, 3, 2, 1]
```

#### `at`

```kex
at(index: Integer) -> A?
```

Returns the element at index `index`, counting from 0, or `None` when out of range.

The index counts positions, not values: `(10..20).at(0)` is `Just(10)`.

**Parameters**

  - `index` — the 0-based position

**Returns**: the element, or `None`

**Examples**

```kex
(10..20).at(0)   # => Just(10)
(10..20).at(99)  # => None
```

#### `get`

```kex
get(index: Integer) -> A?
get(index: Integer, fallback: A) -> A
```

Returns the element at index `index`, counting from 0, or `None` when out of range. The same as `at`, named to match `List` and `Map`.

**Parameters**

  - `index` — the 0-based position

**Returns**: the element, or `None`

**Examples**

```kex
(10..20).get(0)   # => Just(10)
(10..20).get(99)  # => None
```

#### `indexOf`

```kex
indexOf(value: A) -> Integer?
```

Returns the position of `value` in the range, or `None` when it is not in it.

**Parameters**

  - `value` — the element to look for

**Returns**: the 0-based position, or `None`

**Examples**

```kex
('a'..'e').indexOf('c')   # => Just(2)
(10..20).indexOf(12)      # => Just(2)
```

#### `push`

```kex
push(value: A) -> [A]
```

Returns the elements as a list with `value` added at the end.

**Parameters**

  - `value` — the element to add

**Returns**: the elements plus `value`

**Examples**

```kex
(1..3).push(4)   # => [1, 2, 3, 4]
```

#### `start`

The endpoint the range starts from, its first element when it has any.

#### `integers?`

`true` for a range of integers, whose size and positions are arithmetic rather than a walk over the elements.

#### `integerCount`

```kex
integerCount(first: Integer, last: Integer, step: Integer) -> Integer
```

How many integers there are from `first` towards `last` by `step`.

#### `integerAt`

```kex
integerAt(first: Integer, i: Integer, step: Integer)
```

The integer `i` steps of `step` from `first`.

#### `countThrough`

```kex
countThrough(at: Integer, last: Integer, f)
```

`f` applied to each integer from `at` through `last`.

#### `countBy`

```kex
countBy(at: Integer, last: Integer, step: Integer, f)
```

`f` applied to each integer from `at` towards `last` by `step`.

#### `foldThrough`

```kex
foldThrough(at: Integer, last: Integer, acc, f)
```

`acc` folded through `f` with each integer from `at` through `last`. No early `return` in these loops: it compiles to a throw caught around the recursive call, which stops it being a tail call.

#### `foldBy`

```kex
foldBy(at: Integer, last: Integer, step: Integer, acc, f)
```

`acc` folded through `f` with each integer from `at` towards `last` by `step`.

#### `findBy`

```kex
findBy(at: Integer, last: Integer, step: Integer, pred)
```

The list of `f` applied to each integer from `at` towards `last` by `step`, in order.

#### `mapBy`

```kex
mapBy(at: Integer, last: Integer, step: Integer, f)
```

#### `integerIndex`

```kex
integerIndex(first: Integer, step: Integer, count: Integer, value: Integer) -> Integer?
```

The position of `value` among the `count` integers from `first` by `step`, or `None` when it is not one of them.

### On `Range<Integer>`

Arithmetic over an `Integer` range. A `Char` range has no sum: `('a'..'c').sum` is a type error.

#### `sum`

```kex
sum -> Integer
```

Returns the sum of the range's elements.

`count` terms from the first, `step` apart: no term is added up.

**Returns**: the sum

**Examples**

```kex
(1..10).sum   # => 55
(1..1).sum    # => 1
```

#### `product`

```kex
product -> Integer
```

Returns the product of the range's elements.

**Returns**: the product

**Examples**

```kex
(1..5).product   # => 120   (five factorial)
```

### From [`Enumerable`](enumerable.md#trait-enumerable)

  - [`eachIndexed`](enumerable.md#enumerable-eachindexed) — Calls `f` with each item and its 0-based position, for its side effects.
  - [`none?`](enumerable.md#enumerable-none?) — Returns `true` when no item satisfies `pred`, the opposite of `any?`.
  - [`one?`](enumerable.md#enumerable-one?) — Returns `true` when exactly one item satisfies `pred`.
  - [`mapIndexed`](enumerable.md#enumerable-mapindexed) — Applies `f` to each item and its 0-based position, and returns the results as a list.
  - [`filter`](enumerable.md#enumerable-filter) — Returns the items for which `pred` returns `true`.
  - [`into`](enumerable.md#enumerable-into) — Applies `f`, which returns a list, to each item and concatenates the results.
  - [`filterMap`](enumerable.md#enumerable-filtermap) — Applies `f`, which returns an `Optional`, to each item and returns the present values, unwrapped.
  - [`reject`](enumerable.md#enumerable-reject) — Returns the items for which `pred` returns `false`, the opposite of `filter`.
  - [`partition`](enumerable.md#enumerable-partition) — Splits the items into those `pred` accepts and those it rejects, each in order.
  - [`sortBy`](enumerable.md#enumerable-sortby) — Returns the items sorted by the key `f` gives each one, smallest key first.
  - [`minBy`](enumerable.md#enumerable-minby) — Returns the item with the smallest `f` key, or `None` when there are none.
  - [`maxBy`](enumerable.md#enumerable-maxby) — Returns the item with the largest `f` key, or `None` when there are none.
  - [`groupBy`](enumerable.md#enumerable-groupby) — Groups the items by the key `f` gives each one.
  - [`take`](enumerable.md#enumerable-take) — Returns the first `n` items.
  - [`drop`](enumerable.md#enumerable-drop) — Returns the items after the first `n`.
  - [`takeWhile`](enumerable.md#enumerable-takewhile) — Returns the longest leading run of items satisfying `pred`.
  - [`zip`](enumerable.md#enumerable-zip) — Pairs each item with the corresponding element of `other`, stopping at the end of the shorter of the two.
  - [`join`](enumerable.md#enumerable-join) — Renders the items and concatenates them with `separator` between neighbours.
  - [`slices`](enumerable.md#enumerable-slices) — Splits the items into consecutive pieces of `n`; the last piece holds whatever is left over.
  - [`windows`](enumerable.md#enumerable-windows) — Returns every run of `n` consecutive items, each overlapping the next by all but one item.

## trait `Discrete`

The element types with a next value, whose ranges can be enumerated: Integer and Char.

A Float range has no next value, so it has `contains?` and none of the traversal functions; `(0.0..1.0).sum` is a type error.

Implemented by [`Integer`](#make-integer), [`Char`](#make-char).



## extends `Integer`

More functions for [`Integer`](integer.md#make-integer), added by this module.

Implements [`Discrete`](#trait-discrete).



## extends `Char`

More functions for [`Char`](char.md#make-char), added by this module.

Implements [`Discrete`](#trait-discrete).


