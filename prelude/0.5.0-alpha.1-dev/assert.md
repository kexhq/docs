---
package: prelude
version: "0.5.0-alpha.1-dev"
source: assert.kex
title: Assert
entities:
  - { kind: module, name: "Assert" }
---

# Assert

## module `Assert`

Assertions whose failure message shows what was expected and what arrived. They are written in Kex on top of `assert`.

```kex
Assert.equal("hi".upperCase, "HI")
Assert.some(users.first)
Assert.ok(Integer.parse("42"))
```

### `equal`

```kex
equal(actual: A, expected: A) -> Bool
```

Fails unless `actual` equals `expected`, reporting both.

Use it by default for comparisons: unlike `assert(a == b)`, a failure shows both values.

**Parameters**

  - `actual` — the value produced
  - `expected` — the value it should equal

**Returns**: `true` when they are equal

**Examples**

```kex
Assert.equal("hi".upperCase, "HI")
Assert.equal([1, 2, 3].sum, 6)
Assert.equal(config.get(:port), Just(8080))
```

### `notEqual`

```kex
notEqual(actual: A, expected: A) -> Bool
```

Fails when `actual` equals `expected`.

**Parameters**

  - `actual` — the value produced
  - `expected` — the value it should differ from

**Returns**: `true` when they differ

**Examples**

```kex
Assert.notEqual(newId, oldId)
```

### `truthy`

```kex
truthy(condition: Bool) -> Bool
```

Fails unless `condition` is `true`.

**Parameters**

  - `condition` — the condition that should hold

**Returns**: `true` when the condition is `true`

**Examples**

```kex
Assert.truthy("hello".contains?("ell"))
```

### `falsy`

```kex
falsy(condition: Bool) -> Bool
```

Fails unless `condition` is `false`: the opposite of `truthy`.

**Parameters**

  - `condition` — the condition that should not hold

**Returns**: `true` when the condition is `false`

**Examples**

```kex
Assert.falsy([].any? { |x| x > 0 })
```

### `some`

```kex
some(value: A?) -> Bool
```

Fails unless `value` is a `Just`.

**Parameters**

  - `value` — the optional to test

**Returns**: `true` when a value is present

**Examples**

```kex
Assert.some([1, 2].first)
Assert.some(config.get(:host))
```

### `none`

```kex
none(value: A?) -> Bool
```

Fails unless `value` is `None`.

**Parameters**

  - `value` — the optional to test

**Returns**: `true` when there is no value

**Examples**

```kex
Assert.none([].first)
Assert.none("abc".to(Integer))
```

### `ok`

```kex
ok(value: Result<A, E>) -> Bool
```

Fails unless `value` is an `Ok`.

**Parameters**

  - `value` — the result to test

**Returns**: `true` when the result succeeded

**Examples**

```kex
Assert.ok(Integer.parse("42"))
```

### `error`

```kex
error(value: Result<A, E>) -> Bool
```

Fails unless `value` is an `Error`.

**Parameters**

  - `value` — the result to test

**Returns**: `true` when the result failed

**Examples**

```kex
Assert.error(Integer.parse("4x"))
```
