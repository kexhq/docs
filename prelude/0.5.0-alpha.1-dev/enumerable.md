---
package: prelude
version: "0.5.0-alpha.1-dev"
source: enumerable.kex
title: Enumerable
entities:
  - { kind: trait, name: "Enumerable" }
---

# Enumerable

## trait `Enumerable<T>`

The functions every collection has, built on its `reduce` and its `items`.

A type becomes `Enumerable` by implementing `reduce` and `items`; `each`, `all?`, `find`, `map`, `filter`, `sortBy`, `groupBy` and the rest are built on those two. `List`, `String`, `Map`, `Range`, `Set`, `UnorderedSet`, `Queue` and `Stack` implement it.

```kex
[1, 2, 3].all? { |n| n > 0 }            # => true
"hello".any?(~digit?)                   # => false
{ a: 1, b: 2 }.count { |k, v| v > 1 }   # => 1
(1..10).maxBy { |n| n % 7 }             # => Just(6)
```

The functions that build a new collection return lists, since the block may return anything. Some types override them to keep their own shape: `Map.filter` returns a map, `Set.map` a set, and `String.filter` a string.

```kex
[1, 2, 3].map { |n| n * 2 }              # => [2, 4, 6]
"a1b2".filter(~digit?)                   # => "12"
{ a: 1, b: 2 }.filter { |k, v| v > 1 }   # => { b: 2 }
```

When an item is a pair, as a `Map` entry is, a block with two parameters receives its two halves, so a map traversal can be written `{ |key, value| ... }`.

`sort`, `min` and `max` need items with an order of their own, and `sum` needs numbers, so they are not defaults here: a default would apply to every item type. Each collection defines them where its items allow, as `make A is Comparable => Queue<A>` does.

Implemented by [`[X]`](list.md#make-list), [`Map<K, V>`](map.md#make-map), [`Range<A>`](range.md#make-range), [`String`](string.md#make-string), [`Queue<A>`](data/queue.md#make-queue), [`Set<A>`](data/set.md#make-set), [`Stack<A>`](data/stack.md#make-stack), [`UnorderedSet<A>`](data/unordered_set.md#make-unorderedset).

### Required functions

#### `reduce`

```kex
reduce(acc: A, f: (A -> T -> A)) -> A
```

Folds the collection from the left. Every `Enumerable` type must define it; most of the other functions here are built on it.

**Parameters**

  - `acc` — the initial accumulator
  - `f` — combines the accumulator with each item

**Returns**: the final accumulator

**Examples**

```kex
[1, 2, 3].reduce(0) { |sum, n| sum + n }   # => 6
```

#### `items`

```kex
items -> [T]
```

Returns the items as a list, in iteration order. Every `Enumerable` type must define it; the functions that sort, group, slice or pair items are built on it.

**Returns**: the items, in order

**Examples**

```kex
(1..3).items       # => [1, 2, 3]
{ a: 1 }.items     # => [(:a, 1)]
```

### Provided functions

#### `each`

```kex
each(f: (T -> Void)) -> Void
```

Calls `f` with each item, for its side effects.

To build a new collection, use `map` or `filter`.

**Parameters**

  - `f` — called once per item

**Examples**

```kex
["ada", "grace"].each { |name| IO.printLine(name) }
```

_Over a map, the block takes key and value_

```kex
{ host: "localhost", port: "8080" }.each do |key, value|
  IO.printLine("${key} = ${value}")
end
```

#### `eachIndexed`

```kex
eachIndexed(f: (T -> Integer -> Void)) -> Void
```

Calls `f` with each item and its 0-based position, for its side effects.

The index is the last block parameter, so a `Map` entry can be taken whole (`|entry, i|`) or split (`|k, v, i|`).

**Parameters**

  - `f` — called with each item and its index

**Examples**

```kex
["a", "b"].eachIndexed { |s, i| IO.printLine("${i}: ${s}") }
# prints: 0: a
#         1: b
```

_Numbering the lines of a file_

```kex
text.lines.eachIndexed { |line, i| IO.printLine("${i + 1}\t${line}") }
```

#### `all?`

```kex
all?(pred: (T -> Bool)) -> Bool
```

Returns `true` when every item satisfies `pred`, and `true` for an empty collection.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: `true` when every item matches

**Examples**

```kex
[2, 4].all? { |n| n.even? }   # => true
[2, 5].all? { |n| n.even? }   # => false
[].all? { |n| n.even? }       # => true
```

_Validating every field of a form_

```kex
fields.all? { |name, value| !value.blank? }
```

#### `any?`

```kex
any?(pred: (T -> Bool)) -> Bool
```

Returns `true` when at least one item satisfies `pred`, and `false` for an empty collection.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: `true` when any item matches

**Examples**

```kex
[1, 2, 3].any? { |n| n > 2 }   # => true
[1, 2, 3].any? { |n| n > 9 }   # => false
```

_Detecting a flag among arguments_

```kex
args.any? { |a| a == "--verbose" }
```

#### `none?`

```kex
none?(pred: (T -> Bool)) -> Bool
```

Returns `true` when no item satisfies `pred`, the opposite of `any?`. An empty collection gives `true`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: `true` when nothing matches

**Examples**

```kex
[1, 2, 3].none? { |n| n > 9 }   # => true
[1, 2, 3].none? { |n| n > 2 }   # => false
```

#### `one?`

```kex
one?(pred: (T -> Bool)) -> Bool
```

Returns `true` when exactly one item satisfies `pred`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: `true` for exactly one match

**Examples**

```kex
[1, 2, 3].one? { |n| n > 2 }   # => true
[1, 2, 3].one? { |n| n > 1 }   # => false
```

#### `find`

```kex
find(pred: (T -> Bool)) -> T?
```

Returns the first item satisfying `pred`, or `None` when nothing does.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the first match, or `None`

**Examples**

```kex
[1, 2, 3].find { |n| n > 1 }   # => Just(2)
[1, 2, 3].find { |n| n > 9 }   # => None
```

_Looking a record up by one of its fields_

```kex
users.find { |u| u.email == target }.map { |u| u.name }.or("unknown")
```

#### `count`

```kex
count(pred: (T -> Bool)) -> Integer
```

Returns how many items satisfy `pred`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the number of matches

**Examples**

```kex
[1, 2, 3, 4].count { |n| n.even? }   # => 2
```

_How many lines are comments_

```kex
text.lines.count { |line| line.trim.startsWith?("#") }
```

#### `map`

```kex
map(f: (T -> B)) -> [B]
```

Applies `f` to each item and returns the results as a list.

**Parameters**

  - `f` — applied to each item

**Returns**: the results, in order

**Examples**

```kex
[1, 2, 3].map { |n| n * 2 }        # => [2, 4, 6]
["a", "b"].map(~upperCase)         # => ["A", "B"]
```

_Extracting one field from a list of records_

```kex
users.map { |u| u.email }
```

#### `mapIndexed`

```kex
mapIndexed(f: (T -> Integer -> B)) -> [B]
```

Applies `f` to each item and its 0-based position, and returns the results as a list.

The index is the last block parameter, as in `eachIndexed`.

**Parameters**

  - `f` — applied to each item and its index

**Returns**: the results, in order

**Examples**

```kex
["a", "b"].mapIndexed { |s, i| "${i}${s}" }   # => ["0a", "1b"]
```

_Building a numbered list_

```kex
items.mapIndexed { |item, i| "${i + 1}. ${item}" }.join("\n")
```

#### `filter`

```kex
filter(pred: (T -> Bool)) -> [T]
```

Returns the items for which `pred` returns `true`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the matching items, in order

**Examples**

```kex
[1, 2, 3, 4].filter { |n| n.even? }   # => [2, 4]
```

_Dropping blank lines_

```kex
text.lines.filter { |line| !line.trim.empty? }
```

#### `into`

```kex
into(f: (T -> [B])) -> [B]
```

Applies `f`, which returns a list, to each item and concatenates the results.

Use it when each item expands into zero or more results; `map` would give a list of lists.

**Parameters**

  - `f` — applied to each item, returning a list

**Returns**: all the results, concatenated

**Examples**

```kex
[[1, 2], [3]].into { |xs| xs }            # => [1, 2, 3]
["a b", "c"].into { |s| s.split(" ") }    # => ["a", "b", "c"]
```

_Every tag used across a list of posts_

```kex
posts.into { |p| p.tags }
```

#### `filterMap`

```kex
filterMap(f: (T -> B?)) -> [B]
```

Applies `f`, which returns an `Optional`, to each item and returns the present values, unwrapped.

It filters and maps in one pass. Use it when the test and the transformation are the same step, as in parsing, where each item either gives a value or does not.

**Parameters**

  - `f` — applied to each item, returning an optional

**Returns**: the present values, unwrapped, in order

**Examples**

```kex
["1", "x", "3"].filterMap { |s| s.to(Integer) }   # => [1, 3]
```

_Looking several keys up at once, skipping the missing ones_

```kex
keys.filterMap { |k| config.get(k) }
```

#### `reject`

```kex
reject(pred: (T -> Bool)) -> [T]
```

Returns the items for which `pred` returns `false`, the opposite of `filter`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the items that fail it, in order

**Examples**

```kex
(1..6).reject(~even?)   # => [1, 3, 5]
```

#### `partition`

```kex
partition(pred: (T -> Bool)) -> ([T], [T])
```

Splits the items into those `pred` accepts and those it rejects, each in order.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the accepted items, then the rejected ones

**Examples**

```kex
(1..5).partition(~even?)   # => ([2, 4], [1, 3, 5])
```

#### `sortBy`

```kex
sortBy(f: (T -> B)) -> [T]
```

Returns the items sorted by the key `f` gives each one, smallest key first. Items with equal keys keep their order.

**Parameters**

  - `f` — the key each item is sorted by

**Returns**: the items, sorted

**Examples**

```kex
{ b: 1, a: 2 }.sortBy { |k, v| v }   # => [(:b, 1), (:a, 2)]
```

#### `minBy`

```kex
minBy(f: (T -> B)) -> T?
```

Returns the item with the smallest `f` key, or `None` when there are none. The first of several tying items wins.

**Parameters**

  - `f` — the key each item is compared by

**Returns**: the item with the smallest key, or `None`

**Examples**

```kex
(1..10).minBy { |n| (n - 4).abs }   # => Just(4)
```

#### `maxBy`

```kex
maxBy(f: (T -> B)) -> T?
```

Returns the item with the largest `f` key, or `None` when there are none. The first of several tying items wins.

**Parameters**

  - `f` — the key each item is compared by

**Returns**: the item with the largest key, or `None`

**Examples**

```kex
(1..10).maxBy { |n| n % 7 }   # => Just(6)
```

_The largest entry of a map by value_

```kex
scores.maxBy { |name, score| score }
```

#### `sum`

```kex
sum(f: (T -> Number)) -> Number
```

Maps each item through `f` and sums the results.

**Parameters**

  - `f` — the number each item contributes

**Returns**: the total, `0` when there are no items

**Examples**

```kex
{ a: 1, b: 2 }.sum { |k, v| v }   # => 3
```

#### `groupBy`

```kex
groupBy(f: (T -> K)) -> {K: [T]}
```

Groups the items by the key `f` gives each one. Each group keeps its items in order.

**Parameters**

  - `f` — the key each item is grouped under

**Returns**: each key with the items that produced it

**Examples**

```kex
(1..4).groupBy(~even?)   # => { false: [1, 3], true: [2, 4] }
```

#### `take`

```kex
take(n: Integer) -> [T]
```

Returns the first `n` items.

**Parameters**

  - `n` — how many items to keep

**Returns**: at most `n` items, in order

**Examples**

```kex
Set.from([3, 1, 2]).take(2)   # => [1, 2]
```

#### `drop`

```kex
drop(n: Integer) -> [T]
```

Returns the items after the first `n`.

**Parameters**

  - `n` — how many items to leave out

**Returns**: the rest of the items, in order

**Examples**

```kex
Set.from([3, 1, 2]).drop(2)   # => [3]
```

#### `takeWhile`

```kex
takeWhile(pred: (T -> Bool)) -> [T]
```

Returns the longest leading run of items satisfying `pred`.

**Parameters**

  - `pred` — the test applied to each item

**Returns**: the leading items that pass, in order

**Examples**

```kex
(1..10).takeWhile { |n| n * n < 20 }   # => [1, 2, 3, 4]
```

#### `zip`

```kex
zip(other: [B]) -> [(T, B)]
```

Pairs each item with the corresponding element of `other`, stopping at the end of the shorter of the two.

**Parameters**

  - `other` — the elements to pair with

**Returns**: the pairs, in order

**Examples**

```kex
('a'..'c').zip([1, 2, 3])   # => [('a', 1), ('b', 2), ('c', 3)]
```

#### `join`

```kex
join(separator: String) -> String
```

Renders the items and concatenates them with `separator` between neighbours.

**Parameters**

  - `separator` — text placed between adjacent items

**Returns**: the concatenated rendering

**Examples**

```kex
(1..3).join(", ")   # => "1, 2, 3"
```

#### `contains?`

```kex
contains?(value: T) -> Bool
```

Returns `true` when `value` is one of the items.

**Parameters**

  - `value` — the item to look for

**Returns**: `true` when it is present

**Examples**

```kex
Queue.from([1, 2]).contains?(2)   # => true
```

#### `slices`

```kex
slices(n: Integer) -> [[T]]
```

Splits the items into consecutive pieces of `n`; the last piece holds whatever is left over.

**Parameters**

  - `n` — the piece size, at least 1

**Returns**: the pieces, in order; `[]` when `n` is less than 1

**Examples**

```kex
(1..5).slices(2)   # => [[1, 2], [3, 4], [5]]
```

#### `windows`

```kex
windows(n: Integer) -> [[T]]
```

Returns every run of `n` consecutive items, each overlapping the next by all but one item.

**Parameters**

  - `n` — the window size, at least 1

**Returns**: the windows, in order

**Examples**

```kex
(1..4).windows(2)   # => [[1, 2], [2, 3], [3, 4]]
```


