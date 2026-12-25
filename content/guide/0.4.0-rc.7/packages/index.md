---
id: "guide-0-4-0-rc-7-packages"
title: "Packages and tooling"
description: "Create a project with Tey, split it into modules, add tests, commands and Git dependencies, and publish a library."
path: "/guide/0.4.0-rc.7/packages/"
draft: false
template: "page"
---
A single `.kex` file was enough for every program in this guide so far, even the `totals` tool from [A complete command-line program](../walkthrough/). Real projects grow, though: they get more files, tests, other people's libraries and a few scripts that somebody has to remember how to run. That is what **Tey** is for. It is the package manager and project tool of Kex, a bit like Cargo for Rust or Mix for Elixir: it creates projects, fetches their dependencies, builds, runs and tests them, and even installs the Kex compiler itself.

Throughout this chapter we will build a small application for a shop, which adds up the items in a cart.

## Creating a package

`tey new` creates a new directory with everything a package needs:

```sh
tey new shop --app
```

```output filename="OUTPUT"
Creating an application package shop in shop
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
  IO.printLine("Hello from shop!")
end
```

Run it from anywhere inside the package with `tey run`:

```sh
cd shop
tey run
```

```output filename="OUTPUT"
Hello from shop!
```

### Applications and libraries

There are two kinds of packages. An **application** has an entry point and can be run, while a **library** only has modules for other packages to use. Pass `--app` or `--lib` to say which one you want; without either, `tey new` asks. To turn a directory you already have into a package, use `tey init` (or `tey init --lib`) inside it.

The directory is named after the package. To put it somewhere else, give the directory after the name: `tey new shop ~/src/shop-main --app` creates the package `shop` in `~/src/shop-main`.

## The manifest

`package.kex` describes the package. It is written in Kex, so it can have comments:

```kex filename="package.kex"
package "shop" do
  version("0.1.0")
  description("A Kex package")
  kex(">= 0.3.0")

  # Project commands, run as "tey NAME" and listed by "tey help":
  # command("bench", run: "script/bench.kex", description: "Run the benchmarks")

  target("shop", entrypoint: "src/main.kex", default: true)
end
```

| Declaration | Meaning |
| --- | --- |
| `version("0.1.0")` | The package's own version |
| `description("...")` | One line about what the package is for |
| `kex(">= 0.3.0")` | The Kex versions the package works with |
| `license("MIT")` | The license it is released under |
| `target("shop", entrypoint: ...)` | A program `tey build` produces, and the file it starts from. Libraries have none |
| `command(...)` | A command of your own, see [below](#project-commands) |
| `tey("name", git: ...)` | A dependency, see [below](#dependencies) |

Each `target` is a program, named after its first argument, that starts from its `entrypoint`. A package can have several, say the shop itself and an admin tool. `tey run` builds the targets when something changed and runs the one marked `default: true`, or the only one there is. Mark a target with `install: true` if people should be able to [install it as a command](#installing-a-program).

Set `kex(...)` to the oldest version you have actually tested with. Tey refuses to resolve dependencies (`tey add`, `tey update`, or `tey install` without a lockfile) with a compiler that doesn't satisfy it.

The manifest is checked strictly. A misspelled declaration is an error, so it cannot silently go missing. Our British friends will find this out quickly:

```kex filename="package.kex"
package "shop" do
  version("0.1.0")
  licence("MIT")  # ERROR: /path/to/shop/package.kex: unknown declaration `licence`
end
```

## Modules in `src/`

The cart deserves a module of its own. Inside a package, `src/` is where modules are found: `module Shop.Cart` lives in `src/shop/cart.kex`, and any file of the package can use it with `using Shop.Cart`. The [Modules chapter](../modules/) explains how modules work.

```kex filename="src/shop/cart.kex"
module Shop.Cart

record Item do
  product : String
  price   : Integer
end

priceOf : String -> Integer
let priceOf("notebook") = 900
let priceOf("pen")      = 450
let priceOf(_)          = 1000

item : String -> Item
let item(product) = Item { product: product, price: priceOf(product) }

totalOf : [Item] -> Integer
let totalOf(items) = items.reduce(0) { |sum, i| sum + i.price }

receipt : [Item] -> String
let receipt(items) = "${items.count} items, ${totalOf(items)} yen"
```

The entry point turns each argument into an item, and prints the receipt:

```kex filename="src/main.kex"
using Shop.Cart

main(args) do
  IO.printLine(receipt(args.map(~item)))
end
```

Everything after `tey run` is passed to the program as its arguments:

```sh
tey run notebook notebook pen
```

```output filename="OUTPUT"
3 items, 2250 yen
```

Two notebooks and a pen, that's 2250 yen. The yen has no cents, so whole numbers are enough for every price.

## Tests

Specs go into `spec/`, and they reach the package's modules with `using`, just like the rest of the code:

```kex filename="spec/cart.spec.kex"
using Shop.Cart

describe("Shop.Cart") do
  it("adds up the prices") do
    let items = [Item { product: "notebook", price: 900 }, Item { product: "pen", price: 450 }]
    Assert.equal(totalOf(items), 1350)
  end

  it("charges nothing for an empty cart") do
    Assert.equal(totalOf([]), 0)
  end
end
```

`tey test` runs every `spec/*.spec.kex` file. Only the files directly in `spec/` count, not the ones in its subdirectories:

```sh
tey test
```

```output filename="OUTPUT"
Shop.Cart
  ✓ adds up the prices
  ✓ charges nothing for an empty cart

2 passed, 0 failed
```

`tey test spec/cart.spec.kex` runs a single file, and `--only "Shop.Cart > adds up the prices"` a single case. The [Testing chapter](../testing/) has the details.

> [!NOTE]
> `tey run` and `tey test` run on the [BEAM](#backends), just like `kex` does. Add `--interpret` to use the built-in interpreter instead, which doesn't need Erlang.

## Building

`tey build` compiles the package into `ebin/`. For every `target` in the manifest, it also produces a program you can run directly:

```sh
tey build
./ebin/shop pen
```

```output filename="OUTPUT"
1 items, 450 yen
```

Yes, "1 items". Fixing the plural is left as an exercise to the reader. (Write the spec first!)

`ebin/` is build output, so the generated `.gitignore` keeps it out of Git.

To try out the package's functions one by one, use `tey console`. It builds the package if needed, then opens the [REPL](../getting-started/#the-repl) with all of its modules loaded:

```text filename="REPL"
kex(beam)> Shop.Cart.priceOf("pen")
=> 450 : Integer
```

## Dependencies

Sooner or later you'll want to use code somebody else wrote. A Kex library is simply a Git repository which holds a package, and it is published by tagging a commit. There is no central registry to sign up for.

Let's say a friend wrote a library called `thanks`, which knows how to say thank you in a few languages. Just the thing for the bottom of a receipt:

```kex filename="src/thanks.kex"
module Thanks

thankYou : String -> String
let thankYou("es") = "¡Gracias!"
let thankYou("de") = "Danke!"
let thankYou(_)    = "Thank you!"
```

### Adding a dependency

`tey add` records the dependency in the manifest and resolves it right away:

```sh
tey add thanks --git https://github.com/you/thanks --tag "~> 0.1"
```

```output filename="OUTPUT"
Updated 1 package(s)
```

This appended a line to `package.kex`:

```kex filename="package.kex"
tey("thanks", git: "https://github.com/you/thanks", tag: "~> 0.1")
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
using Shop.Cart
using Thanks

main(args) do
  IO.printLine(receipt(args.map(~item)))
  IO.printLine(Thanks.thankYou("es"))
end
```

```sh
tey run notebook pen
```

```output filename="OUTPUT"
2 items, 1350 yen
¡Gracias!
```

With `using Thanks`, `thankYou` would work on its own too. Writing `Thanks.` makes it clear where it comes from.

Only Tey knows where the dependencies are, so plain `kex` cannot build this file on its own anymore:

```sh
kex src/main.kex
```

```output filename="OUTPUT"
src/main.kex:2:1: [KEXEM-0009]: Error, module not found in source roots: Thanks
  |
2 | using Thanks
  | ^^^^^^^^^^^^
Aborted: 1 type error. Fix them before running, or skip the check with --no-check.
```

Inside a package, use `tey run`, `tey test` and `tey build`.

### The lockfile

Alongside the manifest change, `tey add` wrote `tey.lock`. The manifest says which versions you *accept*, while the lockfile records which one was actually *chosen*: the tag, the exact commit and a checksum of its contents. Here is the interesting part of it:

```json filename="tey.lock"
"thanks": {"version": "0.1.0", "source": "git", "git": "https://github.com/you/thanks", "resolved": "refs/tags/v0.1.0", "commit": "bfce141050d81fa627f7f31b9982ac0ede6497ad", ...}
```

As long as the lockfile stays the same, every checkout builds exactly the same code, even if a newer `0.1.x` gets released in the meantime.

> [!IMPORTANT]
> **Commit `tey.lock` to version control.** Without it, a colleague or a CI server might resolve different versions than you did. When you update dependencies on purpose, review the lockfile's diff like any other change.

The commands for working with dependencies:

| Command | What it does |
| --- | --- |
| `tey install` | Fetches the dependencies recorded in `tey.lock` (or resolves them, if there is no lockfile yet) |
| `tey update` | Resolves the dependencies again, picking up new releases that match the manifest |
| `tey update thanks` | The same, for one dependency |
| `tey list` | Shows the locked dependencies and the installed programs |

## Installing a program

So far `shop` only runs inside its own directory, through `tey run` or `ebin/shop`. To make it a command you can run from anywhere, first mark its target in the manifest:

```kex filename="package.kex"
target("shop", entrypoint: "src/main.kex", default: true, install: true)
```

Then pass the package's directory to `tey install`. Here that's `.`, the current one:

```sh
tey install .
shop pen
```

This builds the marked targets and puts them into Tey's own `bin` directory. A Git URL works in place of the directory, so your users don't have to clone the package first. `tey list` shows what is installed, and `tey uninstall shop` removes it again.

> [!NOTE]
> The path makes all the difference. `tey install` on its own only fetches dependencies and never installs a program. `tey install .` with no target marked `install: true` is an error, so a server or an internal tool doesn't end up on anyone's `PATH` by accident.

## Project commands

Most projects have a few tasks besides building and testing: seeding a database, generating some code, printing a report. Instead of a Makefile or a note in the README, declare them in the manifest with `command`:

```kex filename="package.kex"
command("prices", run: "scripts/prices.kex", description: "Print the price list")
command("where", run: "pwd", description: "Print the package root")
```

When the first word of `run:` ends with `.kex`, it is a Kex program, which can use the package's modules:

```kex filename="scripts/prices.kex"
using Shop.Cart

main(args) do
  ["notebook", "pen", "stapler"].each do |product|
    IO.printLine("${product}: ${priceOf(product)} yen")
  end
end
```

```sh
tey prices
```

```output filename="OUTPUT"
notebook: 900 yen
pen: 450 yen
stapler: 1000 yen
```

Anything else, like `pwd` above, is a shell command line, run from the package root. Extra arguments after the command name, as in `tey prices a b`, are passed on. `tey help` lists the package's commands at the end of its output:

```output filename="OUTPUT"
Package commands:
  prices [args...]  Print the price list
  where [args...]   Print the package root
```

The built-in names cannot be taken. Declaring `command("test", ...)` is an error: `` `test` is a built-in command and cannot be redeclared ``. That way `tey test` means the same in every package, and anyone who clones yours knows how to run its tests.

## Publishing a library

Publishing a library means making a commit reachable under a release tag. A checklist:

1. Create the library with `tey new thanks --lib`, or `tey init --lib` in an existing directory.
2. Fill in the manifest: the `version`, a real `description`, the `license` and the oldest `kex` version you have tested.
3. Run `tey build` and `tey test`. `tey test` exits with a non-zero status when a spec fails, so it is ready for CI as it is.
4. Write the README. There is no registry with a description page, so the repository *is* the library's home page. The generated README already explains how to add the library as a dependency.
5. Commit, then tag the release with the same version as the manifest, and push the tag:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

6. Keep to the `vMAJOR.MINOR.PATCH` form for every tag, and follow [semantic versioning](https://en.wikipedia.org/wiki/Software_versioning#Semantic_versioning), so the `~>` ranges of the people depending on you work as they expect.

> [!CAUTION]
> Everything pushed to a public repository is public, including its history. Keep secrets, local configuration and build output (`ebin/`) out of it.

## The toolchain

Tey also manages the Kex compiler. `tey kex install` and `tey kex use` install several versions side by side and select one, as [Getting started](../getting-started/#choosing-a-compiler-version) showed. `tey upgrade` upgrades Tey itself, although `tey kex install` already brings along the Tey each Kex release was tested with.

Run `tey help` to see every command your version supports.

### Backends

Kex has two ways to run a program, which [Getting started](../getting-started/#other-ways-to-run-a-program) introduced. The default compiles it for the BEAM, the [Erlang virtual machine](https://en.wikipedia.org/wiki/BEAM_(Erlang_virtual_machine)). This is what `tey build` produces, and it is the one with real networking and distribution.

The built-in interpreter (`kex -R`, or `--interpret` for Tey) needs no Erlang, which makes it handy for exploring and checking portable behavior. It is not a substitute for testing a BEAM service on the BEAM, though. The browser playground runs this interpreter compiled to WebAssembly. Programs there still can't use browser APIs: it's the same interpreter, just running somewhere else.

Continue with [Processes and tasks](../processes/).
