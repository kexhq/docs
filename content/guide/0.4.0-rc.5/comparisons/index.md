---
id: "guide-0-4-0-rc-5-comparisons"
title: "Kex vs X"
description: "Coming from Haskell, Ruby, Elixir or TypeScript? Start with the comparison for the language you already know."
path: "/guide/0.4.0-rc.5/comparisons/"
draft: false
template: "page"
---
Nobody learns their second (or fifth) programming language from scratch. You already have habits, and most of them will help you with Kex. Some of them, however, will lead you astray, especially because Kex borrowed its looks from several languages at once: the blocks come from Ruby, the processes from Erlang and Elixir, the sum types and pure functions from the ML family and Haskell.

The pages below take one language at a time. The Haskell, Ruby and Elixir pages are organized by topic: each topic shows a snippet in the language you know, then the same thing in Kex, followed by what is the same, what differs and why Kex went the way it did. The TypeScript page ports one small program instead, step by step. All of them also say where the other language is stronger, because it would be a bit odd to pretend that it never is.

- [Kex vs Haskell](../kex-vs-haskell/): purity and pattern matching will feel familiar, but evaluation is eager, partial application needs `~`, and effects are marked with `foul` instead of living in `IO`.
- [Kex vs Ruby](../kex-vs-ruby/): blocks, `?` predicates and chains look the same, but there are no objects, no `nil`, no exceptions, and the `!` suffix means something very specific.
- [Kex vs Elixir](../kex-vs-elixir/): the same VM, the same processes and atoms, but with static types, typed messages, no rebinding of `let`, and `serving` instead of hand-written GenServer callbacks.
- [Kex vs TypeScript](../kex-vs-typescript/): a small delivery tracker ported step by step, showing nominal records, optionals instead of `undefined`, exhaustive sum types, immutable lists and errors as values.

All examples use Kex 0.4.0-rc.5. The snippets in the other languages show the equivalent idea, while the Kex snippets are programs that you can run. On the TypeScript page, a step may reuse types and functions from the steps before it. When a comparison touches something new, it links to the chapter of the guide that explains it properly, so you can read the comparison first and dive deeper later.
