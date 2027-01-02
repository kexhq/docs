---
package: tey
version: "0.2.3-dev"
source: tey/manifest.kex
title: Tey.Manifest
entities:
  - { kind: module, name: "Tey.Manifest" }
---

# Tey.Manifest

## module `Tey.Manifest`

### `settingName?`

```kex
settingName?(name: String) -> Bool
```

Returns `true` when `name` can name a build setting: what the compiler's `--define KEY=VALUE` takes as a key, so not empty, and no `=` or space.

### `defineUsage` (constant)

```kex
defineUsage : String
```

What a `define(...)` that cannot be read is told.



### `settingFrom`

```kex
settingFrom(text: String) -> Result<BuildSetting, String>
```

Reads `KEY=VALUE`, as `tey build -D` takes it, into a `BuildSetting`.

### `withSettings`

```kex
withSettings(package: ManifestPackage, overrides: [BuildSetting]) -> ManifestPackage
```

Returns `package` with `overrides` applied to its build settings: one with a name the package defines replaces that value, and any other is added.

### `sourceFolder?`

```kex
sourceFolder?(name: String) -> Bool
```

Returns `true` when `name` can be a source folder: a plain, non-hidden directory name at the package's top, not a path, since the name becomes the first part of every module in it.

### `reservedCommands` (constant)

```kex
reservedCommands : [String]
```

The command names Tey handles itself, which a `command(...)` may not take. `tey test` must mean the same in every checkout, so a manifest that redefines one fails to read.

The list lives here because the reader enforces it; `Tey.Cli` is built on this module, so taking the list from its commands would be a cycle. Keep the two in step by hand: one `.command(...)` in `Tey.Cli`, one name here. The first word is enough, so `kex` covers every `kex ...` subcommand.



### `read` (foul)

```kex
read(text: String) -> Result<ManifestPackage, String>
```

Reads the text of a `package.kex` into a `ManifestPackage`, or returns the first problem found.

A text is parsed once for each run of Tey, however many commands and build tasks ask for it: parsing starts the compiler, and a workspace build reads the same few manifests a hundred times.

### `parse`

```kex
parse(text: String) -> Result<ManifestPackage, String>
```

Parses the text of a `package.kex` with `Kex.AST`, so the manifest follows the same grammar as any Kex file, comments and multi-line calls included.

### `readWorkspace`

```kex
readWorkspace(text: String) -> Result<ManifestWorkspace, String>
```

Reads a virtual-workspace manifest: a `package.kex` whose root is `workspace`, with no package of its own. For a package that is also a workspace root, `read` returns the workspace in `manifestWorkspace`.

### `readLocal`

```kex
readLocal(text: String) -> Result<[LocalOverride], String>
```

Reads the text of a `package.local.kex`: the `local("name", path: "...")` overrides that point a dependency at a local checkout. Returns an error for anything else in the file, or for a package overridden twice.

### `withinPackage?`

```kex
withinPackage?(path: String) -> Bool
```

Whether `path` names something inside the package it is written in: not absolute, and with no `..` segment. An empty path is the package itself.

## type `DependencySource`

**Variants**

  - `WorkspaceSource`
  - `GitSource(String, String, String, String)`
  - `PathSource(String)`



## record `Dependency`

**Fields**

  - `manifestName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `manifestSource` : [DependencySource](#type-tey-manifest-dependencysource)
  - `manifestGroups` : [[String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)] (optional)



## record `ManifestWorkspace`

**Fields**

  - `memberPatterns` : [[String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)] (optional)



## record `LocalOverride`

**Fields**

  - `localName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `localPath` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)



## record `Target`

**Fields**

  - `name` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `entrypoint` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `install?` : [Bool](../../../prelude/0.5.0-alpha.1-dev/bool.md#make-bool) (optional)



## record `PluginCapability`

**Fields**

  - `capabilityKind` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `capabilityValues` : [[String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)] (optional)



## record `PluginOption`

**Fields**

  - `optionName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `optionType` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)



## record `PluginOperation`

**Fields**

  - `operationName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `operationEntrypoint` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `operationOptions` : [[PluginOption](#record-tey-manifest-pluginoption)] (optional)



## record `Plugin`

**Fields**

  - `pluginNamespace` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `pluginTeyRequirement` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `pluginCapabilities` : [[PluginCapability](#record-tey-manifest-plugincapability)] (optional)
  - `pluginCommands` : [[PluginOperation](#record-tey-manifest-pluginoperation)] (optional)
  - `pluginGenerators` : [[PluginOperation](#record-tey-manifest-pluginoperation)] (optional)



## record `Command`

A project-specific command, run as `tey <name>`. It puts tasks such as running the linter in the manifest, where a newcomer looks, instead of a Makefile or a `bin/` script.

A name is one word, optionally grouped with a colon: `db:migrate`, `assets:build`.

**Fields**

  - `commandName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `commandRun` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `commandDescription` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)



## record `Toolchain`

A toolchain package: the compiler executable with the runtime and standard library it was built with, installed together so they always match. Kex's own `package.kex` declares one, so the reader must understand it for any tey command to work in the compiler's checkout.

Fields are prefixed, as in `Command`, because a bare `compiler` would be read as a function call on a receiver of unknown type before it is read as a field here.

**Fields**

  - `toolchainName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `toolchainCompiler` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `toolchainRuntime` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `toolchainStdlib` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)



## record `BuildSetting`

A build setting, from `package.kex`:

```kex
define("build_tag", default: "dev")
define("api_url", env: "SHOP_API_URL", default: "http://localhost:4000")
define("release", env: "SHOP_RELEASE")
```

Compile-time code reads it as `Kex.BUILD_ARGS.get("api_url", ...)`, because Tey passes each one to the compiler as `--define api_url=...`. Its value is `-D api_url=...` on `tey build`, `run` or `test` when given, else the `env:` variable when it is set, else `default:`; one with none of them fails the build. `Tey.Commands.resolvedSettings` decides, when the package is built, so reading a manifest never depends on the shell.

Fields are prefixed, as in `Command`.

**Fields**

  - `settingName` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `settingValue` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)? (optional)
  - `settingEnv` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)? (optional)



## record `ManifestPackage`

**Fields**

  - `name` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)
  - `version` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `description` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `license` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `packageKexRequirement` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `packageOtpRequirement` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `entrypoint` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `sourceFolders` : [[String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string)] (optional)
  - `manifestDependencies` : [Dependency] (optional)
  - `targets` : [[Target](#record-tey-manifest-target)] (optional)
  - `commands` : [[Command](#record-tey-manifest-command)] (optional)
  - `consoleInit` : [String](../../../prelude/0.5.0-alpha.1-dev/string.md#make-string) (optional)
  - `manifestToolchain` : Toolchain? (optional)
  - `manifestWorkspace` : [ManifestWorkspace](#record-tey-manifest-manifestworkspace)? (optional)
  - `plugins` : [[Plugin](#record-tey-manifest-plugin)] (optional)
  - `buildSettings` : [[BuildSetting](#record-tey-manifest-buildsetting)] (optional)


