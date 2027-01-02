---
package: prelude
version: "0.5.0-alpha.1-dev"
source: kex.kex
title: Kex
entities:
  - { kind: module, name: "Kex" }
  - { kind: function, name: "followedBy" }
  - { kind: function, name: "atom?" }
---

# Kex

## module `Kex`

The running toolchain: its backend and version, and what every module is.

```kex
Kex.BACKEND                        # => Interpreter
Kex.BACKEND.compiled?              # => false
Kex.VERSION.release                # => "0.4.0"
Net.Socket.TLS.module.supported?   # => false under `kex -R`
```

### `BACKEND` (foul)

```kex
BACKEND -> Backend
```

The backend running this program. Ask it with `interpreted?`, `compiled?` or `beam?`.

It is `foul`, as `VERSION` and `BUILD_ARGS` are: the answer belongs to how the program is run, not to the program.

**Returns**: the running backend

**Examples**

```kex
Kex.BACKEND   # => Interpreter
```

### `VERSION` (foul)

```kex
VERSION -> Version
```

This build's version.

It is `foul`: the answer belongs to the toolchain the program runs on. A `compiled do` block may read it, and bakes in the version that builds it.

**Returns**: the running toolchain's version

**Examples**

```kex
Kex.VERSION.major     # => 0
Kex.VERSION.release   # => "0.4.0-alpha.2"
```

_Reporting the version in a tool's output_

```kex
IO.printLine("built with Kex ${Kex.VERSION.number}")
```

### `BUILD_ARGS` (foul)

```kex
BUILD_ARGS -> {String: String}
```

The build's settings, given on the command line as `kex --define KEY=VALUE` (repeatable). Only compile-time code reads them: bind what a program needs to a constant in a `compiled do` block, and the build bakes the value in. Read anywhere else, it is a compile error, since the settings exist only while the program is built.

The settings are part of the compile-time cache's key: changing one evaluates the blocks again.

 [Map<String, String>] each setting's value by its key

 A build tag, with a fallback for a build that sets none   compiled do     let BUILD_TAG = Kex.BUILD_ARGS.get("build_tag", "dev")   end

 A switch   compiled do     let TRACING = Kex.BUILD_ARGS.get("tracing", "off") == "on"   end

### `load` (foul)

```kex
load(path: String) -> Result<LoadedModule, String>
```

Loads the compiled module at `path`, replacing any older version of it already loaded. See `Kex.LoadedModule`.

**Parameters**

  - `path` — a `.beam` file written by `kex --compile`

**Returns**: the module, or why it could not be loaded

**Examples**

```kex
let theme = Kex.load("build/kex_theme.beam").try
```

### `loaded` (foul)

```kex
loaded(name: Atom) -> LoadedModule?
```

Returns the module already loaded under `name`, or `None`.

**Parameters**

  - `name` — the module's BEAM name

**Returns**: the module

**Examples**

_Loading only once_

```kex
let theme = Kex.loaded(:kex_theme).or(Kex.load(path).try)
```

### `hash`

```kex
hash(value: Any) -> Integer
```

Returns a non-cryptographic hash of any value, an `Integer` from 0 to 2^32 - 1 that is the same for equal values.

It is cheap to compute over a large structure, which suits noticing when data has changed. The number is stable only within one running program: it differs between the interpreter and the BEAM and may change between Kex versions, so do not store or send it. Use `Digest` for that, or where someone could choose inputs to collide.

**Parameters**

  - `value` — the value to hash

**Returns**: the hash, from 0 up to 2^32 - 1

**Examples**

_Noticing that a project's files changed_

```kex
let stamp = Kex.hash(paths.map { |path| (path, FS.File.info(path).try) })
```

## type `Backend`

The backend running the program: the tree-walking `Interpreter`, the `Beam` virtual machine, `JavaScript`, or `Native` machine code.

It names how the program was compiled, not where it runs. To ask whether something works here, ask the module: `FS.module.supported?`, `System.module.supports?(:run)`.

**Variants**

  - `Interpreter`
  - `Beam`
  - `JavaScript`
  - `Native`

### Functions

#### `interpreted?`

```kex
interpreted? -> Bool
```

Returns `true` for the tree-walking interpreter.

**Returns**: `true` for `Interpreter`

**Examples**

```kex
Kex.BACKEND.interpreted?   # => true under `kex -R file.kex`
```

#### `compiled?`

```kex
compiled? -> Bool
```

Returns `true` for a backend that runs compiled code.

**Returns**: `true` for every backend but the interpreter

**Examples**

```kex
Kex.BACKEND.compiled?   # => true under `kex file.kex`
```

#### `beam?`

```kex
beam? -> Bool
```

Returns `true` for the BEAM virtual machine, which the web server and clustering need.

**Returns**: `true` for `Beam`

**Examples**

```kex
Kex.BACKEND.beam?   # => true under `kex file.kex`
```

## record `FunctionInfo`

One public function of a module, as `X.module` lists it: one entry for each arity it is declared at.

```kex
Math.module.functions.any? { |f| f.name == "sqrt" }   # => true
```

**Fields**

  - `name` : [String](string.md#make-string)
  - `arity` : [Integer](integer.md#make-integer)
  - `signature` : [String](string.md#make-string)



## record `Module`

A module, as the compiler describes it. Every module has one, the program's own included: `X.module`, where `module` is a keyword. Nothing declares it.

`name` and `functions` are the same on every backend. `supported?`, `whyNot` and `unsupported` answer for the backend and the machine running the program: a function is supported when every intrinsic it reaches, through the functions it calls, exists here and is usable now (the interpreter has no sockets; TLS needs Erlang's `ssl` application).

`X.module.supports?(:f)` asks the same about one function. The literal atom names a public function of `X`, every overload of it: a name `X` does not declare is a check error.

```kex
Net.Socket.TLS.module.name                  # => "Net.Socket.TLS"
Net.Socket.TLS.module.supported?            # => false under `kex -R`
Net.Socket.TLS.module.supports?(:connect)  # => true on BEAM with ssl
System.module.supports?(:run)             # => true, except in a browser
```

`whyNot` says why, for the first function that cannot run: on BEAM without `ssl`, `Just("the ssl application is not available")`.

**Fields**

  - `name` : [String](string.md#make-string)
  - `functions` : [FunctionInfo]
  - `supported?` : [Bool](bool.md#make-bool)
  - `whyNot` : [String](string.md#make-string)?
  - `unsupported` : [FunctionInfo]



## record `Version`

The version of the Kex toolchain running a program, as `Kex.VERSION` holds it. `kex --version` and the REPL banner report the same numbers.

**Examples**

```kex
Kex.VERSION.major      # => 0
Kex.VERSION.revision   # => Just("a1b2c3d")
Kex.VERSION.number     # => "0.4.0 (a1b2c3d)"
```

**Fields**

  - `major` : [Integer](integer.md#make-integer)
  - `minor` : [Integer](integer.md#make-integer)
  - `patch` : [Integer](integer.md#make-integer)
  - `revision` : [String](string.md#make-string)?
  - `preRelease` : [String](string.md#make-string) (optional)

Implements [`Comparable`](comparable.md#trait-comparable).

### Functions

Versions order by release, the way semantic versioning orders them: major, minor and patch numerically, then a pre-release below its release (`0.4.0-rc.1 < 0.4.0`). The revision is build metadata and does not take part, so two builds of one release compare `Equal`.

#### `tuple`

```kex
tuple -> (Integer, Integer, Integer, String?)
```

Returns the major, minor and patch numbers and the revision as a tuple, for destructuring.

**Returns**: major, minor, patch, revision

**Examples**

```kex
let (major, minor, patch, revision) = Kex.VERSION.tuple
major   # => 0
```

#### `release`

```kex
release -> String
```

Returns the version as `0.4.0`, or `0.4.0-rc.1` for a pre-release. Version ranges are matched against this string.

**Returns**: the release string

**Examples**

```kex
Kex.VERSION.release   # => "0.4.0-alpha.2"
```

#### `number`

```kex
number -> String
```

Returns `release` followed by the build revision, if there is one. This is what `kex --version` and the REPL banner print.

**Returns**: the full version string

**Examples**

```kex
Kex.VERSION.number   # => "0.4.0-alpha.2 (219e625)"
```

_Reporting the toolchain in a tool's output_

```kex
IO.printLine("built with Kex ${Kex.VERSION.number}")
```

#### `compare` (from Comparable)

```kex
compare(other: Version) -> Ordering
```

Compares this version with `other` by release.

Pre-release channels compare one dot-separated part at a time: numeric parts numerically, below any named part; named parts as strings; and a channel that runs out first is the lower (`rc < rc.1`).

**Parameters**

  - `other` — the version to compare against

**Returns**: how this version orders against `other`

**Examples**

```kex
Kex.VERSION.compare(Kex.VERSION)   # => Equal
```

_Requiring a minimum toolchain_

```kex
let floor = Kex.Version { major: 0, minor: 4, patch: 0, revision: None }
Kex.VERSION >= floor   # => true
```

### From [`Comparable`](comparable.md#trait-comparable)

  - [`max`](comparable.md#comparable-max) — Returns the larger of this value and `other`, or this value when they are equal.
  - [`min`](comparable.md#comparable-min) — Returns the smaller of this value and `other`, or this value when they are equal.
  - [`clamp`](comparable.md#comparable-clamp) — Returns this value limited to `low`..`high`: `low` when it is below, `high` when it is above, and the value itself otherwise.
  - [`<`](comparable.md#comparable-op-lt) — Returns `true` when this value orders before `other`.
  - [`==`](comparable.md#comparable-op-eq-eq) — Returns `true` when this value compares `Equal` to `other`.
  - [`>`](comparable.md#comparable-op-gt) — Returns `true` when this value orders after `other`.
  - [`<=`](comparable.md#comparable-op-lt-eq) — Returns `true` when this value orders before `other` or equal to it.
  - [`>=`](comparable.md#comparable-op-gt-eq) — Returns `true` when this value orders after `other` or equal to it.

## record `LoadedModule`

A compiled module loaded into the running program by `Kex.load`.

It is for programs that pick their code at run time, such as a site generator rendering a theme's templates or a plugin host. Compile the source once with `kex --compile -o <dir>`, then load the `.beam` and call into it as often as needed.

Top-level declarations of `<stem>.kex` compile into the module `kex_<stem>`, in `kex_<stem>.beam`. Give each generated file a distinct name, or put its declarations inside a `module`, whose functions compile into `Kex.<Name>`.

Only the BEAM backend can load modules; under the interpreter `Kex.load` returns an `Error`.

```kex
let theme = Kex.load("cache/kex_theme_3f2a.beam").try
let html = theme.call(:render, [context]).try
```

**Fields**

  - `name` : [Atom](atom.md#make-atom)

### Functions

#### `call` (foul)

```kex
call(function: Atom, arguments: [Any]) -> Result<Any, String>
```

Calls the module's function `function` with `arguments`.

A failure inside the call returns an `Error` describing it, as does a function the module does not export with that many arguments. A `foul` function takes a hidden extra argument for its capabilities, so only pure functions can be called this way.

**Parameters**

  - `function` — the function's name
  - `arguments` — its arguments, in order

**Returns**: what the function returned, or why the call failed

**Examples**

```kex
theme.call(:render, [context])   # => Ok("<html>...")
```

## function `followedBy`

```kex
followedBy(f: (A -> B), g: (B -> C)) -> A -> C
```

Returns a function that applies `f`, then `g` to what `f` returned.

**Parameters**

  - `f` — the function applied first
  - `g` — the function applied to what `f` returns

**Returns**: the composed function

**Examples**

```kex
let inc(n: Integer) -> Integer = n + 1
let double(n: Integer) -> Integer = n * 2

(~inc).followedBy(~double)(3)   # => 8
(~double).followedBy(~inc)(3)   # => 7
```

_Building a step for +map+_

```kex
[1, 2].map((~double).followedBy { |n| "#${n}" })   # => ["#2", "#4"]
```

## function `atom?`

```kex
atom?(value: A) -> Bool
```

Returns `true` when `value` is an atom, such as `:ok`. Universal: reachable on every type through UFCS, so it answers where the static type is `Any`. A `Bool`, `None` and a constructor such as `Red` are values of their own types, not atoms.

On the BEAM a constructor is spelled as an atom of its name, so an atom written like one of the program's constructors or type names (`:Red` next to `type Color = Red | Green`) answers as that constructor or type would, just as `Type.of` does. Lower-case atoms never collide.

**Parameters**

  - `value` — any value

**Returns**: whether the value is an atom

**Examples**

```kex
:ok.atom?      # => true
"ok".atom?     # => false
true.atom?     # => false
```
