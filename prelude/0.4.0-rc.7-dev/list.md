---
package: prelude
version: "0.4.0-rc.7-dev"
source: list.kex
title: List
entities:
  - { kind: type, name: "List" }
  - { kind: make, name: "[Number]" }
  - { kind: make, name: "[[Y]]" }
  - { kind: make, name: "[X]" }
---

# List

## type `List<X>`

An ordered, immutable sequence, written `[1, 2, 3]`.

Lists are the default collection in Kex. Every operation returns a new list and leaves the original unchanged.

```kex
let scores = [7, 2, 9, 4]
scores.filter { |n| n > 3 }      # => [7, 9, 4]
scores.sort                      # => [2, 4, 7, 9]
scores.map { |n| n * 10 }.sum    # => 220
```

Lookups that can come up empty, such as `first`, `at` and `find`, return an `Optional`:

```kex
[].first.or(0)        # => 0
[1, 2].at(9).or(0)    # => 0
```

Lists implement `Enumerable`, which supplies `map`, `filter`, `find`, `all?` and the rest; the list keeps faster implementations of its own for most.

**Examples**

_Building a report line by line_

```kex
users
  .filter { |u| u.active? }
  .map { |u| "${u.name} <${u.email}>" }
  .join("\n")
```

Implements [`Monoid`](algebra.md#trait-monoid), [`Blankable`](blankable.md#trait-blankable), [`Enumerable<X>`](enumerable.md#trait-enumerable), [`Functor`](algebra.md#trait-functor), [`Bindable`](algebra.md#trait-bindable), [`Monad`](algebra.md#trait-monad), [`Applicable`](algebra.md#trait-applicable).

### Functions

Ordering a list by its elements' own order. Only a list of a `Comparable` type has these, so `[date1, date2].max` asks `Date`'s `compare`, and a list of a type with no order of its own is a type error rather than a sort by whatever its fields happen to hold. `sort` with a block, `sortBy`, `minBy` and `maxBy` work on any list.

#### `first`

```kex
first -> X?
```

Returns the first element wrapped in `Just`, or `None` if the list is empty.

**Examples**

```kex
[1, 2, 3].first   # => Just(1)
[].first          # => None
```

#### `items` (from Enumerable)

```kex
items -> [X]
```

Returns the list itself: `Enumerable`'s `items`, which every collection answers with its items as a list.

**Returns**: this list

**Examples**

```kex
[1, 2].items   # => [1, 2]
```

#### `second`

```kex
second -> X?
```

Returns the second element wrapped in `Just`, or `None` if the list has fewer than two elements.

**Examples**

```kex
[1, 2, 3].second   # => Just(2)
[1].second         # => None
```

#### `third`

```kex
third -> X?
```

Returns the third element wrapped in `Just`, or `None` if the list has fewer than three elements.

**Examples**

```kex
[1, 2, 3].third   # => Just(3)
[1, 2].third      # => None
```

#### `rest`

```kex
rest -> [X]
```

Returns all elements after the first. Returns `[]` for an empty or single-element list.

**Examples**

```kex
[1, 2, 3].rest   # => [2, 3]
[1].rest         # => []
[].rest          # => []
```

#### `last`

```kex
last -> X?
```

Returns the last element wrapped in `Just`, or `None` if the list is empty.

**Examples**

```kex
[1, 2, 3].last   # => Just(3)
[].last          # => None
```

#### `count` (from Enumerable)

```kex
count -> Integer
```

Returns the number of elements. With a predicate, `count` counts only the elements that satisfy it.

**Examples**

```kex
[1, 2, 3].count              # => 3
[1, 2, 3, 4].count(~even?)   # => 2
```

```kex
count(pred: (X -> Bool)) -> Integer
```

Returns how many elements satisfy `pred`.

**Parameters**

  - `pred` — the test applied to each element

**Returns**: the number of matches

**Examples**

```kex
[1, 2, 3, 4].count(~even?)              # => 2
["a", "", "b"].count { |s| s.empty? }   # => 1
```

#### `length`

```kex
length -> Integer
```

Returns the number of elements; the same as `count`, under the name `String` uses.

**Returns**: the number of elements

**Examples**

```kex
[1, 2, 3].length   # => 3
```

#### `empty?`

```kex
empty? -> Bool
```

Returns `true` if the list contains no elements.

**Examples**

```kex
[].empty?      # => true
[1, 2].empty?  # => false
```

#### `find` (from Enumerable)

```kex
find(pred: (X -> Bool)) -> X?
```

Returns the first element satisfying the predicate wrapped in `Just`, or `None` if no element matches.

**Examples**

```kex
[1, 2, 3].find { |x| x > 1 }   # => Just(2)
[1, 2, 3].find { |x| x > 9 }   # => None
```

#### `any?` (from Enumerable)

```kex
any?(pred: (X -> Bool)) -> Bool
```

Returns `true` if at least one element satisfies the predicate.

**Examples**

```kex
[1, 2, 3].any? { |x| x > 2 }   # => true
[1, 2, 3].any? { |x| x > 9 }   # => false
```

#### `all?` (from Enumerable)

```kex
all?(pred: (X -> Bool)) -> Bool
```

Returns `true` if every element satisfies the predicate.

**Examples**

```kex
[1, 2, 3].all? { |x| x > 0 }   # => true
[1, 2, 3].all? { |x| x > 1 }   # => false
```

#### `map` (from Enumerable, Functor)

```kex
map(f: (X -> Y)) -> [Y]
```

Returns the list of `f` applied to each element.

**Examples**

```kex
[1, 2, 3].map { |x| x * 2 }   # => [2, 4, 6]
```

#### `filter` (from Enumerable)

```kex
filter(pred: (X -> Bool)) -> [X]
```

Returns the elements for which `pred` is `true`.

**Examples**

```kex
[1, 2, 3, 4].filter { |x| x.even? }   # => [2, 4]
```

#### `reject` (from Enumerable)

```kex
reject(pred: (X -> Bool)) -> [X]
```

Returns the elements for which `pred` is `false`, the opposite of `filter`.

**Examples**

```kex
[1, 2, 3, 4].reject { |x| x.even? }   # => [1, 3]
```

#### `each` (from Enumerable)

```kex
each(f: (X -> Void)) -> Void
```

Calls `f` with each element, in order, for its side effects.

**Examples**

```kex
[1, 2, 3].each { |x| IO.printLine(x) }
```

#### `reduce` (from Enumerable)

```kex
reduce(acc: A, f: (A -> X -> A)) -> A
```

Folds the list from the left: starts with `acc` and combines it with each element in turn through `f`.

**Parameters**

  - `acc` — initial accumulator value

**Examples**

```kex
[1, 2, 3].reduce(0) { |acc, x| acc + x }   # => 6
[1, 2, 3].reduce(1) { |acc, x| acc * x }   # => 6
```

#### `into` (from Enumerable, Bindable, Monad)

```kex
into(f: (X -> [Y])) -> [Y]
```

Maps each element to a list and concatenates the results.

**Examples**

```kex
[1, 2, 3].into { |n| [n, n * 10] }   # => [1, 10, 2, 20, 3, 30]
```

#### `wrap` (from Monad, Applicable)

```kex
wrap(value: Y) -> [Y]
```

Returns the one-element list `[value]`. This is `Monad`'s `wrap`.

**Parameters**

  - `value` — the element

**Returns**: a list holding only `value`

**Examples**

```kex
List.wrap(1)   # => [1]
```

#### `mapWith` (from Applicable)

```kex
mapWith(other: [Y], f: (X -> Y -> Z)) -> [Z]
```

Applies `f` to every pairing of an element of this list with an element of `other`, walking `other` fully for each element of this list. This is `Applicable`'s `mapWith`.

**Parameters**

  - `other` — the second list
  - `f` — combines one element from each list

**Returns**: one result per pairing

**Examples**

```kex
[1, 2].mapWith([10, 20]) { |a, b| a + b }   # => [11, 21, 12, 22]
```

#### `at`

```kex
at(i: Integer) -> X?
```

Returns the element at position `i` (0-based) wrapped in `Just`, or `None` if the index is out of range. A negative `i` counts back from the end.

**Examples**

```kex
[10, 20, 30].at(1)    # => Just(20)
[10, 20, 30].at(9)    # => None
[10, 20, 30].at(-1)   # => Just(30)
```

#### `get`

```kex
get(i: Integer) -> X?
get(i: Integer, default: X) -> X
get(i: Range<Integer>) -> [X]
```

Returns the element at position `i` (0-based), or `None` when the index is out of range; the same as `at`. Given a `Range`, `get` returns a sublist.

**Parameters**

  - `i` — the 0-based index

**Returns**: the element, or `None`

**Examples**

```kex
[10, 20, 30].get(1)    # => Just(20)
[10, 20, 30].get(9)    # => None
[10, 20, 30].get(-1)   # => Just(30)
```

#### `contains?` (from Enumerable)

```kex
contains?(elem: X) -> Bool
```

Returns `true` if `elem` is present in the list.

**Examples**

```kex
[1, 2, 3].contains?(2)   # => true
[1, 2, 3].contains?(9)   # => false
```

#### `indexOf`

```kex
indexOf(elem: X) -> Integer?
```

Returns the first index at which `elem` appears, wrapped in `Just`, or `None` if the element is not present.

**Examples**

```kex
[10, 20, 30].indexOf(20)   # => Just(1)
[10, 20, 30].indexOf(99)   # => None
```

#### `findIndex`

```kex
findIndex(pred: (X -> Bool)) -> Integer?
```

Returns the index of the first element satisfying `pred`, wrapped in `Just`, or `None` if none does. To search by value, use `indexOf`.

**Examples**

```kex
[10, 25, 30].findIndex { |n| n > 20 }   # => Just(1)
[10, 25, 30].findIndex { |n| n > 99 }   # => None
```

#### `takeWhile` (from Enumerable)

```kex
takeWhile(pred: (X -> Bool)) -> [X]
```

Returns the longest leading run of elements satisfying `pred`. Unlike `filter`, it stops at the first element that fails, so matches after that point are left out.

**Examples**

```kex
[1, 2, 9, 1].takeWhile { |n| n < 5 }   # => [1, 2]
```

#### `dropWhile`

```kex
dropWhile(pred: (X -> Bool)) -> [X]
```

Returns everything from the first element that fails `pred` onwards: the part `takeWhile` leaves.

**Examples**

```kex
[1, 2, 9, 1].dropWhile { |n| n < 5 }   # => [9, 1]
```

#### `uniq`

```kex
uniq -> [X]
```

Returns the list with duplicates removed, keeping the first occurrence of each element.

**Examples**

```kex
[1, 2, 3, 2, 1].uniq   # => [1, 2, 3]
```

#### `partition` (from Enumerable)

```kex
partition(pred: (X -> Bool)) -> ([X], [X])
```

Splits the list into two lists: those for which `pred` is `true` (first) and those for which it is `false` (second).

**Examples**

```kex
[1, 2, 3, 4].partition { |n| n.even? }   # => ([2, 4], [1, 3])
```

#### `filterMap` (from Enumerable)

```kex
filterMap(f: (X -> Y?)) -> [Y]
```

Maps each element through `f` and keeps the unwrapped `Just` results, dropping each `None`. It filters and maps in one pass.

**Examples**

```kex
[1, 2, 3, 4].filterMap { |n| n > 2 then Just(n * 10) else None }   # => [30, 40]
```

#### `take` (from Enumerable)

```kex
take(n: Integer) -> [X]
```

Returns the first `n` elements.

**Examples**

```kex
[1, 2, 3, 4, 5].take(3)   # => [1, 2, 3]
```

#### `drop` (from Enumerable)

```kex
drop(n: Integer) -> [X]
```

Returns the list without its first `n` elements.

**Examples**

```kex
[1, 2, 3, 4, 5].drop(2)   # => [3, 4, 5]
```

#### `splitAt`

```kex
splitAt(n: Integer) -> ([X], [X])
```

Splits the list at index `n`: its first `n` elements and the rest, as `(take(n), drop(n))` in one pass. An `n` past the end leaves the rest empty; one below 1 leaves the front empty.

**Examples**

```kex
[1, 2, 3, 4].splitAt(1)   # => ([1], [2, 3, 4])
[1, 2].splitAt(5)         # => ([1, 2], [])
```

#### `slice`

```kex
slice(start: Integer, length: Integer) -> [X]
slice(range: Range<Integer>) -> [X]
```

Returns the sublist of `length` elements starting at index `start`, counting from 0.

Out-of-range windows are clamped, as with `take` and `drop`. A start past the end gives `[]`, a length running past the end stops there, and a negative length gives `[]`. A negative start counts back from the end, as in Ruby, so `-1` is the last element; a start that is still before the beginning gives `[]`.

**Parameters**

  - `start` — the 0-based index of the first element
  - `length` — how many elements to keep

**Returns**: the elements in that window

**Examples**

```kex
[1, 2, 3, 4].slice(1, 2)    # => [2, 3]
[1, 2, 3].slice(1, 99)      # => [2, 3]
[1, 2, 3].slice(9, 2)       # => []
[1, 2, 3, 4].slice(-2, 2)   # => [3, 4]
```

_Taking a page of rows_

```kex
rows.slice(page * 10, 10)
```

#### `push`

```kex
push(x: X) -> [X]
```

Returns the list with `x` appended at the end.

**Examples**

```kex
[1, 2].push(3)   # => [1, 2, 3]
```

#### `reverse`

```kex
reverse -> [X]
```

Returns the elements in reverse order.

**Examples**

```kex
[1, 2, 3].reverse   # => [3, 2, 1]
```

#### `zip` (from Enumerable)

```kex
zip(other: [Y]) -> [(X, Y)]
```

Pairs each element of this list with the corresponding element of `other`. Stops at the end of the shorter list.

**Examples**

```kex
[1, 2, 3].zip(["a", "b", "c"])   # => [(1, "a"), (2, "b"), (3, "c")]
```

#### `sort`

```kex
sort(comp: (X -> X -> Ordering)) -> [X]
```

Returns the elements sorted by a comparator, which answers an `Ordering` the way `compare` does: `Less` when its first argument belongs before its second. The sort is stable: elements it calls `Equal` keep their order.

**Parameters**

  - `comp` — how two elements order

**Returns**: the sorted elements

**Examples**

```kex
[3, 1, 2].sort { |a, b| b.compare(a) }   # => [3, 2, 1]
```

_Oldest first, then by name_

```kex
people.sort { |a, b| a.age.compare(b.age).thenBy { a.name.compare(b.name) } }
```

```kex
sort -> [X]
```

Returns the elements sorted in ascending natural order.

**Examples**

```kex
[3, 1, 2].sort   # => [1, 2, 3]
```

#### `product`

```kex
product(f: (X -> Number)) -> Number
```

Maps each element through `f` and multiplies the results.

**Examples**

```kex
[[1, 2], [3, 4]].product { |pair| pair.first.or(1) }   # => 3
```

#### `minBy` (from Enumerable)

```kex
minBy(f: (X -> Y)) -> X?
```

Returns the element with the smallest `f` key wrapped in `Just`, or `None` for an empty list. The first of several tying elements wins.

**Parameters**

  - `f` — the key each element is compared by

**Returns**: the element with the smallest key, or `None`

**Examples**

```kex
["hey", "hi"].minBy { |s| s.count }   # => Just("hi")
[].minBy { |s| s.count }              # => None
```

#### `maxBy` (from Enumerable)

```kex
maxBy(f: (X -> Y)) -> X?
```

Returns the element with the largest `f` key wrapped in `Just`, or `None` for an empty list. The first of several tying elements wins.

**Parameters**

  - `f` — the key each element is compared by

**Returns**: the element with the largest key, or `None`

**Examples**

```kex
["hey", "hi"].maxBy { |s| s.count }   # => Just("hey")
```

#### `sortBy` (from Enumerable)

```kex
sortBy(f: (X -> Y)) -> [X]
```

Returns the elements sorted by the key `f` gives each one, smallest key first. The sort is stable: elements with equal keys keep their order.

**Parameters**

  - `f` — the key each element is sorted by

**Returns**: the sorted elements

**Examples**

```kex
["pear", "fig", "apple"].sortBy { |s| s.count }   # => ["fig", "pear", "apple"]
```

_Newest first_

```kex
posts.sortBy { |p| p.published }.reverse
```

#### `groupBy` (from Enumerable)

```kex
groupBy(f: (X -> K)) -> {K: [X]}
```

Groups the elements by the key `f` gives each one. Each group keeps its elements in their original order.

**Parameters**

  - `f` — the key each element is grouped under

**Returns**: each key with the elements that produced it

**Examples**

```kex
[1, 2, 3, 4].groupBy { |n| n.even? }   # => { false: [1, 3], true: [2, 4] }
```

_Words by their first letter_

```kex
words.groupBy { |w| w.first.or(' ') }
```

#### `tally`

```kex
tally -> {X: Integer}
```

Counts how many times each distinct element occurs.

**Returns**: each distinct element with its count

**Examples**

```kex
["a", "b", "a"].tally   # => { "a": 2, "b": 1 }
```

#### `slices` (from Enumerable)

```kex
slices(n: Integer) -> [[X]]
```

Splits the list into consecutive pieces of `n` elements; the last piece holds whatever is left over. Ruby calls this `each_slice`.

**Parameters**

  - `n` — the piece size, at least 1

**Returns**: the pieces, in order; `[]` when `n` is less than 1

**Examples**

```kex
[1, 2, 3, 4, 5].slices(2)   # => [[1, 2], [3, 4], [5]]
```

_Rows of a table, three cells each_

```kex
cells.slices(3).map { |row| row.join(" | ") }
```

#### `windows` (from Enumerable)

```kex
windows(n: Integer) -> [[X]]
```

Returns every run of `n` consecutive elements, each overlapping the next by all but one element. Ruby calls this `each_cons`.

**Parameters**

  - `n` — the window size, at least 1

**Returns**: the windows, in order; `[]` when the list is shorter than `n` or `n` is less than 1

**Examples**

```kex
[1, 2, 3, 4].windows(2)   # => [[1, 2], [2, 3], [3, 4]]
```

_Differences between neighbours_

```kex
readings.windows(2).map { |w| w.get(1, 0) - w.get(0, 0) }
```

#### `difference`

```kex
difference(other: [X]) -> [X]
```

Returns the elements of this list that are not in `other`, in order. Duplicates in this list are kept unless `other` removes them.

**Parameters**

  - `other` — the elements to leave out

**Returns**: what remains

**Examples**

```kex
[1, 2, 2, 3].difference([2])   # => [1, 3]
```

#### `intersect`

```kex
intersect(other: [X]) -> [X]
```

Returns the distinct elements present in both lists, in this list's order.

**Parameters**

  - `other` — the list to intersect with

**Returns**: the shared elements, each once

**Examples**

```kex
[1, 2, 2, 3].intersect([3, 2, 5])   # => [2, 3]
```

#### `union`

```kex
union(other: [X]) -> [X]
```

Returns the distinct elements of both lists, this list's first and then the new ones from `other`.

**Parameters**

  - `other` — the list to add

**Returns**: every distinct element, each once

**Examples**

```kex
[1, 2, 2].union([2, 3])   # => [1, 2, 3]
```

#### `sum` (from Enumerable)

```kex
sum(f: (X -> Number)) -> Number
```

Maps each element through `f` and sums the results.

**Examples**

```kex
["hello", "hi"].sum { |s| s.count }   # => 7
```

#### `join` (from Enumerable)

```kex
join(sep: String) -> String
join -> String
```

Renders the elements and concatenates them with `sep` between neighbours, or with nothing between them when no separator is given.

Elements need not be strings. Each is rendered the way string interpolation renders it.

**Parameters**

  - `sep` — text placed between adjacent elements

**Returns**: the concatenated rendering

**Examples**

```kex
["hello", "world", "kex"].join(", ")   # => "hello, world, kex"
["a", "b", "c"].join                   # => "abc"
[1, 2, 3].join(" + ")                 # => "1 + 2 + 3"
```

#### `indexFrom`

```kex
indexFrom(pred: (X -> Bool), at: Integer) -> Integer?
```

The index of the first item `pred` holds for, counting from `at`.

#### `windowsFrom`

```kex
windowsFrom(n: Integer, left: Integer) -> [[X]]
```

The windows of `n` items, stepping down the list once; `left` is how many items are left, so no window is counted again.

#### `min`

```kex
min -> X?
```

Returns the smallest element wrapped in `Just`, or `None` for an empty list. Elements compare in the same natural order `sort` uses.

**Returns**: the smallest element, or `None`

**Examples**

```kex
[3, 1, 2].min          # => Just(1)
["pear", "fig"].min    # => Just("fig")
[].min                 # => None
```

#### `max`

```kex
max -> X?
```

Returns the largest element wrapped in `Just`, or `None` for an empty list. Elements compare in the same natural order `sort` uses.

**Returns**: the largest element, or `None`

**Examples**

```kex
[3, 1, 2].max          # => Just(3)
["pear", "fig"].max    # => Just("pear")
```

### On `[Number]`

#### `sum`

```kex
sum -> Number
```

Sums all elements. Returns `0` for an empty list.

**Examples**

```kex
[1, 2, 3].sum   # => 6
[].sum          # => 0
```

#### `product`

```kex
product -> Number
```

Multiplies all elements. Returns `1` for an empty list.

**Examples**

```kex
[1, 2, 3].product   # => 6
[].product          # => 1
```

### On `[[Y]]`

#### `flatten`

```kex
flatten -> [Y]
```

Flattens exactly one level of nesting.

**Examples**

```kex
[[1, 2], [3, 4]].flatten       # => [1, 2, 3, 4]
[[[1, 2]], [[3]]].flatten      # => [[1, 2], [3]]
```

### From [`Monoid`](algebra.md#trait-monoid)

  - [`repeat`](algebra.md#monoid-repeat) — Combines this value with itself `n` times.

### From [`Enumerable`](enumerable.md#trait-enumerable)

  - [`eachIndexed`](enumerable.md#enumerable-eachindexed) — Calls `f` with each item and its 0-based position, for its side effects.
  - [`none?`](enumerable.md#enumerable-none?) — Returns `true` when no item satisfies `pred`, the opposite of `any?`.
  - [`one?`](enumerable.md#enumerable-one?) — Returns `true` when exactly one item satisfies `pred`.
  - [`mapIndexed`](enumerable.md#enumerable-mapindexed) — Applies `f` to each item and its 0-based position, and returns the results as a list.

### Defined in other modules

  - [Algebra](algebra.md#make-list): [`identity`](algebra.md#list-identity), [`combine`](algebra.md#list-combine)
  - [Blankable](blankable.md#make-list): [`blank?`](blankable.md#list-blank?)
