---
package: tey
version: "0.2.3-dev"
source: tey/git.kex
title: Tey.Git
entities:
  - { kind: module, name: "Tey.Git" }
---

# Tey.Git

## module `Tey.Git`

### `execute` (foul)

```kex
execute(args: [String]) -> Result<RunResult, String>
```

Runs git with `args`. A value Tey did not write itself (a URL, ref or commit from a manifest or the lockfile) goes after `--end-of-options`, so one that starts with `-` is never read as an option. Plain `--` would not do: after it, `checkout` and `archive` take a revision as a path.

### `pinRef` (foul)

```kex
pinRef(url: String, selector: String, requested: String) -> Result<(String, String), String>
```

### `tags` (foul)

```kex
tags(url: String) -> Result<[String], String>
```

Returns the tags a repository publishes, newest version first. Tags that are not versions sort last. Used to resolve a range requirement and to list the Kex toolchains that can be installed.

### `defaultPin`

```kex
defaultPin(tags: [String]) -> (String, String)
```

Returns what a dependency is pinned to when nobody says: the newest stable release among `tags`, as a range that takes its later patches, such as `("tag", "~> 0.2")`. A repository without one gives its default branch.

### `commitId?`

```kex
commitId?(text: String) -> Bool
```

Returns whether `text` is a full commit id: 40 lowercase hexadecimal digits. A short id is not accepted, since it could also be a ref name.
