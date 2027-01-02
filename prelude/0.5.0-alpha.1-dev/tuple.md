---
package: prelude
version: "0.5.0-alpha.1-dev"
source: tuple.kex
title: Tuple
entities:
  - { kind: make, name: "Tuple" }
---

# Tuple

## type `Tuple`

A fixed-size group of values, written `(a, b)`. A tuple's size and the type of each position are part of its type, and `List` functions do not apply to it: destructure it, match on it, or convert it with `items`.

```kex
let (name, age) = ("Ada", 36)
[1, 2, 3].partition { |n| n.even? }   # => ([2], [1, 3])
```

### `items`

```kex
items -> [Any]
```

Returns the tuple's elements as a list.

The list is typed `[Any]`, so the type of each position is lost. When you know the shape, destructuring (`let (a, b) = pair`) is usually clearer.

**Returns**: the elements, in order

**Examples**

```kex
(1, "a").items   # => [1, "a"]
```

_Iterating over a pair_

```kex
("host", "port").items.each { |s| IO.printLine(s) }
```


