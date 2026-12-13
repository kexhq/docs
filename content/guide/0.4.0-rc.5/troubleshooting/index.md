---
id: "guide-0-4-0-rc-5-troubleshooting"
title: "Troubleshooting"
description: "Common compiler errors and surprises, why they happen, and how to fix them."
path: "/guide/0.4.0-rc.5/troubleshooting/"
draft: false
template: "page"
---
Sooner or later every program refuses to compile, or compiles and does something odd. This chapter collects the mistakes that come up most often, with the message the compiler prints, the reason behind it, and the fix. Many of them come from habits of other languages, so if Kex code looks like Ruby to you, you are in the right place.

## Before anything else

A few checks save a lot of time:

1. **Check the version.** `kex --version` prints something like `kex 0.4.0-rc.5`. This guide follows the 0.4.0-rc.5 pre-release, and the language still changes between releases. An older or newer toolchain may reject a valid example.
2. **Read the first error first.** One mistake can cause several follow-up errors. Fix the first one and compile again.
3. **Type-check without running.** `kex -C file.kex` runs the checks only and prints `No errors found.` when it is happy.
4. **Look things up.** `kex -s List` lists everything a module offers, `kex -s List.find` explains a single function with examples, and `kex -s find` searches every module for a name.

### Options go before the file name

Everything after the file name belongs to *your* program, not to the compiler:

```kex filename="args.kex"
main(args) do
  IO.printLine("arguments: ${args}")
end
```

```sh
kex args.kex -C
```

```output filename="OUTPUT"
arguments: ["-C"]
```

The program ran and received `-C` as an argument. `kex -C args.kex` is what you meant.

## Effects and purity

### "cannot call foul function ... from pure context"

```kex filename="pure.kex"
let fact(n: Integer) -> Integer do
  let f = (2..n).product
  IO.printLine("${n}! = ${f}")  # ERROR: cannot call foul function 'IO.printLine' from pure context
  f
end
```

**Why:** `let` declares a pure function, and printing is a side effect. The same error appears when the effect is inside a block that a pure function writes, such as `names.each { |n| IO.printLine(n) }`.

**Fix:** either return the data and print it in `main`, or declare the function with `foul`. See [Functions and blocks](../functions/#side-effects).

## Optional values

### An `Optional` used as a plain value

```kex filename="optional_plus.kex"
main do
  let n = "42".to(Integer)
  IO.printLine(n + 1)  # ERROR: `+` is not defined for Integer? and Integer
end
```

```kex filename="optional_call.kex"
main do
  let guests = ["Ada", "Béla"]
  IO.printLine(guests.first.upperCase)
  # ERROR: `upperCase` expects argument 1 to be Char, but got String?
end
```

**Why:** `to`, `first`, `get`, `find` and many others return an `Optional` (`Integer?`, `String?`), because they might have nothing to give back. The second message mentions `Char` because it lists the `upperCase` functions that exist, and none of them takes a `String?`.

**Fix:** decide what happens when the value is missing. `.or(default)` gives a fallback, `if let Just(x) = ...` or `match` handles both cases, and `.try` passes the failure on. The [Optional](../types/optional/) and [Result](../types/result/) chapters show all of them:

```kex filename="optional_fixed.kex"
main do
  let n = "42".to(Integer).or(0)
  IO.printLine(n + 1)

  let guests = ["Ada", "Béla"]
  IO.printLine(guests.first.or("nobody").upperCase)
end
```

```output filename="OUTPUT"
43
ADA
```

### "`.try` can fail, and ... cannot hold the failure"

```kex filename="try.kex"
let firstGuest(guests: [String]) -> String = guests.first.try
# ERROR: `.try` can fail, and `firstGuest` returns String, which cannot hold
#        the failure: return a Result or an Optional, or handle it with
#        `trying` or a `rescue`
```

**Why:** `.try` leaves the function when the value is missing. The function then has to return *something*, and a plain `String` has no room for "nothing".

**Fix:** let the return type hold the failure (`-> String?`), or say what to return instead with a `rescue`:

```kex filename="try_fixed.kex"
let firstGuest(guests: [String]) -> String? = Just(guests.first.try)

let firstGuestOrHost(guests: [String]) -> String do
  guests.first.try
rescue return "the host"
end

main do
  IO.inspect(firstGuest([]))
  IO.printLine(firstGuestOrHost([]))
end
```

```output filename="OUTPUT"
None : Optional
the host
```

## Habits from other languages

Kex borrowed its looks from Ruby, but a lot of Ruby (and other languages) does not carry over. These are the usual suspects:

| You wrote | Compiler says | Write instead |
| --- | --- | --- |
| `def double(n) ... end` | ``unexpected token at top level: end`` | `let double(n: Integer) = n * 2` |
| `elsif n > 1` | ``undefined name: `elsif` `` | `elif n > 1` |
| `let guests = nil` | ``undefined name: `nil` `` | an `Optional`: `None` or `Just(x)` |
| `1 -> "one"` in a `match` | `expected '=>' in match clause, got ->` | `1 => "one"` |
| `x == 1 ? "a" : "b"` | ``expected ')' after arguments, got ?`` (inside a call) | `x == 1 then "a" else "b"` |
| `5.sec` | ``undefined function `sec` for `Integer` `` | `5.second` (see [Time and units](../time/)) |
| `let next = 1` | `` `next` is a reserved keyword in Kex, so it cannot name a function. Rename it `` | another name |

The `&` and `~` shorthands have their own list of Ruby spellings in [Blocks and small DSLs](../blocks/), for example `map(&double)`, which is `map(~double)` in Kex.

Two more deserve special attention, because the compiler doesn't catch them:

```kex filename="ruby_interpolation.kex"
main do
  let name = "Ada"
  IO.printLine("Hello, #{name}!")
  IO.printLine("Hello, ${name}!")
end
```

```output filename="OUTPUT"
Hello, #{name}!
Hello, Ada!
```

`#{...}` is just text in Kex. Interpolation is `${...}`.

The other one is creating records. A record literal uses braces, and there is no `new` and no constructor call:

```kex filename="record_literal.kex"
record Guest do
  name : String
end

main do
  let ada = Guest { name: "Ada" }   # correct
  let bela = Guest.new(name: "Béla")  # ERROR: undefined function `new` for `Guest`
  IO.printLine(ada.name)
end
```

`Guest(name: "Ada")` is wrong as well, and the compiler says so: `` `Guest` is a record, not a function: build one by writing its fields in braces after the name ``.

If you see ``undefined function `new` `` for one of your own records, look for a record built like an object. The [Records](../records/) chapter has the details.

## Syntax and bindings

### A `= expression` body must start on the same line

```kex filename="newline_body.kex"
let double(n: Integer) -> Integer =
  n * 2  # ERROR: a function body on its own line goes in `do ... end`: write `do`
         #        in place of `=`, and `end` after the body (reported on the line above)
```

**Why:** the short function form expects its expression right after `=`. The compiler tells you exactly that, and suggests the fix.

**Fix:** keep the start of the expression on the `=` line, or use `do ... end` for anything that doesn't fit:

```kex filename="newline_fixed.kex"
let double(n: Integer) -> Integer = n * 2

let quadruple(n: Integer) -> Integer do
  double(double(n))
end

main do
  IO.printLine(quadruple(3))
end
```

```output filename="OUTPUT"
12
```

### "cannot use '!' on immutable binding"

```kex filename="bang.kex"
main do
  let guests = ["Ada"]
  guests.push!("Béla")  # ERROR: cannot use '!' on immutable binding: guests
end
```

**Why:** a function call ending in `!` replaces the receiver with the result, which means reassigning it. A `let` can't be reassigned.

**Fix:** declare it with `var guests = ["Ada"]`, or keep the `let` and use the non-mutating version: `let more = guests.push("Béla")`.

### Calls without parentheses

Without parentheses, a function name followed by an argument is *not* a call with that argument. At best it compiles and silently does nothing. This prints an empty line instead of the greeting:

```kex filename="silent.kex"
main do
  IO.printLine "Hello, world!"
end
```

`IO.printLine` and `"Hello, world!"` are read as two separate expressions: a call without arguments, and a string that nobody uses. A brace block doesn't help either: `let r = runTwiceFor 5 { |x| x * 2 }` doesn't even parse, because the compiler expects the line to end after `runTwiceFor`.

**Fix:** always use parentheses, `IO.printLine("Hello, world!")`. The only call that may leave them out is one followed by a `do ... end` block, as explained in [Blocks and small DSLs](../blocks/).

## Pattern matching

### A match that misses a case

```kex filename="fees.kex"
type PaymentMethod = Cash | Card | Transfer

let fee(payment: PaymentMethod) -> Integer do
  match payment do  # ERROR: non-exhaustive match on PaymentMethod: missing case(s) Transfer
    Cash => 0
    Card => 150
  end
end
```

**Why:** a `match` must handle every possible value, so that a new constructor can't slip through unnoticed.

**Fix:** add the missing arm, or a `_ => ...` fallback when the remaining cases really are all the same. Prefer listing them: when somebody adds `Voucher` later, the compiler will point at every `match` that needs a decision.

## Blocks and closures

### A block's changes are lost

```kex filename="lost_update.kex"
main do
  var clicks = 0
  let click = { clicks += 1 }
  click()
  click()
  IO.printLine(clicks)
end
```

```output filename="OUTPUT"
0
```

**Why:** a block captures the *values* of the variables around it. Only a block written directly as an argument of a call, like `[1, 2].each { |n| total += n }`, can update the caller's variables. A block that was stored in a binding first works on its copies.

**Fix:** write the block inline, or better, compute the value with `reduce`, `count` or `sum` instead of a counter. For state that must survive between calls, use a process (see [Processes and tasks](../processes/)).

> [!CAUTION]
> The interpreter (`kex -R`) currently shares the variable and prints `2` for this program. If a program behaves differently with `kex` and `kex -R`, suspect a block that reassigns a captured variable.

### "'break' cannot be used inside a closure"

```kex filename="break.kex"
main do
  [1, 2, 3].each do |n|
    break if n == 2  # ERROR: 'break' cannot be used inside a closure
    IO.printLine(n)
  end
end
```

**Why:** `break` and `next` belong to `while` and `loop`. A block is a function, and leaving a function is `return`.

**Fix:** use `takeWhile`, `find` or `filter` for the same effect, a `return` to leave the surrounding function, or rewrite the iteration as a `while` loop.

### A `let` inside a collecting block

```kex filename="collecting.kex"
let shoppingList(items: Block<[String]>) -> [String] = items()

main do
  let list = shoppingList do
    "bread"
    let extra = "milk"  # ERROR: type mismatch: expected String, got Void
    extra
  end
end
```

**Why:** in a `Block<[A]>` every line becomes an element of the list, and a `let` has no value.

**Fix:** compute the bindings before the block:

```kex filename="collecting_fixed.kex"
let shoppingList(items: Block<[String]>) -> [String] = items()

main do
  let extra = "milk"
  let list = shoppingList do
    "bread"
    extra
  end
  IO.printLine(list)
end
```

```output filename="OUTPUT"
["bread", "milk"]
```

### "expected Void -> Integer, got () -> Integer"

```kex filename="unit_arrow.kex"
main do
  let thunk: () -> Integer = { 42 }  # ERROR: type mismatch: expected Void -> Integer,
                                     # got () -> Integer
  IO.printLine(thunk())              # ERROR: `thunk` expects 1 argument(s), got 0
end
```

**Why:** the current compiler reads `() -> Integer` as a function taking one `Void` argument, not as "a function without parameters", even though it prints block types that way ([kexhq/kex#884](https://github.com/kexhq/kex/issues/884)).

**Fix:** write `Block<Integer>`, which means the same thing and works.

## Names

### Your function takes over a standard-library name

```kex filename="first.kex"
let first(guests: [String]) -> String = "the host"

main do
  let guests = ["Ada", "Béla"]
  IO.inspect(guests.first)
end
```

```output filename="OUTPUT"
"the host" : String
```

**Why:** with UFCS, `guests.first` simply calls the function `first` that fits the argument best, and your own top-level `first` for `[String]` beats the standard library's generic one. No error, no warning, and suddenly `first` doesn't return an `Optional` anymore. In bigger programs the result can be a type error that mentions some unrelated standard-library type, or a crash deep inside a `List` function.

**Fix:** give your functions specific names: `firstGuest`, `guestCount`, `guestName`. Be careful with short, common words (`first`, `count`, `name`, `path`, `contains?`, `parse`) and with names of standard-library modules (`File`, `Node`, `Date`) for your records. `kex -s first` shows you whether a name is already taken.

### "ambiguous name ..., imported from both ..."

```kex filename="ambiguous.kex"
module Hungarian do
  let greeting -> String = "Jó napot!"
end

module German do
  let greeting -> String = "Guten Tag!"
end

using Hungarian
using German  # ERROR: ambiguous name `greeting`, imported from both `Hungarian` and `German`

main do
  IO.printLine(greeting)
end
```

**Why:** two `using` lines brought the same name into scope, and the compiler won't guess which one you meant.

**Fix:** import only what you need with `using Hungarian, only: [...]` or `except: [...]`, or call the qualified name, `Hungarian.greeting`. See [Modules](../modules/).

### "module not found in source roots"

```kex filename="shop_app.kex"
using Shop  # ERROR: module not found in source roots: Shop

main do
  IO.printLine(Shop.welcome("Ada"))
end
```

**Why:** the compiler looks for `module Shop` in a file named `shop.kex` inside its source roots. Those are the directories you give with `--source-root DIR` (as many as you like), then the `lib/` and `src/` folders next to the program, if they exist. The program's own directory is searched only when there are no other roots, so once a `lib/` folder appears, a `shop.kex` next to the program is no longer found. A file with a different name, outside the roots, or without a `module Shop` line is not found either.

**Fix:** check the file name and its `module` line. Move the module into `lib/` or `src/`, which are picked up automatically, or list every directory to search, including the program's own: `kex --source-root . --source-root vendor shop_app.kex`. Or, for a package with dependencies, run it through Tey (see [Packages](../packages/)). When the name of the file and the module disagree, the compiler tells you, for example: ``module `Shop` is declared in a file whose path names `Shoop` ``.

## Backends

`kex file.kex` runs your program on the [BEAM](https://en.wikipedia.org/wiki/BEAM_(Erlang_virtual_machine)), while `kex -R file.kex` uses the built-in tree-walking interpreter. Most programs behave the same on both, but not all.

### Networking returns `UnsupportedBackend`

```kex filename="client.kex"
using Net.HTTP

main do
  match Client.open do
    Ok(client) => IO.printLine("client ready")
    Error(e) => IO.printLine("cannot open a client: ${e}")
  end
end
```

```sh
kex -R client.kex
```

```output filename="OUTPUT"
cannot open a client: Net.NetError { kind: UnsupportedBackend, message: "HTTP client is not available on the tree-walking backend", operation: HTTPClient, phase: None, progress: None }
```

**Why:** real sockets, DNS, HTTP and WebSockets are only implemented on the BEAM. Plain `kex client.kex` prints `client ready`.

**Fix:** run network code without `-R`. See [Networking](../networking/).

## Streams

### A stream that never finishes

```kex filename="endless.kex"
main do
  let countdown = Stream.from(99) { |n| n - 1 }
  IO.printLine(countdown.filter { |n| n > 100 }.take(1))  # hangs forever
end
```

**Why:** a stream is infinite. `take(1)` waits for the first element that passes the filter, and since the countdown only ever goes down, there never is one.

**Fix:** limit the stream *before* searching it, so the question has an end:

```kex filename="bounded.kex"
main do
  let countdown = Stream.from(99) { |n| n - 1 }
  IO.printLine(countdown.filter { |n| n.dividesBy?(10) }.take(3))
  IO.inspect(countdown.take(100).find { |n| n > 100 })
end
```

```output filename="OUTPUT"
[90, 80, 70]
None : Optional
```

See [Streams and feeds](../streams/) for more.

## Building

### "prebuilt standard library is missing"

`kex -c` stops with `error: prebuilt standard library is missing; rebuild or reinstall the Kex toolchain`.

**Why:** the compiler copies the compiled standard library it ships with into the output directory, and it couldn't find it. The `-o` directory is not the cause: `kex -c -o build` creates `build` when it doesn't exist yet. The install is broken or incomplete.

**Fix:** reinstall the compiler, for example with `tey kex install 0.4.0-rc.5`, and check that `tey kex which` points to it.

### Don't silence the checker

`kex --no-check file.kex` runs a program without type checking. It is useful for exactly one thing: finding out whether a problem is in the checker or in the runtime. A program that only runs with `--no-check` is not a working program, so don't take a successful run as proof that the code is right.

## Narrowing a problem down

When the cause isn't obvious, make the program smaller until it is. Suppose a program reads a file, parses it, and prints a report, and somewhere along the way the result is wrong:

1. Replace the file read with a literal string. If the problem is still there, it's in parsing or reporting. If it's gone, look at the file.
2. Add type annotations where a value's type is unclear. A wrong guess about a type usually turns into a clear error message right where you guessed.
3. Run `kex -C` to see whether the problem is found while checking or only at runtime.
4. Compare `kex file.kex` with `kex -R file.kex`. A difference points to one of the backend gaps above.

Once you have found and fixed it, keep the small program as a test: put the input that failed into a `.spec.kex` file with the result you now expect (see [Testing](../testing/)). A good test fails with the old code.

> [!TIP]
> **Report what you found.** A good report includes the output of `kex --version`, the backend (`kex` or `kex -R`), your operating system, the smallest program that shows the problem, the complete first error message, and the exact command you ran. For packages, include the manifest and the locked dependency versions. Never include passwords, tokens or real customer data.

Continue with [Kex vs X](../comparisons/).
