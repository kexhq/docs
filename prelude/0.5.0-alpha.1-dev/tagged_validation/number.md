---
package: prelude
version: "0.5.0-alpha.1-dev"
source: tagged_validation/number.kex
title: TaggedValidation.Number
entities:
  - { kind: module, name: "TaggedValidation.Number" }
---

# TaggedValidation.Number

## module `TaggedValidation.Number`

The compile-time validators of the prelude's `Number` tags.

`Number` is in the prelude, and a prelude file that named `Issue` would make every program depend on `TaggedValidation`. So a qualified tag whose module has no `validate` companion of its own is checked by the one here: +Number.format`#.00`+ by `TaggedValidation.Number.validateFormat`. Nothing calls these at run time.

### `validateFormat`

```kex
validateFormat(source: String) -> [TaggedValidation.Issue]
```

Checks a `Number.format` pattern during compilation and reports the first character that does not fit.

**Parameters**

  - `source` — the pattern

**Returns**: the problem found, if any
