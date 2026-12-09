---
id: "guide-0-4-0-beta-4-packages"
title: "Packages and tooling"
description: "Create a project with Tey, split it into modules, add tests, commands and Git dependencies, and publish a library."
path: "/guide/0.4.0-rc.5/packages/"
draft: false
template: "page"
---
A single `.kex` file was enough for every program in this guide so far. Real projects grow, though: they get more files, tests, other people's libraries and a few scripts that somebody has to remember how to run. That is what **Tey** is for. It is the package manager and project tool of Kex, a bit like Cargo for Rust or Mix for Elixir: it creates projects, fetches their dependencies, builds, runs and tests them, and even installs the Kex compiler itself.

Throughout this chapter we will build a small application for a pub, which keeps track of the drinks on a tab.

## Creating a package

`tey new` creates a new directory with everything a package needs:

```sh
tey new pub --app
```

```output filename="OUTPUT"
Creating an application package pub in pub
  create  src
  create  spec
  create  package.kex
  create  src/main.kex
  create  README.md
  create  .gitattributes
  create  .gitignore
  create  AGENTS.md
  create  CLAUDE.md
  create  .claude/skills/kex/SKILL.md
```

Here is what these files are for:

| Path | Purpose |
| --- | --- |
| `package.kex` | The manifest: the package's name, version and dependencies |
| `src/` | The source code. `src/main.kex` is the entry point of an application |
| `spec/` | The specs, named `*.spec.kex` |
| `README.md` | A starting point for the documentation |
| `.gitignore`, `.gitattributes` | Keep the build output out of Git, and help Git merge `tey.lock` |
| `AGENTS.md`, `CLAUDE.md`, `.claude/` | Pointers for AI coding agents. Leave them out with `--skip-agent` |

The generated entry point is an ordinary program, which already receives the command-line arguments:

```kex filename="src/main.kex"
main(args) do
  IO.printLine("Hello from pub!")
end
```

Run it from anywhere inside the package with `tey run`:

```sh
cd pub
tey run
```

```output filename="OUTPUT"
Hello from pub!
```

### Applications and libraries

There are two kinds of packages. An **application** has an entry point and can be run, while a **library** only has modules for other packages to use. Pass `--app` or `--lib` to say which one you want; without either, `tey new` asks. To turn a directory you already have into a package, use `tey init` (or `tey init --lib`) inside it.

## The manifest

`package.kex` describes the package. It is written in Kex, so it can have comments:

```kex filename="package.kex"
package "pub" do
  version("0.1.0")
  description("A Kex package")
  kex(">= 0.3.0")

  # Project commands, run as "tey NAME" and listed by "tey help":
  # command("bench", run: "script/bench.kex", description: "Run the benchmarks")

  entrypoint("src/main.kex")

  target("pub", entrypoint: "src/main.kex")
end
```

| Declaration | Meaning |
| --- | --- |
| `version("0.1.0")` | The package's own version |
| `description("...")` | One line about what the package is for |
| `kex(">= 0.3.0")` | The Kex versions the package works with |
| `license("MIT")` | The license it is released under |
| `entrypoint("src/main.kex")` | What `tey run` runs. Libraries have none |
| `target("pub", entrypoint: ...)` | A program `tey build` produces |
| `command(...)` | A command of your own, see [below](#project-commands) |
| `tey("name", git: ...)` | A dependency, see [below](#dependencies) |

Set `kex(...)` to the oldest version you have actually tested with. Tey refuses to use the package with a compiler that doesn't satisfy it.

The manifest is checked strictly. A misspelled declaration is an error, so it cannot silently go missing. Our British friends will find this out quickly:

```kex filename="package.kex"
package "pub" do
  version("0.1.0")
  licence("MIT")  # ERROR: /path/to/pub/package.kex: unknown declaration `licence`
end
```

## Modules in `src/`

The tab deserves a module of its own. Inside a package, `src/` is where modules are found: `module Pub.Tab` lives in `src/pub/tab.kex`, and any file of the package can use it with `using Pub.Tab`. The [Modules chapter](../modules/) explains how modules work.

```kex filename="src/pub/tab.kex"
module Pub.Tab

record Order do
  drink : String
  price : Integer
end

priceOf : String -> Integer
let priceOf("beer")    = 900
let priceOf("pálinka") = 1200
let priceOf(_)         = 1000

order : String -> Order
let order(drink) = Order { drink: drink, price: priceOf(drink) }

billFor : [Order] -> Integer
let billFor(orders) = orders.reduce(0) { |sum, o| sum + o.price }

receipt : [Order] -> String
let receipt(orders) = "${orders.count} drinks, ${billFor(orders)} HUF"
```

The entry point turns each argument into an order, and prints the receipt:

```kex filename="src/main.kex"
using Pub.Tab

main(args) do
  IO.printLine(receipt(args.map(~order)))
end
```

Everything after `tey run` is passed to the program as its arguments:

```sh
tey run beer beer pálinka
```

```output filename="OUTPUT"
3 drinks, 3000 HUF
```

Two beers and a pálinka, that's 3000 forints. Prices are made up; a real pub would never be this cheap.

## Tests

Specs go into `spec/`, and they reach the package's modules with `using`, just like the rest of the code:

```kex filename="spec/tab.spec.kex"
using Pub.Tab

describe("Pub.Tab") do
  it("adds up the prices") do
    let orders = [Order { drink: "beer", price: 900 }, Order { drink: "pálinka", price: 1200 }]
    Assert.equal(billFor(orders), 2100)
  end

  it("charges nothing for an empty tab") do
    Assert.equal(billFor([]), 0)
  end
end
```

`tey test` runs every `spec/*.spec.kex` file:

```sh
tey test
```

```output filename="OUTPUT"
Pub.Tab
  ✓ adds up the prices
  ✓ charges nothing for an empty tab

2 passed, 0 failed
```

`tey test spec/tab.spec.kex` runs a single file, and `--only "Pub.Tab > adds up the prices"` a single case. The [Testing chapter](../testing/) has the details. Note that `tey test` only looks at the files directly in `spec/`, not in its subdirectories.

> [!NOTE]
> `tey run` and `tey test` run on the BEAM, just like `kex` does. Add `--interpret` to use the built-in interpreter instead, which doesn't need Erlang.

## Building

`tey build` compiles the package into `ebin/`. For every `target` in the manifest, it also produces a program you can run directly:

```sh
tey build
./ebin/pub beer
```

```output filename="OUTPUT"
1 drinks, 900 HUF
```

Yes, "1 drinks". Fixing the plural is left as an exercise to the reader. (Write the spec first!)

`ebin/` is build output, so the generated `.gitignore` keeps it out of Git.

## Dependencies

Sooner or later you'll want to use code somebody else wrote. A Kex library is simply a Git repository which holds a package, and it is published by tagging a commit. There is no central registry to sign up for.

Let's say a friend wrote a library called `cheers`, which knows how to say cheers in a few languages:

```kex filename="src/cheers.kex"
module Cheers

toast : String -> String
let toast("hu") = "Egészségedre!"
let toast("de") = "Prost!"
let toast(_)    = "Cheers!"
```

### Adding a dependency

`tey add` records the dependency in the manifest and resolves it right away:

```sh
tey add cheers --git https://github.com/you/cheers --tag "~> 0.1"
```

```output filename="OUTPUT"
Updated 1 package(s)
```

This appended a line to `package.kex`:

```kex filename="package.kex"
tey("cheers", git: "https://github.com/you/cheers", tag: "~> 0.1")
```

`~> 0.1` means "the newest `0.1.x` release": it takes `v0.1.1` over `v0.1.0`, but won't jump to `v0.2.0`, which might have breaking changes. Other ways to select a version:

| Selector | Means | Use it when |
| --- | --- | --- |
| `--tag "~> 0.1"` | The newest tag matching the range | Depending on a released library, the usual case |
| `--tag "v0.1.0"` | Exactly that tag | Pinning a version on purpose |
| `--branch "main"` | The tip of that branch | The library has no releases yet |
| `--ref "<commit>"` | One exact commit | Reproducing something specific |

Now the module can be used like any of our own:

```kex filename="src/main.kex"
using Pub.Tab
using Cheers

main(args) do
  IO.printLine(receipt(args.map(~order)))
  IO.printLine(Cheers.toast("hu"))
end
```

```sh
tey run beer pálinka
```

```output filename="OUTPUT"
2 drinks, 2100 HUF
Egészségedre!
```

Only Tey knows where the dependencies are, so plain `kex` cannot build this file on its own anymore:

```sh
kex src/main.kex
```

```output filename="OUTPUT"
src/main.kex:2:1: [KEXEM-0009]: Error, module not found in source roots: Cheers
  |
2 | using Cheers
  | ^^^^^^^^^^^^
Aborted: 1 type error. Fix them before running, or skip the check with --no-check.
```

Inside a package, use `tey run`, `tey test` and `tey build`.

### The lockfile

Alongside the manifest change, `tey add` wrote `tey.lock`. The manifest says which versions you *accept*, while the lockfile records which one was actually *chosen*: the tag, the exact commit and a checksum of its contents. Here is the interesting part of it:

```json filename="tey.lock"
"cheers": {"version": "0.1.0", "source": "git", "git": "https://github.com/you/cheers", "resolved": "refs/tags/v0.1.0", "commit": "bfce141050d81fa627f7f31b9982ac0ede6497ad", ...}
```

As long as the lockfile stays the same, every checkout builds exactly the same code, even if a newer `0.1.x` gets released in the meantime.

> [!IMPORTANT]
> **Commit `tey.lock` to version control.** Without it, a colleague or a CI server might resolve different versions than you did. When you update dependencies on purpose, review the lockfile's diff like any other change.

The commands for working with dependencies:

| Command | What it does |
| --- | --- |
| `tey install` | Fetches the dependencies recorded in `tey.lock` (or resolves them, if there is no lockfile yet) |
| `tey update` | Resolves the dependencies again, picking up new releases that match the manifest |
| `tey update cheers` | The same, for one dependency |
| `tey list` | Shows the locked dependencies |

> [!NOTE]
> In an application package, `tey install` also builds the package's targets and installs them as programs into Tey's own `bin` directory, so `pub` becomes a command you can run from anywhere. `tey uninstall pub` removes it again.

## Project commands

Most projects have a few tasks besides building and testing: seeding a database, generating some code, printing a report. Instead of a Makefile or a note in the README, declare them in the manifest with `command`:

```kex filename="package.kex"
command("menu", run: "scripts/menu.kex", description: "Print the drinks menu")
command("where", run: "pwd", description: "Print the package root")
```

When the first word of `run:` ends with `.kex`, it is a Kex program, which can use the package's modules:

```kex filename="scripts/menu.kex"
using Pub.Tab

main(args) do
  ["beer", "pálinka", "lemonade"].each do |drink|
    IO.printLine("${drink}: ${priceOf(drink)} HUF")
  end
end
```

```sh
tey menu
```

```output filename="OUTPUT"
beer: 900 HUF
pálinka: 1200 HUF
lemonade: 1000 HUF
```

Anything else, like `pwd` above, is a shell command line, run from the package root. Extra arguments after the command name, as in `tey menu a b`, are passed on. `tey help` lists the package's commands at the end of its output:

```output filename="OUTPUT"
Package commands:
  menu [args...]   Print the drinks menu
  where [args...]  Print the package root
```

The built-in names cannot be taken. Declaring `command("test", ...)` is an error: `` `test` is a built-in command and cannot be redeclared ``. That way `tey test` means the same in every package, and anyone who clones yours knows how to run its tests.

## Publishing a library

Publishing a library means making a commit reachable under a release tag. A checklist:

1. Create the library with `tey new cheers --lib`, or `tey init --lib` in an existing directory.
2. Fill in the manifest: the `version`, a real `description`, the `license` and the oldest `kex` version you have tested.
3. Run `tey build` and `tey test`. `tey test` exits with a non-zero status when a spec fails, so it is ready for CI as it is.
4. Write the README. There is no registry with a description page, so the repository *is* the library's home page. The generated README already explains how to add the library as a dependency.
5. Commit, then tag the release with the same version as the manifest, and push the tag:

```sh
git tag v0.1.0
git push origin v0.1.0
```

Use the `vMAJOR.MINOR.PATCH` form for every tag of a repository. Following [semantic versioning](https://en.wikipedia.org/wiki/Software_versioning#Semantic_versioning) makes the `~>` ranges of the people depending on you work as they expect.

> [!CAUTION]
> Everything pushed to a public repository is public, including its history. Keep secrets, local configuration and build output (`ebin/`) out of it.

## The toolchain

Tey also manages the Kex compiler. Several versions can be installed side by side, and one of them is selected:

| Command | What it does |
| --- | --- |
| `tey kex` | Lists the Kex versions, newest first, and marks the selected one |
| `tey kex install latest` | Installs the newest Kex |
| `tey kex use <version>` | Selects an installed version |
| `tey kex which` | Prints the path of the compiler that `kex` runs |
| `tey upgrade` | Upgrades Tey itself |

Run `tey help` to see every command your version supports.

### Backends

Kex has two ways to run a program. The default compiles it for the BEAM, the [Erlang virtual machine](https://en.wikipedia.org/wiki/BEAM_(Erlang_virtual_machine)). This is what `tey build` produces, and it is the one with real networking and distribution. The built-in interpreter (`kex -R`, or `--interpret` for Tey) needs no Erlang, which makes it handy for exploring and checking portable behavior. It is not a substitute for testing a BEAM service on the BEAM, though. The browser playground runs the interpreter compiled to WebAssembly, which doesn't mean that Kex programs can use browser APIs.

Continue with [A complete command-line program](../walkthrough/).
