---
package: prelude
version: "0.5.0-alpha.1-dev"
source: kex/interface.kex
title: Kex.Interface
entities:
  - { kind: module, name: "Kex.Interface" }
---

# Kex.Interface

## module `Kex.Interface`

Reading the typed public surface of a compiled Kex module.

### `read`

```kex
read(path: FS.FilePath) -> Any?
```

Reads the typed public interface stored in a compiled Kex module. Returns `None` when the file does not exist, is not a `.beam` file, or has no interface chunk.

The term is a tree of tuples, lists, atoms, integers and strings, read with pattern matching and `Tuple.items`.

**Parameters**

  - `path` — the compiled .beam file to read

**Returns**: the decoded interface term, or `None`

**Examples**

```kex
Kex.Interface.read("build/runtime/beam/kex_prelude.beam")
```
