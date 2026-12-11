---
id: "guide-0-4-0-rc-5"
title: "Guide"
description: "This guide introduces Kex 0.4.0, from a first program to data, IO, packages, and concurrent services."
path: "/guide/0.4.0-rc.5/"
draft: false
template: "landing"
version: "0.4.0-rc.5"
---
Welcome! This guide teaches you Kex, from your first `main` block to processes talking to each other. You should know a bit of programming already, but you don't need any experience with functional programming or Erlang. We'll start with a small program and add one new idea in each chapter, so you can try things out as you go.

> [!IMPORTANT]
> Kex, including its syntax, semantics, and standard library, is still under active development. Expect changes between versions.
>
> **Compatibility between versions is not guaranteed before Kex 1.0, the first stable version. The language and the compiler are still in an early phase of development and are not recommended for production use.**
>
> **But, you can always try! Good luck! (^\_~)**

This edition of the guide follows the **0.4.0-rc.5** pre-release. Every example was run with it. If an example doesn't work for you, check `kex --version` first.

## Start here

1. [Overview](overview/): a quick tour of values, functions, effects, and processes.
2. [Getting started](getting-started/): install the toolchain and run your first program.
3. [Syntax and control flow](syntax/): bindings, branches, matching, and loops.
4. [Values and primitive types](values/): numbers, booleans, strings, characters, and atoms.
5. [Compound values](overview/compound-types/): lists, tuples, maps, and ranges.
6. [Functions and blocks](functions/): pure and `foul` functions, UFCS chains, and closures.
7. [Types](types/): inference, annotations, generics, and sum types, with [Optional](types/optional/), [Result](types/result/), and [Either](types/either/).

## Modeling data and programs

8. [Pattern matching](patterns/): take values apart and handle every case.
9. [Records](records/): named fields, defaults, and updated copies.
10. [Traits](traits/): contracts and their implementations.
11. [Optional values and errors](errors/): failures as values, `.try`, and `rescue`.
12. [Effects and local state](effects/): `foul` code, local mutation, and capabilities.
13. [Modules](modules/): group declarations and split a program into files.
14. [Blocks and small DSLs](blocks/): your own block-taking functions and builders.

## Working with the outside world

15. [Strings and binary data](strings/), [Time and units](time/), [Files and structured data](io/), and [Streams and feeds](streams/).
16. [Testing](testing/) and [Packages and tooling](packages/).
17. [A complete command-line program](walkthrough/): everything so far in one small tool.
18. [Processes and tasks](processes/), [Typed servers](servers/), and [Networking](networking/).
19. [Compile-time programming](compiled/): values and declarations computed while the program is built.

When something goes wrong, [Troubleshooting](troubleshooting/) lists common compiler errors and how to fix them.

## Coming from another language?

If you already know one of these languages, its comparison shows what carries over and what doesn't:

- [Kex vs Haskell](kex-vs-haskell/)
- [Kex vs Ruby](kex-vs-ruby/)
- [Kex vs Elixir](kex-vs-elixir/)
- [Kex vs TypeScript](kex-vs-typescript/)
