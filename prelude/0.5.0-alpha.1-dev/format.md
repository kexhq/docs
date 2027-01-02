---
package: prelude
version: "0.5.0-alpha.1-dev"
source: format.kex
title: Format
entities:
  - { kind: module, name: "Format" }
---

# Format

## module `Format`



## record `PatternError`

What the format patterns share: `NumberFormat` (built by `Number.format`) and `DateFormat` (built by `Date.format`) both report a pattern they cannot read with a `Format.PatternError`.

The error `NumberFormat.parse` and `DateFormat.parse` return for a pattern they cannot read. It says where the pattern goes wrong and why, for the pattern's author to fix.

```kex
match NumberFormat.parse(pattern) do
  Ok(format) => 1.5.to(String, format)
  Error(e) => die("bad pattern at ${e.position}: ${e.message}")
end
```

**Fields**

  - `position` : [Integer](integer.md#make-integer)
  - `message` : [String](string.md#make-string)


