---
id: "guide-0-4-0-beta-4-compiled"
title: "Compile-time programming"
description: "Compute constants, generate declarations, and embed files while the program is built."
path: "/guide/0.4.0-rc.5/compiled/"
draft: false
template: "page"
---
Every expression you have written so far ran when you ran the program. A `compiled do ... end` block is different: its code runs while the program is being *built*, and only its results make it into the program. You can use it to compute values that never change, to generate a family of similar functions from a list, or to pull a file into the program.

This is Kex's take on [compile-time function execution](https://en.wikipedia.org/wiki/Compile-time_function_execution), similar to C++'s `constexpr` or Zig's `comptime`, and a small, well-fenced piece of [metaprogramming](https://en.wikipedia.org/wiki/Metaprogramming). Whatever a `compiled` block produces is still checked as ordinary Kex code, so you can't generate your way around the type checker.

## Compile-time constants

The simplest use is a constant that the compiler works out for you:

```kex filename="bottles.kex"
compiled do
  let BOTTLES = 99
  let SONG_LENGTH = BOTTLES * 2 + 1
  let TITLE = "${BOTTLES} bottles of pálinka".upperCase
  let SQUARES = (1..5).map { |n| n * n }
end

main do
  IO.printLine(TITLE)
  IO.printLine(SONG_LENGTH)
  IO.printLine(SQUARES)
end
```

```output filename="OUTPUT"
99 BOTTLES OF PÁLINKA
199
[1, 4, 9, 16, 25]
```

The output looks like nothing special happened, and that is the point. The interesting part is *when* it happened. `SONG_LENGTH` was computed while compiling, and the compiler put the literal `199` into every place that uses it. The finished program never multiplies anything and never calls `upperCase` for `TITLE`.

A later constant can use an earlier one, as `SONG_LENGTH` uses `BOTTLES`. Constants are not limited to numbers and strings either: lists, maps, tuples, records and sum type values work too.

```kex filename="menu.kex"
record Dish do
  name  : String
  price : Integer
end

compiled do
  let MENU = [
    Dish { name: "lángos", price: 1500 },
    Dish { name: "gulyás", price: 3200 }
  ]
  let TOTAL = MENU.map(&.price).sum
  let DRINKS = { beer: 650, wine: 900 }
end

main do
  MENU.each { |dish| IO.printLine("${dish.name}: ${dish.price} Ft") }
  IO.printLine("Total: ${TOTAL} Ft")
  IO.printLine(DRINKS)
end
```

```output filename="OUTPUT"
lángos: 1500 Ft
gulyás: 3200 Ft
Total: 4700 Ft
{ beer: 650, wine: 900 }
```

> [!NOTE]
> The upper-case names are a convention for "magic" constants like `PI`, as mentioned in [Syntax and control flow](../syntax/). A lower-case `let` in a `compiled` block is a compile-time constant as well. What matters is that the `let` has no parameter list: `let total = ...` is a constant, while `let total(x: Integer) = ...` is a function (more on those later).

### Seeing what the compiler did

Two flags show the program before and after the compile-time step. `--parse` prints an outline of the program as you wrote it:

```sh
kex --parse bottles.kex
```

```output filename="OUTPUT"
Program (2 items)
  Compiled block
  Main (3 expressions)
```

`--expand` prints it after the `compiled` blocks ran:

```sh
kex --expand bottles.kex
```

```output filename="OUTPUT"
Program (1 items)
  Main (3 expressions)
```

The compiled block is gone, and the constants did not turn into anything else. They live on only as literals inside `main`.

### Using your own functions

Compile-time code can call the pure functions of your program, not just the standard library:

```kex filename="fib_table.kex"
let fib(n: Integer) -> Integer = n < 2 then n else fib(n - 1) + fib(n - 2)

compiled do
  let FIBS = (0..15).map(~fib)
end

main do
  IO.printLine(FIBS)
end
```

```output filename="OUTPUT"
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610]
```

The [Fibonacci](https://en.wikipedia.org/wiki/Fibonacci_sequence) numbers are computed with the slow, doubly recursive definition, but only once, on your machine, while compiling. The program that ships is a list literal.

### Baked in at build time

A compile-time value is fixed when the program is built. That's usually what you want, but keep it in mind for anything that changes over time:

```kex filename="built_on.kex"
compiled do
  let BUILT_ON = Date.today
end

main do
  IO.printLine("This program was built on ${BUILT_ON}.")
  IO.printLine("Today is ${Date.today}.")
end
```

```output filename="EXAMPLE OUTPUT"
This program was built on 2026-11-27.
Today is 2026-11-27.
```

When you run the file with `kex built_on.kex`, it is compiled and run right away, so the two lines agree. Compile it once with `kex -c` and run the result next week, and only the second line moves on.

### When compile-time code fails

If evaluating a constant fails, the build fails, and the error points to the constant:

```kex filename="broken.kex"
compiled do
  let PER_GUEST = 10 / 0  # ERROR: compile-time evaluation failed:
                          # broken.kex:2:24: runtime error: Division by zero
end

main do
  IO.printLine(PER_GUEST)
end
```

The same goes for runaway recursion (`stack overflow: recursion too deep in 'forever'`). A loop that never ends is stopped after ten seconds with `compile-time evaluation timed out after 10000 ms`, so a mistake can't hang your build forever.

## Generating functions

Constants save the program some work. The more powerful trick is generating *declarations*. Inside a `compiled` block, `let %name(...)` declares a function whose name is computed by the surrounding code:

```kex filename="toasts.kex"
compiled do
  ["beer", "wine", "pálinka"].eachIndexed do |drink, round|
    let %{drink + "Toast"}(name: String) -> String do
      "Round ${round + 1}: a ${drink} for ${name}!"
    end
  end
end

main do
  IO.printLine(beerToast("Ada"))
  IO.printLine(wineToast("Béla"))
  IO.printLine(pálinkaToast("everyone"))
end
```

```output filename="OUTPUT"
Round 1: a beer for Ada!
Round 2: a wine for Béla!
Round 3: a pálinka for everyone!
```

The loop runs at compile time and declares three separate functions. `drink` and `round` only exist while compiling: each generated body gets its own values baked in as literals, so `wineToast` contains a plain `2` and a plain `"wine"`, and there is no loop or lookup left at runtime. `--expand` confirms it:

```sh
kex --expand toasts.kex
```

```output filename="OUTPUT"
Program (4 items)
  Main (3 expressions)
  Function: beerToast
  Function: wineToast
  Function: pálinkaToast
```

There are two ways to splice a name:

| Spelling | Meaning |
| --- | --- |
| `let %name(...)` | Uses the value of the compile-time binding `name` as the function's name |
| `let %{expression}(...)` | Computes the name from any compile-time expression, like `%{drink + "Toast"}` |
| `type %{...} = ...` | Generates a type, see below |
| `record %{...} do ... end` | Generates a record, see below |

The generated names still have to follow the usual naming rules. This example won't compile:

```kex filename="bad_name.kex"
compiled do
  ["Beer"].each do |drink|
    let %drink(name: String) -> String = "Cheers, ${name}!"
    # ERROR: generated function name `Beer` must start with a lower-case letter
  end
end
```

### Generating units

Generated functions are ordinary functions, so UFCS works on them. That lets you build small, readable vocabularies from a table:

```kex filename="glasses.kex"
record Glass do
  ml : Integer
end

compiled do
  let SIZES = [("shot", 40), ("pint", 568)]

  SIZES.each do |size, ml|
    let %{size + "s"}(count: Integer) -> Glass = Glass { ml: count * ml }
  end
end

main do
  IO.printLine(3.shots.ml)
  IO.printLine(2.pints.ml)
end
```

```output filename="OUTPUT"
120
1136
```

`3.shots` is `shots(3)`, a function that did not exist until the compiler generated it from `SIZES`. Adding a `("glass", 200)` row would give you `glasses` for free.

### Inside a module

A `compiled` block inside a module generates members of that module:

```kex filename="bar.kex"
module Bar do
  compiled do
    let PRICES = [("beer", 650), ("wine", 900), ("palinka", 1200)]

    PRICES.each do |drink, price|
      let %{drink + "Price"}(glasses: Integer) -> Integer = glasses * price
    end
  end
end

main do
  IO.printLine(Bar.beerPrice(2))
  IO.printLine(Bar.palinkaPrice(3))
end
```

```output filename="OUTPUT"
1300
3600
```

> [!TIP]
> **Generate few, predictable names.** Generated functions don't appear anywhere in your source, so readers (and search tools) can't find them by name. Keep the input table short and next to the loop, and pick names that can't be confused with standard-library functions. A generated `first` would quietly compete with `List.first`.

## Generating types and records

Types and records can be generated the same way. Their names must start with an upper-case letter, so lower-case data usually goes through `capitalize`:

```kex filename="orders.kex"
compiled do
  ["celsius", "fahrenheit"].each do |unit|
    type %{unit.capitalize} = Float
  end

  ["beer", "wine"].each do |drink|
    record %{drink.capitalize + "Order"} do
      glasses : Integer = 1
    end
  end
end

main do
  let outside: Celsius = 21.5
  IO.printLine(outside)

  let order = BeerOrder { glasses: 3 }
  IO.printLine(order.glasses)
  IO.printLine(WineOrder {}.glasses)
end
```

```output filename="OUTPUT"
21.5
3
1
```

Forgetting the `capitalize` is caught, and the compiler even suggests the fix:

```kex filename="lower_type.kex"
compiled do
  ["beer"].each do |drink|
    type %drink = String
    # ERROR: generated type name `beer` must start with an upper-case letter.
    #        Try `%{name.capitalize}`
  end
end
```

The hint always spells the binding as `name`. Here you would write `%{drink.capitalize}`.

## Compiled functions

A function with parameters declared inside a `compiled` block is not evaluated right away. It stays a normal function, but the compiler is allowed to run calls to it early: when every argument of a call is known while compiling, the call is replaced by its result. The rest run at runtime as usual.

```kex filename="prices.kex"
module Bar do
  compiled do
    let price(drink: Atom, glasses: Integer) -> Integer do
      let perGlass = match drink do
        :beer => 650
        :wine => 900
        _     => 1200
      end
      glasses * perGlass
    end
  end
end

foul askGlasses -> Integer = 4

main do
  IO.printLine(Bar.price(:beer, 2))
  let glasses = askGlasses
  IO.printLine(Bar.price(:wine, glasses))
end
```

```output filename="OUTPUT"
1300
3600
```

Both calls print the right answer, so you can't tell from the output which one was computed by the compiler. `--collapse-report` tells you:

```sh
kex --collapse-report prices.kex
```

```output filename="OUTPUT"
collapse: 1 of 2 evaluated at compile time
  prices.kex:17:25 collapsed
  prices.kex:19:25 kept — the value of `glasses` is not known at compile time, and this operator needs it
1300
3600
```

The first call only had literals, so the program contains `1300` in its place. The second depends on `askGlasses`, which only answers at runtime, so it was kept as a normal call. The report goes to the error output and the program still runs afterwards.

This is how the builders of a small DSL can cost nothing at runtime: a stylesheet or query described entirely with literals is turned into its final value while compiling.

> [!IMPORTANT]
> **Collapsing is an optimization, not a guarantee.** A call that can't be evaluated early is kept and still gives the correct result at runtime. A passing test proves the behavior, not that something was folded. Use `--collapse-report` when the difference matters to you.

## Reading the build environment

`ENV.get` is allowed in compile-time code, and its value is baked into the program:

```kex filename="edition.kex"
compiled do
  let EDITION = ENV.get("PARTY_EDITION", "home")
  let BANNER = "Party planner (${EDITION} edition)"
end

main do
  IO.printLine(BANNER)
  IO.printLine(ENV.get("PARTY_EDITION", "not set at runtime"))
end
```

```output filename="OUTPUT"
Party planner (home edition)
not set at runtime
```

The difference shows when you build and run separately. `kex -c` compiles to BEAM files without running them, `-o` picks the directory they go to, and `kex` can run the result later:

```sh
mkdir -p build
PARTY_EDITION=office kex -c -q -o build edition.kex
kex build/kex_edition.beam
```

```output filename="OUTPUT"
Party planner (office edition)
not set at runtime
```

The variable was set while compiling, so the banner says "office". It was not set while running, so the runtime `ENV.get` falls back to its default.

> [!NOTE]
> The `-o` directory has to exist. If it doesn't, the current compiler fails with the misleading `prebuilt standard library is missing; rebuild or reinstall the Kex toolchain`.

> [!CAUTION]
> A value read at compile time is part of the built program, so anyone with the program can read it. Never bake passwords, tokens or connection strings in this way, and remember that a different build environment gives a different program. Read real configuration at runtime.

## Embedding files

`Kex.embed` reads a file while compiling and puts its contents into the program as a `String`. It doesn't need a `compiled` block:

```text filename="data/guests.txt"
Ada
Béla
Cecília
```

```kex filename="invitations.kex"
main do
  let guests = Kex.embed("data/guests.txt")
  IO.printLine(guests.lines)
  IO.printLine("${guests.lines.count} guests invited")
end
```

```output filename="OUTPUT"
["Ada", "Béla", "Cecília"]
3 guests invited
```

The path is relative to the source file that contains the call, not to the directory you run `kex` from. The built program does not need `data/guests.txt` anymore, which makes `Kex.embed` handy for templates and other fixed assets. In exchange, the file becomes an input of the build: change it, and you have to build again.

It combines with compile-time constants, so you can process the file while compiling, too:

```kex filename="guest_list.kex"
compiled do
  let GUESTS = Kex.embed("data/guests.txt").lines
  let GUEST_COUNT = GUESTS.count
end

main do
  IO.printLine(GUESTS)
  IO.printLine(GUEST_COUNT)
end
```

```output filename="OUTPUT"
["Ada", "Béla", "Cecília"]
3
```

Since the compiler reads the file, it has to know the path. This example won't compile:

```kex filename="dynamic_embed.kex"
main do
  let file = "data/guests.txt"
  IO.printLine(Kex.embed(file))
  # ERROR: Kex.embed's argument must be a plain string literal naming the file to
  #        embed. The path has to be knowable to the compiler, not just to the
  #        running program
end
```

A missing file fails the build as well, with ``Kex.embed: cannot read 'data/missing.txt'``. The [Strings chapter](../strings/) shows how templates build on `Kex.embed`, and the [IO chapter](../io/) covers reading files at runtime.

## Keep compile-time code pure

Compile-time code runs in the compiler, once, before your program exists. Effects there don't do what they look like they do:

```kex filename="noisy.kex"
compiled do
  IO.printLine("compiling...")
  let ANSWER = 42
end

main do
  IO.printLine(ANSWER)
end
```

```sh
mkdir -p build
kex -c -q -o build noisy.kex
kex build/kex_noisy.beam
```

```output filename="OUTPUT"
compiling...
42
```

`compiling...` was printed by the `kex -c` step. Running the built program only prints `42`. The current compiler does not reject this, but treat everything inside `compiled do` as pure code with two deliberate exceptions: `ENV.get` and `Kex.embed`.

> [!TIP]
> **Start without `compiled`.** Write the plain runtime version first and test it. Move a piece into a `compiled` block only when computing it early is measurably useful, or when generating declarations removes real repetition. A `compiled` block makes code harder to read, so it should pay for itself.

Continue with [Troubleshooting](../troubleshooting/).
