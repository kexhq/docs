---
package: prelude
version: "0.5.0-alpha.1-dev"
source: data/set.kex
title: Data.Set
entities:
  - { kind: module, name: "Data.Set" }
---

# Data.Set

## module `Data.Set`

An immutable, sorted set of distinct elements.

Nothing here is in scope until `using Data.Set`:

```kex
using Data.Set
```

The elements are kept sorted, so iteration is in ascending order and the elements must be `Comparable`. For a hash-based set whose elements need only support equality, see `Data.UnorderedSet`.

Membership uses the same structural equality as `==` and map keys, so records and tuples are compared by value. Updates return a new set. The `!` forms (`add!`, `delete!`) rebind the variable they are called on to the new set.

```kex
let tags = Set.from(["kex", "beam", "kex"])
tags.count                     # => 2
tags.contains?("beam")         # => true
tags.add("erlang").items       # => ["beam", "erlang", "kex"]
```

A map beside the sorted list makes `contains?` a lookup; `add` and `delete` cost a pass over the list.

Two sets are equal when they have the same elements. `items` returns the elements as a list, in ascending order.



## record `Set<A>`

A set whose elements are kept sorted and free of duplicates.

Build one with `Set.from` or `Set.empty`. The elements are stored twice: as a sorted list, which `items` answers without copying, and as a map beside it, which makes `contains?` a lookup. The two must agree, so build a set through these functions, never with a `Set { ... }` literal.

```kex
Set.from([3, 1, 2]).items   # => [1, 2, 3]
```

**Fields**

  - `sorted` : [A] (optional)
  - `members` : {A: [Bool](../bool.md#make-bool)} (optional)

Implements [`Enumerable<A>`](../enumerable.md#trait-enumerable), [`Monoid`](../algebra.md#trait-monoid), [`Showable`](../showable.md#trait-showable), [`Blankable`](../blankable.md#trait-blankable).

### Functions

Ordering a `Set`: its elements are kept sorted, so `add` puts a new one in its place, and the others read the stored list rather than sorting it.

#### `reduce` (from Enumerable)

```kex
reduce(acc: B, f: (B -> A -> B)) -> B
```

Folds over the elements in ascending order.

`each`, `find`, `any?` and the rest of `Enumerable` are built on it. `map`, `filter` and `reject` are defined below to return a `Set`; the other `Enumerable` functions that build a collection return a list.

**Parameters**

  - `acc` — the initial accumulator
  - `f` — combines the accumulator with each element

**Returns**: the final accumulator

**Examples**

```kex
Set.from([1, 2, 3]).reduce(0) { |sum, x| sum + x }   # => 6
```

#### `items` (from Enumerable)

```kex
items -> [A]
```

Returns the elements as a list, in ascending order. It is the stored list, so reading it costs nothing.

**Returns**: the elements, sorted

**Examples**

```kex
Set.from([3, 1, 3]).items   # => [1, 3]
```

#### `identity` (from Monoid)

```kex
identity -> Set<A>
```

Returns the empty set, the `Monoid` identity for union.

**Returns**: the empty set

#### `combine`

```kex
combine(other: Set<A>) -> Set<A>
```

Returns the union of the two sets. This is the `Monoid` operation.

**Parameters**

  - `other` — the set to combine with

**Returns**: every element of either set

**Examples**

_Merging many sets into one_

```kex
[Set.from([1]), Set.from([2]), Set.from([1, 3])]
  .reduce(Set.empty) { |acc, s| acc.combine(s) }
# => Set(1, 2, 3)
```

#### `contains?` (from Enumerable)

```kex
contains?(value: A) -> Bool
```

Returns `true` when `value` is a member.

**Parameters**

  - `value` — the element to look for

**Returns**: `true` when it is present

**Examples**

```kex
Set.from([1, 2, 3]).contains?(2)   # => true
Set.from([1, 2, 3]).contains?(9)   # => false
```

_Filtering a list against an allow-list_

```kex
let allowed = Set.from(["get", "post"])
verbs.filter { |v| allowed.contains?(v.lowerCase) }
```

#### `count` (from Enumerable)

```kex
count -> Integer
```

Returns the number of elements. Duplicates in the list the set was built from are not counted.

**Returns**: the number of elements

**Examples**

```kex
Set.from([1, 1, 2]).count   # => 2
```

_Counting distinct words_

```kex
Set.from(text.split(" ")).count
```

#### `empty?`

```kex
empty? -> Bool
```

Returns `true` when the set has no elements.

**Returns**: `true` for the empty set

**Examples**

```kex
Set.empty.empty?           # => true
Set.from([1]).empty?       # => false
```

#### `==`

```kex
==(other: Set<A>) -> Bool
```

Returns `true` when both sets have the same elements, whatever order they were added in.

**Parameters**

  - `other` — the set to compare against

**Returns**: `true` when both have the same elements

**Examples**

```kex
Set.from([1, 2]) == Set.from([2]).add(1)   # => true
```

#### `delete`

```kex
delete(value: A) -> Set<A>
```

Returns a new set without `value`. Removing a non-member changes nothing.

`delete!` rebinds the variable instead.

**Parameters**

  - `value` — the element to remove

**Returns**: a set without `value`

**Examples**

```kex
Set.from([1, 2, 3]).delete(2)   # => Set(1, 3)
Set.from([1, 2, 3]).delete(9)   # => Set(1, 2, 3)
```

#### `union`

```kex
union(other: Set<A>) -> Set<A>
```

Returns every element of either set.

**Parameters**

  - `other` — the other set

**Returns**: the union

**Examples**

```kex
Set.from([1, 2]).union(Set.from([2, 3]))   # => Set(1, 2, 3)
```

_Collecting every tag used across posts_

```kex
posts.reduce(Set.empty) { |all, p| all.union(Set.from(p.tags)) }
```

#### `intersect`

```kex
intersect(other: Set<A>) -> Set<A>
```

Returns the elements both sets have.

**Parameters**

  - `other` — the other set

**Returns**: the intersection

**Examples**

```kex
Set.from([1, 2, 3]).intersect(Set.from([2, 3, 4]))   # => Set(2, 3)
Set.from([1]).intersect(Set.from([2]))               # => Set()
```

_Which requested permissions the user actually has_

```kex
requested.intersect(granted)
```

#### `difference`

```kex
difference(other: Set<A>) -> Set<A>
```

Returns the elements of this set that `other` does not have.

`a.difference(b)` and `b.difference(a)` differ. `symmetricDifference` gives the elements in either one.

**Parameters**

  - `other` — the set to subtract

**Returns**: the elements only this set has

**Examples**

```kex
Set.from([1, 2, 3]).difference(Set.from([2]))   # => Set(1, 3)
```

_Which required fields are still missing_

```kex
required.difference(Set.from(form.keys))
```

#### `symmetricDifference`

```kex
symmetricDifference(other: Set<A>) -> Set<A>
```

Returns the elements that are in exactly one of the two sets.

**Parameters**

  - `other` — the other set

**Returns**: the symmetric difference

**Examples**

```kex
Set.from([1, 2]).symmetricDifference(Set.from([2, 3]))   # => Set(1, 3)
```

_What changed between two snapshots_

```kex
before.symmetricDifference(after)
```

#### `subset?`

```kex
subset?(other: Set<A>) -> Bool
```

Returns `true` when every element of this set is also in `other`. The empty set is a subset of everything.

**Parameters**

  - `other` — the candidate superset

**Returns**: `true` when this set is contained in `other`

**Examples**

```kex
Set.from([1, 2]).subset?(Set.from([1, 2, 3]))   # => true
Set.from([1, 9]).subset?(Set.from([1, 2, 3]))   # => false
```

_An authorisation check_

```kex
required.subset?(granted)
```

#### `superset?`

```kex
superset?(other: Set<A>) -> Bool
```

Returns `true` when this set has every element of `other`; the reverse of `subset?`.

**Parameters**

  - `other` — the candidate subset

**Returns**: `true` when this set contains all of `other`

**Examples**

```kex
Set.from([1, 2, 3]).superset?(Set.from([1, 2]))   # => true
Set.from([1, 2]).superset?(Set.from([1, 9]))      # => false
```

#### `disjoint?`

```kex
disjoint?(other: Set<A>) -> Bool
```

Returns `true` when the two sets share no element.

**Parameters**

  - `other` — the other set

**Returns**: `true` when the intersection is empty

**Examples**

```kex
Set.from([1, 2]).disjoint?(Set.from([3]))      # => true
Set.from([1, 2]).disjoint?(Set.from([2, 3]))   # => false
```

_Checking that two rulesets cannot both apply_

```kex
allowList.disjoint?(denyList)
```

#### `+`

```kex
+(other: Set<A>) -> Set<A>
+(other: [A]) -> Set<A>
```

Returns the union with another set or with a list.

The list form is a short way to add elements: +s + [x]+.

**Parameters**

  - `other` — the elements to add

**Returns**: the union

**Examples**

```kex
Set.from([1, 2]) + [3]           # => Set(1, 2, 3)
Set.from([1]) + Set.from([2])    # => Set(1, 2)
```

#### `-`

```kex
-(other: Set<A>) -> Set<A>
-(other: [A]) -> Set<A>
```

Returns this set without the elements of another set or of a list.

**Parameters**

  - `other` — the elements to remove

**Returns**: the difference

**Examples**

```kex
Set.from([1, 2, 3]) - [2]                # => Set(1, 3)
Set.from([1, 2, 3]) - Set.from([2, 3])   # => Set(1)
```

#### `map` (from Enumerable)

```kex
map(f: (A -> B)) -> Set<B>
```

Applies `f` to every element and returns a set of the results.

If `f` sends two elements to the same value, the result has it once, so the result can be smaller than the set.

**Parameters**

  - `f` — applied to each element

**Returns**: the distinct results

**Examples**

```kex
Set.from([1, 2, 3]).map { |x| x * 2 }   # => Set(2, 4, 6)
Set.from([1, -1]).map { |x| x.abs }     # => Set(1)
```

_Collecting the distinct extensions in a file list_

```kex
Set.from(paths).map { |p| p.split(".").last.or("") }
```

#### `filter` (from Enumerable)

```kex
filter(pred: (A -> Bool)) -> Set<A>
```

Returns a new set with only the elements `pred` accepts.

**Parameters**

  - `pred` — the test applied to each element

**Returns**: the matching elements

**Examples**

```kex
Set.from([1, 2, 3]).filter { |x| x > 1 }   # => Set(2, 3)
```

#### `reject` (from Enumerable)

```kex
reject(pred: (A -> Bool)) -> Set<A>
```

Returns a new set without the elements `pred` accepts.

**Parameters**

  - `pred` — the test applied to each element

**Returns**: the elements that failed the predicate

**Examples**

```kex
Set.from([1, 2, 3]).reject { |x| x > 1 }   # => Set(1)
```

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the set as `Set(...)`, with the elements in order.

**Returns**: the rendered set

**Examples**

```kex
Set.from([2, 1]).showValue   # => "Set(1, 2)"
```

#### `blank?` (from Blankable)

```kex
blank? -> Bool
```

Returns `true` when the set has no elements, as `empty?` does. This makes a set `Blankable`, so code that tests strings with `blank?` can test sets.

**Returns**: `true` for the empty set

**Examples**

```kex
Set.empty.blank?         # => true
Set.from([1]).blank?     # => false
```

#### `add`

```kex
add(value: A) -> Set<A>
```

Returns a new set with `value` added. Adding an existing member changes nothing.

`add!` rebinds the variable instead.

**Parameters**

  - `value` — the element to add

**Returns**: a set including `value`

**Examples**

```kex
Set.from([1, 2]).add(3)   # => Set(1, 2, 3)
Set.from([1, 2]).add(2)   # => Set(1, 2)
```

_Accumulating as you go_

```kex
var seen = Set.empty
ids.each { |id| seen.add!(id) }
```

#### `sort`

```kex
sort -> [A]
```

Returns the elements in ascending order, as a list: the same as `items`.

**Returns**: the elements, sorted

**Examples**

```kex
Set.from([3, 1, 2]).sort   # => [1, 2, 3]
```

#### `min`

```kex
min -> A?
```

Returns the smallest element, or `None` for an empty set.

**Returns**: the smallest element, or `None`

**Examples**

```kex
Set.from([3, 1, 2]).min   # => Just(1)
```

#### `max`

```kex
max -> A?
```

Returns the largest element, or `None` for an empty set.

**Returns**: the largest element, or `None`

**Examples**

```kex
Set.from([3, 1, 2]).max   # => Just(3)
```

### On `Set<Number>`

Arithmetic over a set of numbers.

#### `sum`

```kex
sum -> Number
```

Returns the sum of the elements, `0` for an empty set.

**Returns**: the sum

**Examples**

```kex
Set.from([1, 2, 2, 3]).sum   # => 6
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

## module `Data.Set.Set`

Constructors for the sorted `Set`.

### `from`

```kex
from(items: [A]) -> Set<A>
```

Builds a sorted set from a list of `Comparable` elements, discarding duplicates.

**Parameters**

  - `items` — the elements, in any order and with any duplicates

**Returns**: the distinct elements, sorted

**Examples**

```kex
Set.from([3, 1, 2, 3])    # => Set(1, 2, 3)
Set.from("hello".chars)   # => Set(e, h, l, o)
```

_Removing duplicates from a list_

```kex
Set.from(["b", "a", "b"]).items   # => ["a", "b"]
```

### `empty` (constant)

```kex
empty : Set<A>
```

Returns the empty set, the `Monoid` identity: `s.combine(Set.empty)` is `s`.

**Examples**

```kex
Set.empty.empty?   # => true
Set.empty.add(1)   # => Set(1)
```


