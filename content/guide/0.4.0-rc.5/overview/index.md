---
id: "guide-0-4-0-rc-5-overview"
title: "Overview"
description: "A quick tour of Kex: immutable values, pure and foul functions, UFCS chains, sum types, records and tasks."
path: "/guide/0.4.0-rc.5/overview/"
draft: false
template: "page"
---
Kex is a functional programming language that looks a lot like Ruby, but is statically typed, keeps its values immutable and clearly separates code that has side effects from code that has none. Programs run on the [Erlang BEAM](https://en.wikipedia.org/wiki/BEAM_(Erlang_virtual_machine)) virtual machine or on Kex's own interpreter.

This chapter is a quick tour. Each idea gets a short example and a link to the chapter that explains it properly, so don't worry if not everything sticks the first time. To keep things tasty, we'll build a tiny [lángos](https://en.wikipedia.org/wiki/L%C3%A1ngos) stand along the way.

## Hello, Kex

Every program starts at its `main` block:

```kex filename="hello.kex"
main do
  IO.printLine("Szia, Kex!")
end
```

```output filename="OUTPUT"
Szia, Kex!
```

`do ... end` will look familiar if you have written Ruby or Elixir. `IO.printLine` prints a line of text, and `main` is the place where the program is allowed to do it. More on that in a moment.

The [next chapter](../getting-started/) shows how to install Kex and run this file.

## Values stay put

Bindings created with `let` never change:

```kex filename="immutable.kex"
main do
  let price = 900
  price = 1200      # ERROR: cannot assign to immutable binding: price
end
```

The compiler refuses to run this program. When you read `let price = 900`, you can be sure `price` is `900` everywhere below it, no matter what other code runs in between. When an algorithm really needs a changing variable, `var` creates one. Lists, maps and records don't change either: a function that "adds" an element gives you a new list and leaves the original alone.

[Syntax and control flow](../syntax/) covers bindings, `var` and the rest of the basic syntax.

## Pure functions and foul ones

Our stand sells plain lángos for 900 forints and every topping costs 250 more. That's a function:

```kex filename="price.kex"
let priceOf(toppings: Integer) -> Integer = 900 + toppings * 250

main do
  IO.printLine(priceOf(0))
  IO.printLine(priceOf(2))
end
```

```output filename="OUTPUT"
900
1400
```

`priceOf` is a [pure function](https://en.wikipedia.org/wiki/Pure_function): it takes a number and gives back a number, and the same input always gives the same output. It can't print, read files or talk to the network. If you try, the program won't compile:

```kex filename="noisy_price.kex"
let priceOf(toppings: Integer) -> Integer do
  IO.printLine("Calculating...")  # ERROR: cannot call foul function 'IO.printLine'
                                  # from pure context
  900 + toppings * 250
end
```

Functions that are allowed to have side effects are declared with `foul` instead of `let`. A `foul` function can call pure functions too:

```kex filename="receipt.kex"
let priceOf(toppings: Integer) -> Integer = 900 + toppings * 250

foul printReceipt(toppings: Integer) do
  IO.printLine("Lángos with ${toppings} toppings: ${priceOf(toppings)} HUF")
end

main do
  printReceipt(0)
  printReceipt(3)
end
```

```output filename="OUTPUT"
Lángos with 0 toppings: 900 HUF
Lángos with 3 toppings: 1650 HUF
```

`main` is foul as well, which is why it could print in the first example.

This split shapes how Kex programs are usually built: a pure core that calculates and transforms data, wrapped in a thin foul layer that reads the input and writes the results. The pure core can be tested without files, networks or clocks.

> [!TIP]
> **Keep the foul layer thin.** The less code can have side effects, the less code can surprise you. [Functions and blocks](../functions/) explains purity in detail.

## Reading from left to right

Any function can be called with its first argument in front of a dot. `priceOf(2)` and `2.priceOf` are the same call:

```kex filename="ufcs.kex"
let priceOf(toppings: Integer) -> Integer = 900 + toppings * 250

main do
  IO.printLine(priceOf(2))
  IO.printLine(2.priceOf)

  let orders = [0, 2, 1, 3]
  let total = orders.map(~priceOf).filter { |p| p > 1000 }.sum
  IO.printLine(total)
end
```

```output filename="OUTPUT"
1400
1400
4200
```

This is called [Uniform Function Call Syntax](https://en.wikipedia.org/wiki/Uniform_function_call_syntax), or UFCS. It lets you write a chain that reads in the order things happen: take the orders, price each one (`~priceOf` passes the function itself to `map`), keep the ones over 1000 forints, then add them up.

In Ruby, `orders.map` would call a method of the list object. Kex has no objects or classes. `map`, `filter` and `sum` are ordinary functions that take a list as their first argument, and the dot is just a more readable way to call them.

## Types that describe your data

### Inference

Kex checks the types of the whole program before it runs, but you rarely have to write them down for local values. `IO.inspect` shows what the compiler worked out:

```kex filename="inference.kex"
main do
  let price = 900
  let name = "lángos"
  let toppings = ["sour cream", "cheese"]
  let menu = { "classic": 900, "cheesy": 1200 }

  IO.inspect(price)
  IO.inspect(name)
  IO.inspect(toppings)
  IO.inspect(menu.get("cheesy"))
end
```

```output filename="OUTPUT"
900 : Integer
"lángos" : String
["sour cream", "cheese"] : [String]
Just(1200) : Optional<Integer>
```

Calling a function with the wrong kind of value is caught before anything runs:

```kex filename="wrong_type.kex"
let priceOf(toppings: Integer) -> Integer = 900 + toppings * 250

main do
  IO.printLine(priceOf("two"))  # ERROR: `priceOf` expects argument 1 to be
                                # Integer, but got String
end
```

### Sum types and `match`

Counting toppings is a bit simplistic. Our toppings deserve a type of their own, one that lists every possible kind:

```kex filename="toppings.kex"
type Topping = SourCream | Cheese | Garlic | Extra(String)

priceOf : Topping -> Integer
let priceOf(SourCream) = 250
let priceOf(Cheese)    = 300
let priceOf(Garlic)    = 100
let priceOf(Extra(_))  = 400

let toppingName(topping: Topping) -> String do
  match topping do
    SourCream    => "sour cream"
    Cheese       => "cheese"
    Garlic       => "garlic"
    Extra(thing) => "extra ${thing}"
  end
end

main do
  let order = [SourCream, Cheese, Extra("kolbász")]

  IO.printLine(order.map(~toppingName).join(", "))
  IO.printLine(900 + order.map(~priceOf).sum)
end
```

```output filename="OUTPUT"
sour cream, cheese, extra kolbász
1850
```

A `Topping` is exactly one of the four alternatives, and `Extra` carries a `String` describing the extra. `priceOf` has one clause per alternative, while `toppingName` does the same with `match`. Both pick the right branch based on the value's shape and take the data out of `Extra(thing)`.

The compiler knows every alternative, so it notices when one is forgotten:

```kex filename="forgotten.kex"
let toppingName(topping: Topping) -> String do
  match topping do  # ERROR: non-exhaustive match on Topping:
                    # missing case(s) Garlic, Extra
    SourCream => "sour cream"
    Cheese    => "cheese"
  end
end
```

[Types](../types/) shows how to create types like this one, and [Pattern matching](../patterns/) covers everything `match` can take apart.

### No null

Kex has no `null` or `nil`. A value that might be missing has an optional type, written `T?`, and it is either `Just(value)` or `None`:

```kex filename="menu.kex"
main do
  let menu = { "classic": 900, "cheesy": 1200, "garlic": 1000 }

  IO.printLine(menu.get("cheesy").or(0))
  IO.printLine(menu.get("pizza").or(0))

  if let Just(price) = menu.get("garlic")
    IO.printLine("Garlic lángos costs ${price} HUF")
  end
end
```

```output filename="OUTPUT"
1200
0
Garlic lángos costs 1000 HUF
```

There is no pizza on the menu, so `menu.get("pizza")` is `None`, and `or(0)` provides a fallback. You can't accidentally use a missing price as a number: the compiler insists that you handle `None` first. The [Optional chapter](../types/optional/) explains the ways to do that.

### Errors are values

There are no exceptions either. An operation that can fail returns a `Result`, which is either `Ok(value)` or `Error(reason)`:

```kex filename="order.kex"
foul order(input: String) do
  match Integer.parse(input) do
    Ok(n)    => IO.printLine("Frying ${n} lángos")
    Error(_) => IO.printLine("'${input}' is not a number")
  end
end

main do
  order("3")
  order("three")
end
```

```output filename="OUTPUT"
Frying 3 lángos
'three' is not a number
```

The failure is visible in the function's type, so callers can't forget about it. See [Result](../types/result/) and [Optional values and errors](../errors/).

## Records and `make`

A record groups named fields. Functions that work on a type live in a `make` block:

```kex filename="orders.kex"
record Order do
  customer : String
  toppings : [String]
  paid?    : Bool = false
end

make Order do
  let price = 900 + @toppings.count * 250
  let summary = "${@customer}: ${@toppings.count} toppings, ${price} HUF"
  let pay -> This = New { paid?: true }
end

main do
  let order = Order { customer: "Ada", toppings: ["sour cream", "cheese"] }
  let paid = order.pay

  IO.printLine(order.summary)
  IO.printLine(order.paid?)
  IO.printLine(paid.paid?)
end
```

```output filename="OUTPUT"
Ada: 2 toppings, 1400 HUF
false
true
```

Inside `make Order`, `@toppings` is the `toppings` field of the order the function was called on. `paid?` has a default value, so the literal can leave it out. `pay` doesn't modify the order. `New { paid?: true }` makes a copy with one field changed, which is why `order` is still unpaid after the call.

A `make` block is not a class. `order.summary` is the function `summary` called with `order` as its first argument, exactly like `2.priceOf` earlier. [Records](../records/) and [Traits](../traits/) go further.

## Doing things at once

Because Kex runs on the BEAM, it inherits Erlang's [actor](https://en.wikipedia.org/wiki/Actor_model)-style concurrency: lightweight processes that share nothing and talk through messages. The simplest way to use it is a `Task`, which runs a piece of work in another process and gives you the result later:

```kex filename="kitchen.kex"
let fry(toppings: Integer) -> Integer = 900 + toppings * 250

main do
  let first  = Task.start do fry(1) end
  let second = Task.start do fry(3) end

  IO.printLine(first.await.or(0) + second.await.or(0))
end
```

```output filename="OUTPUT"
2800
```

Both lángos are fried at the same time. `await` waits for a task and returns a `Result`, because the work in the other process might fail. [Processes and tasks](../processes/) and [Typed servers](../servers/) cover concurrency, but they build on everything before them, so read the earlier chapters first.

## Where your program runs

Most examples in this guide run the same way on both of Kex's backends; the few that need the BEAM, such as networking, say so:

| Backend | Command | Good for |
| --- | --- | --- |
| BEAM | `kex file.kex` | The default. Compiles through [Core Erlang](https://www.erlang.org/blog/core-erlang-by-example/) and runs on the Erlang VM, with its processes, distribution and tooling |
| Interpreter | `kex -R file.kex` | A tree-walk interpreter built into the compiler, handy for quick experiments |

Both backends check the program the same way before running it, so type errors and missing `match` cases are reported whichever one you pick.

## How to read this guide

The chapters build on each other, so reading them in order works best. A few conventions you'll see everywhere:

- A code block with a `main` is a complete program. Its output follows in a block titled **OUTPUT**.
- `# ERROR:` comments mark lines the compiler rejects, with the message it prints. These examples are meant to fail, and a fixed version usually follows.
- Blocks titled **stdlib** are excerpts from the standard library, shown so you can see a type or a signature.
- Hungarian food appears more often than strictly necessary.

> [!NOTE]
> Kex is still before version 1.0, and the language changes between releases without deprecation cycles. This guide describes 0.4.0.

Continue with [Getting started](../getting-started/). Once you have read the [Values chapter](../values/), [Compound values](compound-types/) gives a closer look at lists, tuples, maps and ranges.
