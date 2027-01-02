---
package: prelude
version: "0.5.0-alpha.1-dev"
source: bool.kex
title: Bool
entities:
  - { kind: make, name: "Bool" }
---

# Bool

## type `Bool`

Implements [`Blankable`](blankable.md#trait-blankable).

Functions on `true` and `false`.

### `not`

```kex
not -> Bool
```

Returns the negation of this boolean, the same as `!flag`.

It reads better than `!` at the end of a chain.

**Returns**: `false` for `true`, and `true` for `false`

**Examples**

```kex
true.not    # => false
false.not   # => true
```

_At the end of a chain_

```kex
book.borrowed?.not
```

### Defined in other modules

  - [Blankable](blankable.md#make-bool): [`blank?`](blankable.md#bool-blank?)
