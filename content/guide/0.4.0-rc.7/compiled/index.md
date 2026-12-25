---
id: "guide-0-4-0-rc-7-compiled"
title: "Compile-time programming"
description: "Compute constants, generate declarations, and embed files while the program is built."
path: "/guide/0.4.0-rc.7/compiled/"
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
    Dish { name: "ramen", price: 1200 },
    Dish { name: "gyoza", price: 600 }
  ]
  let TOTAL = MENU.map(&.price).sum
  let EXTRAS = { edamame: 400, rice: 200 }
end

main do
  MENU.each { |dish| IO.printLine("${dish.name}: ${dish.price} yen") }
  IO.printLine("Total: ${TOTAL} yen")
  IO.printLine(EXTRAS)
end
```

```output filename="OUTPUT"
ramen: 1200 yen
gyoza: 600 yen
Total: 1800 yen
{ edamame: 400, rice: 200 }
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

Compile-time code runs in the compiler, once, before your program exists. Anything there that reaches outside the program wouldn't do what it looks like it does. A line printed while compiling would show up in the build, not when the program runs, and a date read while compiling would be frozen into the program forever. So the compiler refuses it:

```kex filename="built_on.kex"
compiled do
  let BUILT_ON = Date.today  # ERROR: this call reaches outside the program (through `Time.nowNanos`), and compile-time code must be pure
end

main do
  IO.printLine("This program was built on ${BUILT_ON}.")
end
```

The error names the call deep down that touches the outside world, here the clock behind `Date.today`. The same goes for printing, reading files or the environment, processes and the network, whether you call them in the block itself or in a function the block calls. You can't `rescue` your way around it either:

```kex filename="noisy.kex"
compiled do
  IO.printLine("compiling...")  # ERROR: this call reaches outside the program (through `IO.printLine`), and compile-time code must be pure
  let ANSWER = 42
end

main do
  IO.printLine(ANSWER)
end
```

The fix is to do it at runtime, in `main` or a `foul` function, where effects belong. Because of this rule, the same source and the same compiler always build the same program, and the compiler can keep the results of a `compiled` block between builds instead of running it again.

## Build settings

Sometimes you do want a build to differ: a community and an enterprise edition, a build tag, a feature switch. The build gets those as explicit settings instead of reading them from somewhere. Each one is given on the command line with `--define KEY=VALUE` (or `-D`, as often as you need), and compile-time code reads them from `Kex.BUILD_ARGS`, a `Map<String, String>`:

```kex filename="edition.kex"
compiled do
  let EDITION = Kex.BUILD_ARGS.get("edition", "community")
  let BANNER = "Photo share (${EDITION} edition)"
end

main do
  IO.printLine(BANNER)
end
```

```output filename="OUTPUT"
Photo share (community edition)
```

Nothing was defined, so `get` fell back to `"community"`. Now build it with a setting, then run the result. `kex -c` builds the program without running it, `-o` picks the directory the files go to, `-q` keeps the compiler quiet, and the main module is written as `kex_<file name>.beam`:

```sh
kex -c -q -o build --define edition=enterprise edition.kex
kex build/kex_edition.beam
```

```output filename="OUTPUT"
Photo share (enterprise edition)
```

The setting existed only while compiling. Its value was baked into `BANNER`, and the built program doesn't need, or see, any `--define`. That's also why reading `Kex.BUILD_ARGS` anywhere outside a `compiled` block is an error:

```kex filename="runtime_args.kex"
main do
  IO.printLine(Kex.BUILD_ARGS.get("edition", "community"))  # ERROR: `Kex.BUILD_ARGS` holds the build's settings, which exist only while the program is built
end
```

The settings are always strings. Convert one in the block, as in `Kex.BUILD_ARGS.get("port", "8080").to(Integer)`, so the program gets a value of the right type. When the same key is defined twice, the later `--define` wins.

> [!CAUTION]
> A value read at compile time is part of the built program, so anyone with the program can read it. Never bake passwords, tokens or connection strings in this way, and remember that different settings give a different program. Read real configuration at runtime.

## Embedding files

The one way compile-time code reads a file is `Kex.embed`. A file it names is a declared input of the build, just like the source itself. It reads a file while compiling and puts its contents into the program as a `String`, and it doesn't need a `compiled` block:

```text filename="data/guests.txt"
Ada
Grace
Yuki
```

```kex filename="invitations.kex"
main do
  let guests = Kex.embed("data/guests.txt")
  IO.printLine(guests.lines)
  IO.printLine("${guests.lines.count} guests invited")
end
```

```output filename="OUTPUT"
["Ada", "Grace", "Yuki"]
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
["Ada", "Grace", "Yuki"]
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
> **Start without `compiled`.** Write the plain runtime version first and test it. A constant doesn't need a block either: `let MAX_UPLOAD_MB = 25` at the top level works just as well. Move a piece into a `compiled` block only when computing it early is measurably useful, or when generating declarations removes real repetition. A `compiled` block makes code harder to read, so it should pay for itself.

Continue with [Troubleshooting](../troubleshooting/).
