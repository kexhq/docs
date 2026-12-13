---
id: "guide-0-4-0-rc-5-compiled"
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

```kex filename="config.kex"
compiled do
  let MAX_UPLOAD_MB = 25
  let MAX_UPLOAD_BYTES = MAX_UPLOAD_MB * 1024 * 1024
  let BANNER = "Photo share: uploads up to ${MAX_UPLOAD_MB} MB".upperCase
  let THUMBNAILS = (0..3).map { |n| 64 * 2.pow(n) }
end

main do
  IO.printLine(BANNER)
  IO.printLine(MAX_UPLOAD_BYTES)
  IO.printLine(THUMBNAILS)
end
```

```output filename="OUTPUT"
PHOTO SHARE: UPLOADS UP TO 25 MB
26214400
[64, 128, 256, 512]
```

The output looks like nothing special happened, and that is the point. The interesting part is *when* it happened. `MAX_UPLOAD_BYTES` was computed while compiling, and the compiler put the literal `26214400` into every place that uses it. The finished program never multiplies anything and never calls `upperCase` for `BANNER`.

A later constant can use an earlier one, as `MAX_UPLOAD_BYTES` uses `MAX_UPLOAD_MB`. Constants are not limited to numbers and strings either: lists, maps, tuples, records and sum type values work too.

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
  let EXTRAS = { bread: 300, salad: 900 }
end

main do
  MENU.each { |dish| IO.printLine("${dish.name}: ${dish.price} Ft") }
  IO.printLine("Total: ${TOTAL} Ft")
  IO.printLine(EXTRAS)
end
```

```output filename="OUTPUT"
lángos: 1500 Ft
gulyás: 3200 Ft
Total: 4700 Ft
{ bread: 300, salad: 900 }
```

> [!NOTE]
> The upper-case names are a convention for "magic" constants like `PI`, as mentioned in [Syntax and control flow](../syntax/). A lower-case `let` in a `compiled` block is a compile-time constant as well. What matters is that the `let` has no parameter list: `let total = ...` is a constant, while `let total(x: Integer) = ...` is a function, which behaves differently (see [Compiled functions](#compiled-functions)).

### Seeing what the compiler did

Two flags show the program before and after the compile-time step. `--parse` prints an outline of the program as you wrote it:

```sh
kex --parse config.kex
```

```output filename="OUTPUT"
Program (2 items)
  Compiled block
  Main (3 expressions)
```

`--expand` prints it after the `compiled` blocks ran:

```sh
kex --expand config.kex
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

When you run the file with `kex built_on.kex`, it is compiled and run right away, so the two lines agree. Compile it once with `kex -c`, which builds the program without running it, then run the result next week, and only the second line moves on.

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

```kex filename="log_lines.kex"
compiled do
  ["debug", "info", "warning"].eachIndexed do |level, severity|
    let %{level + "Line"}(message: String) -> String do
      "[${severity}] ${level.upperCase}: ${message}"
    end
  end
end

main do
  IO.printLine(debugLine("cache warmed up"))
  IO.printLine(infoLine("listening on port 8080"))
  IO.printLine(warningLine("disk is 90% full"))
end
```

```output filename="OUTPUT"
[0] DEBUG: cache warmed up
[1] INFO: listening on port 8080
[2] WARNING: disk is 90% full
```

The loop runs at compile time and declares three separate functions. `level` and `severity` only exist while compiling: each generated body gets its own values baked in as literals, so `infoLine` contains a plain `1` and a plain `"info"`, and there is no loop or lookup left at runtime. `--expand` confirms it:

```sh
kex --expand log_lines.kex
```

```output filename="OUTPUT"
Program (4 items)
  Main (3 expressions)
  Function: debugLine
  Function: infoLine
  Function: warningLine
```

Splicing works for functions, types and records:

| Spelling | Meaning |
| --- | --- |
| `let %name(...)` | Uses the value of the compile-time binding `name` as the function's name |
| `let %{expression}(...)` | Computes the name from any compile-time expression, like `%{level + "Line"}` |
| `type %{...} = ...` | Generates a type, see below |
| `record %{...} do ... end` | Generates a record, see below |

The generated names still have to follow the usual naming rules. This example won't compile:

```kex filename="bad_name.kex"
compiled do
  ["Warning"].each do |level|
    let %level(message: String) -> String = "Warning: ${message}"
    # ERROR: generated function name `Warning` must start with a lower-case letter
  end
end
```

### Generating units

Generated functions are ordinary functions, so UFCS works on them. That lets you build small, readable vocabularies from a table:

```kex filename="sizes.kex"
record Size do
  bytes : Integer
end

compiled do
  let UNITS = [("kilobyte", 1024), ("megabyte", 1024 * 1024)]

  UNITS.each do |unit, bytes|
    let %{unit + "s"}(count: Integer) -> Size = Size { bytes: count * bytes }
  end
end

main do
  IO.printLine(3.kilobytes.bytes)
  IO.printLine(2.megabytes.bytes)
end
```

```output filename="OUTPUT"
3072
2097152
```

`3.kilobytes` is `kilobytes(3)`, a function that did not exist until the compiler generated it from `UNITS`. Adding a `("gigabyte", 1024 * 1024 * 1024)` row would give you `gigabytes` for free.

### Inside a module

A `compiled` block inside a module generates members of that module:

```kex filename="shipping.kex"
module Shipping do
  compiled do
    let RATES = [("standard", 990), ("express", 2490), ("overnight", 4990)]

    RATES.each do |speed, rate|
      let %{speed + "Cost"}(parcels: Integer) -> Integer = parcels * rate
    end
  end
end

main do
  IO.printLine(Shipping.standardCost(2))
  IO.printLine(Shipping.overnightCost(3))
end
```

```output filename="OUTPUT"
1980
14970
```

The generated functions are ordinary members of `Shipping`, so outside the module you call them with the module name, like any other.

> [!TIP]
> **Generate few, predictable names.** Generated functions don't appear anywhere in your source, so readers (and search tools) can't find them by name. Keep the input table short and next to the loop, and pick names that can't be confused with standard-library functions. A generated `first` would quietly compete with `List.first`.

## Generating types and records

Types and records can be generated the same way. Their names must start with an upper-case letter, so lower-case data usually goes through `capitalize`:

```kex filename="generated_types.kex"
compiled do
  ["celsius", "fahrenheit"].each do |unit|
    type %{unit.capitalize} = Float
  end

  ["email", "sms"].each do |channel|
    record %{channel.capitalize + "Notice"} do
      retries : Integer = 1
    end
  end
end

main do
  let outside: Celsius = 21.5
  IO.printLine(outside)

  let notice = EmailNotice { retries: 3 }
  IO.printLine(notice.retries)
  IO.printLine(SmsNotice {}.retries)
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
  ["email"].each do |channel|
    type %channel = String
    # ERROR: generated type name `email` must start with an upper-case letter.
    #        Try `%{name.capitalize}`
  end
end
```

The hint always spells the binding as `name`. Here you would write `%{channel.capitalize}`.

## Compiled functions

A function with parameters declared inside a `compiled` block is not evaluated right away. It stays a normal function, but the compiler is allowed to run calls to it early: when every argument of a call is known while compiling, the call is replaced by its result. The rest run at runtime as usual.

```kex filename="shipping_cost.kex"
module Shipping do
  compiled do
    let cost(speed: Atom, parcels: Integer) -> Integer do
      let perParcel = match speed do
        :standard => 990
        :express  => 2490
        _         => 4990
      end
      parcels * perParcel
    end
  end
end

foul askParcels -> Integer = 4

main do
  IO.printLine(Shipping.cost(:standard, 2))
  let parcels = askParcels
  IO.printLine(Shipping.cost(:express, parcels))
end
```

```output filename="OUTPUT"
1980
9960
```

Both calls print the right answer, so you can't tell from the output which one was computed by the compiler. `--collapse-report` tells you:

```sh
kex --collapse-report shipping_cost.kex
```

```output filename="OUTPUT"
collapse: 1 of 2 evaluated at compile time
  shipping_cost.kex:17:29 collapsed
  shipping_cost.kex:19:29 kept — the value of `parcels` is not known at compile time, and this operator needs it
1980
9960
```

The first call only had literals, so the program contains `1980` in its place. The second depends on `askParcels`, whose value is only known at runtime, so it was kept as a normal call. The report goes to the error output and the program still runs afterwards.

This is how a small DSL (see [Blocks and small DSLs](../blocks/)) can cost nothing at runtime: when a stylesheet or a query is written entirely with literals, the compiler turns it into its final value.

> [!IMPORTANT]
> **Collapsing is an optimization, not a guarantee.** A call that can't be evaluated early is kept and still gives the correct result at runtime. A passing test proves the behavior, not that something was folded. Use `--collapse-report` when the difference matters to you.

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

Build it with `kex -c`, then run the result. `-o` picks the directory the files go to, `-q` keeps the compiler quiet, and the main module is written as `kex_<file name>.beam`:

```sh
kex -c -q -o build noisy.kex
kex build/kex_noisy.beam
```

```output filename="OUTPUT"
compiling...
42
```

`compiling...` was printed by the `kex -c` step. Running the built program only prints `42`. The current compiler does not reject this, but treat everything inside `compiled do` as pure code with two deliberate exceptions: `ENV.get` and `Kex.embed`.

## Reading the build environment

The first exception is `ENV.get`, whose value is baked into the program:

```kex filename="edition.kex"
compiled do
  let EDITION = ENV.get("APP_EDITION", "community")
  let BANNER = "Photo share (${EDITION} edition)"
end

main do
  IO.printLine(BANNER)
  IO.printLine(ENV.get("APP_EDITION", "not set at runtime"))
end
```

```output filename="OUTPUT"
Photo share (community edition)
not set at runtime
```

The difference shows when you build and run separately:

```sh
APP_EDITION=enterprise kex -c -q -o build edition.kex
kex build/kex_edition.beam
```

```output filename="OUTPUT"
Photo share (enterprise edition)
not set at runtime
```

The variable was set while compiling, so the banner says "enterprise". It was not set while running, so the runtime `ENV.get` falls back to its default.

> [!CAUTION]
> A value read at compile time is part of the built program, so anyone with the program can read it. Never bake passwords, tokens or connection strings in this way, and remember that a different build environment gives a different program. Read real configuration at runtime.

## Embedding files

The second exception is `Kex.embed`. It reads a file while compiling and puts its contents into the program as a `String`, and it doesn't need a `compiled` block:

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

A missing file fails the build as well, with ``Kex.embed: cannot read 'data/missing.txt'``. [Strings and binary data](../strings/) shows how templates build on `Kex.embed`, and [Files and structured data](../io/) covers reading files at runtime.

> [!TIP]
> **Start without `compiled`.** Write the plain runtime version first and test it. Move a piece into a `compiled` block only when computing it early is measurably useful, or when generating declarations removes real repetition. A `compiled` block makes code harder to read, so it should pay for itself.

Continue with [Troubleshooting](../troubleshooting/).
