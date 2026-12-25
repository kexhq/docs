---
id: "guide-0-4-0-rc-7-compound-types"
title: "Compound values"
description: "Group values into lists, tuples, maps and ranges, and transform them with UFCS chains."
path: "/guide/0.4.0-rc.7/overview/compound-types/"
draft: false
template: "page"
---
The [Values chapter](../../values/) introduced individual numbers, strings, and booleans. Lists, tuples, maps, and ranges let you group or generate values. Start with a list of values of one type.

## Lists

A list holds several values of the same type:

```kex
let nums = [1, 2, 3]         # [Integer]
let chars = ['a', 'b', 'c']  # [Char]
let bools = [true, false]    # [Bool]
let strings = ["ABC", "D"]   # [String]
```

Write a list between `[` and `]`, with commas between its elements.

The standard library provides functions for working with lists. This example keeps even numbers, squares them, and adds the squares:

```kex
main do
  let numbers = [1, 2, 3, 4, 5]

  let evens = numbers.filter { |n| n.even? } # => [2, 4]
  let squares = evens.map { |n| n * n }      # => [4, 16]
  let sum = squares.sum                      # => 20
  let f = numbers.first                      # => Just(1)
  let last = numbers[4]                      # => Just(5)

  IO.printLine(evens)
  IO.printLine(squares)
  IO.printLine(sum)
  IO.printLine(f)
  IO.printLine(last) # printLine won't display Just
end
```

```output filename="OUTPUT"
[2, 4]
[4, 16]
20
1
5
```

`filter` keeps the even elements, `map` squares them, and `sum` adds the squares. Indexing with `[4]` finds the fifth element because positions start at zero. A list might be too short to have a fifth element, or a first one, so both answers come wrapped in `Just`, or are `None` when there is nothing there. The [Optional](../../types/optional/) chapter explains how to work with these.

`{ |n| n.even? }` is a block: a small function without a name, which `filter` calls once for each element. [Functions and blocks](../../functions/#blocks-and-lambdas) covers blocks in more detail.

Use `|` to put one element at the start of a list. The spread operator `...` inserts every element of one list into another:

```kex
let original = [2, 3]
let prepended = [1 | original]      # [1, 2, 3]
let expanded = [0, ...original, 4]  # [0, 2, 3, 4]
```

You can take a list apart with a pattern:

```kex
main do
  let list = [10, 20, 30, 40]   # [Integer]
  let [first | rest]    = list  # first : Integer, rest : [Integer]
  let [f, s, t | other] = list  # f, s, t : Integer, other : [Integer]

  IO.printLine(first)
  IO.printLine(rest)
  IO.printLine(f)
  IO.printLine(s)
  IO.printLine(t)
  IO.printLine(other)
end
```

```output filename="OUTPUT"
10
[20, 30, 40]
10
20
30
[40]
```

In a pattern, `|` separates the first element from the rest. Commas bind individual elements in order.

Lists can also contain other lists:

```kex
let original = [2, 3]
let list = [[1], original, [4, 5]]  # [[1], [2, 3], [4, 5]]
```

## Tuples

A tuple can hold values of different types. You can take it apart with a pattern similar to a list pattern:

```kex
let location = ("Lisbon", 38.72, -9.14)  # (String, Float, Float)

let (city, lat, lon) = location
```

Use `_` for a value you do not need:

```kex
let location = ("Lisbon", 38.72, -9.14)  # (String, Float, Float)

let (_, lat, lon) = location
```

## Maps

A map associates keys with values. This one maps atom keys to integer scores:

```kex
let scores = {
  alice: 95,
  bob: 72,
  carol: 88
}
# scores : {Atom: Integer}

let aliceScore = scores[:alice] # Integer?
```

You can filter and transform map entries too:

```kex
main do
  let scores = {
    alice: 95,
    bob: 72,
    carol: 88
  }

  let carolScore = scores[:carol]
  let evenScores = scores.filter { |_, s| s.even? }
  let justScores = scores.map { |_, s| s }

  IO.printLine(carolScore)
  IO.printLine(evenScores)
  IO.printLine(justScores)
  IO.printLine(justScores.sum / justScores.count)
end
```

```output filename="OUTPUT"
88
{ bob: 72, carol: 88 }
[95, 72, 88]
85
```

> [!NOTE]
> Maps are useful when you want to look up a value by key. A list is better when its position and order matter.

Maps can represent structured data such as JSON objects. The `JSON` module provides `parse` and `stringify` for converting between JSON text and Kex values.

## Ranges

A range describes values between two endpoints:

```kex
let first10 = (1..10)
let alphabet = ('a'..'z')
```

These ranges include both endpoints. The `items` function converts a range to a list:

```kex
main do
  let first10 = (1..10)
  let alphabet = ('a'..'z')

  IO.printLine(first10.items)
  IO.printLine(alphabet.items)
end
```

```output filename="OUTPUT"
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
```

You can also iterate through a range without creating a new list:

```kex
main do
  (1..10).each do |i|
    IO.printLine("${i}. Item")
  end
end
```

```output filename="OUTPUT"
1. Item
2. Item
3. Item
4. Item
5. Item
6. Item
7. Item
8. Item
9. Item
10. Item
```

See the [standard library](/prelude/) for the full List, Map, Range and Enumerable APIs.

Continue with [Functions and blocks](../../functions/).
