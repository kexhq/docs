---
package: prelude
version: "0.4.0-rc.6-dev"
source: data/unordered_set.kex
title: Data.UnorderedSet
entities:
  - { kind: module, name: "Data.UnorderedSet" }
---

# Data.UnorderedSet

## module `Data.UnorderedSet`

An immutable, hash-based set of distinct elements.

Nothing here is in scope until `using Data.UnorderedSet`:

```kex
using Data.UnorderedSet
```

Membership is a map lookup, so the elements need only support equality, not `Comparable`. Iteration order is unspecified, so don't write a test that depends on it. Use a sorted `Data.Set` when you will read the elements back out in order.

Membership uses the same structural equality as `==` and map keys, so records and tuples are compared by value. Updates return a new set. The `!` forms (`add!`, `delete!`) rebind the variable they are called on to the new set.

```kex
let seen = UnorderedSet.from(["kex", "beam", "kex"])
seen.count                 # => 2
seen.contains?("beam")     # => true
seen.add("erlang").count   # => 3
```

Two sets are equal when they have the same elements. `items` returns the elements as a list, in no particular order.



## record `UnorderedSet<A>`

A set stored as a map from each element to `true`.

Build one with `UnorderedSet.from`. Iteration follows the map's internal order, so use `items.sort` when you need a stable order.

```kex
UnorderedSet.from([3, 1, 2]).contains?(2)   # => true
```

**Fields**

  - `slots` : {A: [Bool](../bool.md#make-bool)} (optional)

Implements [`Enumerable<A>`](../enumerable.md#trait-enumerable), [`Monoid`](../algebra.md#trait-monoid), [`Showable`](../showable.md#trait-showable), [`Blankable`](../blankable.md#trait-blankable).

### Functions

Ordering an `UnorderedSet` by its elements' own order, for elements of a `Comparable` type.

#### `reduce` (from Enumerable)

```kex
reduce(acc: B, f: (B -> A -> B)) -> B
```

Folds over the elements in unspecified order.

Use a `Set` when the order of the fold matters.

**Parameters**

  - `acc` — the initial accumulator
  - `f` — combines the accumulator with each element

**Returns**: the final accumulator

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).reduce(0) { |sum, x| sum + x }   # => 6
```

#### `identity` (from Monoid)

```kex
identity -> UnorderedSet<A>
```

Returns the empty unordered set, the `Monoid` identity for union.

**Returns**: the empty set

#### `combine` (from Monoid)

```kex
combine(other: UnorderedSet<A>) -> UnorderedSet<A>
```

Returns the union of the two sets. This is the `Monoid` operation.

**Parameters**

  - `other` — the set to combine with

**Returns**: every element of either set

#### `contains?` (from Enumerable)

```kex
contains?(value: A) -> Bool
```

Returns `true` when `value` is a member.

This is a map lookup.

**Parameters**

  - `value` — the element to look for

**Returns**: `true` when it is present

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).contains?(2)   # => true
UnorderedSet.from([1, 2, 3]).contains?(9)   # => false
```

#### `count` (from Enumerable)

```kex
count -> Integer
```

Returns the number of distinct elements.

**Returns**: the number of elements

**Examples**

```kex
UnorderedSet.from([1, 1, 2]).count   # => 2
```

#### `empty?`

```kex
empty? -> Bool
```

Returns `true` when the set has no elements.

**Returns**: `true` for the empty set

**Examples**

```kex
UnorderedSet.empty.empty?   # => true
```

#### `items` (from Enumerable)

```kex
items -> [A]
```

Returns the elements as a list, in unspecified order.

Sort the result when you need a stable order, as in a test.

**Returns**: the elements

**Examples**

```kex
UnorderedSet.from([3, 1, 2]).items.sort   # => [1, 2, 3]
```

#### `add`

```kex
add(value: A) -> UnorderedSet<A>
```

Returns a new set with `value` added. Adding an existing member changes nothing.

Use `add!` to rebind the receiver variable.

**Parameters**

  - `value` — the element to add

**Returns**: a set including `value`

**Examples**

```kex
UnorderedSet.from([1]).add(2).count   # => 2
UnorderedSet.from([1]).add(1).count   # => 1
```

#### `delete`

```kex
delete(value: A) -> UnorderedSet<A>
```

Returns a new set without `value`. Removing a non-member changes nothing.

Use `delete!` to rebind the receiver variable.

**Parameters**

  - `value` — the element to remove

**Returns**: a set without `value`

**Examples**

```kex
UnorderedSet.from([1, 2]).delete(1).count   # => 1
```

#### `union`

```kex
union(other: UnorderedSet<A>) -> UnorderedSet<A>
```

Returns every element of either set.

**Parameters**

  - `other` — the other set

**Returns**: the union

**Examples**

```kex
UnorderedSet.from([1, 2]).union(UnorderedSet.from([2, 3])).count   # => 3
```

#### `intersect`

```kex
intersect(other: UnorderedSet<A>) -> UnorderedSet<A>
```

Returns the elements both sets have.

**Parameters**

  - `other` — the other set

**Returns**: the intersection

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).intersect(UnorderedSet.from([2, 3, 4])).items.sort
# => [2, 3]
```

#### `difference`

```kex
difference(other: UnorderedSet<A>) -> UnorderedSet<A>
```

Returns the elements of this set that `other` does not have.

**Parameters**

  - `other` — the set to subtract

**Returns**: the elements only this set has

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).difference(UnorderedSet.from([2])).items.sort
# => [1, 3]
```

#### `symmetricDifference`

```kex
symmetricDifference(other: UnorderedSet<A>) -> UnorderedSet<A>
```

Returns the elements in exactly one of the two sets.

**Parameters**

  - `other` — the other set

**Returns**: the symmetric difference

**Examples**

```kex
UnorderedSet.from([1, 2]).symmetricDifference(UnorderedSet.from([2, 3])).items.sort
# => [1, 3]
```

#### `subset?`

```kex
subset?(other: UnorderedSet<A>) -> Bool
```

Returns `true` when every element of this set is also in `other`.

**Parameters**

  - `other` — the candidate superset

**Returns**: `true` when this set is contained in `other`

**Examples**

```kex
UnorderedSet.from([1, 2]).subset?(UnorderedSet.from([1, 2, 3]))   # => true
```

#### `superset?`

```kex
superset?(other: UnorderedSet<A>) -> Bool
```

Returns `true` when this set has every element of `other`.

**Parameters**

  - `other` — the candidate subset

**Returns**: `true` when this set contains all of `other`

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).superset?(UnorderedSet.from([1, 2]))   # => true
```

#### `disjoint?`

```kex
disjoint?(other: UnorderedSet<A>) -> Bool
```

Returns `true` when the two sets share no element.

**Parameters**

  - `other` — the other set

**Returns**: `true` when the intersection is empty

**Examples**

```kex
UnorderedSet.from([1, 2]).disjoint?(UnorderedSet.from([3]))   # => true
```

#### `+`

```kex
+(other: UnorderedSet<A>) -> UnorderedSet<A>
+(other: [A]) -> UnorderedSet<A>
```

Returns the union with another unordered set or with a list.

**Parameters**

  - `other` — the elements to add

**Returns**: the union

**Examples**

```kex
(UnorderedSet.from([1, 2]) + [3]).count   # => 3
```

#### `-`

```kex
-(other: UnorderedSet<A>) -> UnorderedSet<A>
-(other: [A]) -> UnorderedSet<A>
```

Returns this set without the elements of another unordered set or of a list.

**Parameters**

  - `other` — the elements to remove

**Returns**: the difference

**Examples**

```kex
(UnorderedSet.from([1, 2, 3]) - [2]).count   # => 2
```

#### `map` (from Enumerable)

```kex
map(f: (A -> B)) -> UnorderedSet<B>
```

Applies `f` to every element and returns an unordered set of the results. Elements that map to the same value collapse into one.

**Parameters**

  - `f` — applied to each element

**Returns**: the distinct results

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).map { |x| x * 2 }.items.sort   # => [2, 4, 6]
```

#### `filter` (from Enumerable)

```kex
filter(pred: (A -> Bool)) -> UnorderedSet<A>
```

Returns a new unordered set with only the elements `pred` accepts.

**Parameters**

  - `pred` — the test applied to each element

**Returns**: the matching elements

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).filter { |x| x > 1 }.items.sort   # => [2, 3]
```

#### `reject` (from Enumerable)

```kex
reject(pred: (A -> Bool)) -> UnorderedSet<A>
```

Returns a new unordered set without the elements `pred` accepts.

**Parameters**

  - `pred` — the test applied to each element

**Returns**: the elements that failed the predicate

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).reject { |x| x > 1 }.items   # => [1]
```

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the set as `UnorderedSet(...)`.

The elements are printed sorted, so the same set always prints the same.

**Returns**: the rendered set

**Examples**

```kex
UnorderedSet.from([2, 1]).showValue    # => "UnorderedSet(1, 2)"
UnorderedSet.from([10, 2]).showValue   # => "UnorderedSet(2, 10)"
```

#### `blank?` (from Blankable)

```kex
blank? -> Bool
```

Returns `true` when the set has no elements, as `empty?` does.

**Returns**: `true` for the empty set

**Examples**

```kex
UnorderedSet.empty.blank?   # => true
```

#### `sort`

```kex
sort -> [A]
```

Returns the elements in ascending order, as a list.

**Returns**: the elements, sorted

**Examples**

```kex
UnorderedSet.from([3, 1, 2]).sort   # => [1, 2, 3]
```

#### `min`

```kex
min -> A?
```

Returns the smallest element, or `None` for an empty set.

**Returns**: the smallest element, or `None`

**Examples**

```kex
UnorderedSet.from([3, 1, 2]).min   # => Just(1)
```

#### `max`

```kex
max -> A?
```

Returns the largest element, or `None` for an empty set.

**Returns**: the largest element, or `None`

**Examples**

```kex
UnorderedSet.from([3, 1, 2]).max   # => Just(3)
```

### On `UnorderedSet<Number>`

Arithmetic over an unordered set of numbers.

#### `sum`

```kex
sum -> Number
```

Returns the sum of the elements, `0` for an empty set.

**Returns**: the sum

**Examples**

```kex
UnorderedSet.from([1, 2, 3]).sum   # => 6
```

### From [`Enumerable`](../enumerable.md#trait-enumerable)

  - [`each`](../enumerable.md#enumerable-each) — Calls `f` with each item, for its side effects.
  - [`eachIndexed`](../enumerable.md#enumerable-eachindexed) — Calls `f` with each item and its 0-based position, for its side effects.
  - [`all?`](../enumerable.md#enumerable-all?) — Returns `true` when every item satisfies `pred`, and `true` for an empty collection.
  - [`any?`](../enumerable.md#enumerable-any?) — Returns `true` when at least one item satisfies `pred`, and `false` for an empty collection.
  - [`none?`](../enumerable.md#enumerable-none?) — Returns `true` when no item satisfies `pred`, the opposite of `any?`.
  - [`one?`](../enumerable.md#enumerable-one?) — Returns `true` when exactly one item satisfies `pred`.
  - [`find`](../enumerable.md#enumerable-find) — Returns the first item satisfying `pred`, or `None` when nothing does.
  - [`mapIndexed`](../enumerable.md#enumerable-mapindexed) — Applies `f` to each item and its 0-based position, and returns the results as a list.
  - [`into`](../enumerable.md#enumerable-into) — Applies `f`, which returns a list, to each item and concatenates the results.
  - [`filterMap`](../enumerable.md#enumerable-filtermap) — Applies `f`, which returns an `Optional`, to each item and returns the present values, unwrapped.
  - [`partition`](../enumerable.md#enumerable-partition) — Splits the items into those `pred` accepts and those it rejects, each in order.
  - [`sortBy`](../enumerable.md#enumerable-sortby) — Returns the items sorted by the key `f` gives each one, smallest key first.
  - [`minBy`](../enumerable.md#enumerable-minby) — Returns the item with the smallest `f` key, or `None` when there are none.
  - [`maxBy`](../enumerable.md#enumerable-maxby) — Returns the item with the largest `f` key, or `None` when there are none.
  - [`groupBy`](../enumerable.md#enumerable-groupby) — Groups the items by the key `f` gives each one.
  - [`take`](../enumerable.md#enumerable-take) — Returns the first `n` items.
  - [`drop`](../enumerable.md#enumerable-drop) — Returns the items after the first `n`.
  - [`takeWhile`](../enumerable.md#enumerable-takewhile) — Returns the longest leading run of items satisfying `pred`.
  - [`zip`](../enumerable.md#enumerable-zip) — Pairs each item with the corresponding element of `other`, stopping at the end of the shorter of the two.
  - [`join`](../enumerable.md#enumerable-join) — Renders the items and concatenates them with `separator` between neighbours.
  - [`slices`](../enumerable.md#enumerable-slices) — Splits the items into consecutive pieces of `n`; the last piece holds whatever is left over.
  - [`windows`](../enumerable.md#enumerable-windows) — Returns every run of `n` consecutive items, each overlapping the next by all but one item.

### From [`Monoid`](../algebra.md#trait-monoid)

  - [`repeat`](../algebra.md#monoid-repeat) — Combines this value with itself `n` times.

### From [`Showable`](../showable.md#trait-showable)

  - [`to`](../showable.md#showable-to) — 

## module `Data.UnorderedSet.UnorderedSet`

Constructors for the hash-backed `UnorderedSet`.

### `from`

```kex
from(items: [A]) -> UnorderedSet<A>
```

Builds an unordered set from a list, discarding duplicates.

Unlike `Set.from`, this does not need the elements to be `Comparable`.

**Parameters**

  - `items` — the elements, in any order and with any duplicates

**Returns**: the distinct elements

**Examples**

```kex
UnorderedSet.from([3, 1, 2, 3]).count   # => 3
```

_A fast membership test over a large list_

```kex
let stopWords = UnorderedSet.from(["the", "a", "of"])
words.reject { |w| stopWords.contains?(w) }
```

### `empty` (constant)

```kex
empty : UnorderedSet<A>
```

Returns the empty unordered set, the `Monoid` identity.

**Examples**

```kex
UnorderedSet.empty.empty?   # => true
```


