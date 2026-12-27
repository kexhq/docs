---
id: "guide-0-4-0-rc-8-errors"
title: "Errors"
description: "Return failures as values, pass them on with .try, recover with rescue and trying, and design your own error types."
path: "/guide/0.4.0-rc.8/errors/"
draft: false
template: "page"
---
Things go wrong. Files go missing, users type "six" where you asked for a number, and dice roll off the table. Many languages handle this with [exceptions](https://en.wikipedia.org/wiki/Exception_handling): an invisible second exit from every function, which nothing in its signature warns you about. Kex has no exceptions. A failure you can expect is an ordinary value, and the function's type tells you about it.

The [Optional](../types/optional/) and [Result](../types/result/) pages showed what these values look like, how to take them apart, and gave a first taste of `.try` and `rescue`. This chapter is about moving failures through a whole program: passing them on with `.try`, recovering with `rescue` and `trying`, and designing error types that are pleasant to work with.

## Two kinds of failure

Kex separates failures into two groups:

- **Expected failures** are part of a function's contract. Parsing user input, looking up a key or opening a file can fail on any perfectly correct program. These are returned as `Optional` or `Result` values, so the caller has to decide what to do about them.
- **Faults** are bugs: a broken invariant, a case that "can never happen", or a failed pattern binding like `let Just(x) = None`. These stop the program, because there is no meaningful way to carry on.

You can cause a fault yourself with `die`:

```kex filename="die.kex"
let sidesOf(dieName: String) -> Integer do
  match dieName do
    "d6"  => 6
    "d20" => 20
    _     => die("unknown die: ${dieName}")
  end
end

main do
  IO.printLine(sidesOf("d6"))
  IO.printLine(sidesOf("d7"))
  IO.printLine("never printed")
end
```

```output filename="OUTPUT"
6
fatal: unknown die: d7
```

The program stopped at the first unknown die, and the last line never ran.

`die` is fine for a real "this cannot happen" situation, but here it is the wrong tool: a seven-sided die is something a user can easily type in. The rest of this chapter shows how to turn that kind of failure into a value instead.

## Returning errors

Our running example will be a parser for [dice notation](https://en.wikipedia.org/wiki/Dice_notation), used by every tabletop game: `2d6` means "roll two six-sided dice", `1d20` means one twenty-sided die.

Parsing can go wrong in two ways: there is no `d` in the text, or one side of it is not a number. Each of these gets its own constructor in an error type:

```kex filename="dice.kex"
type DiceError = MissingD | BadNumber(String)

record Dice do
  count : Integer
  sides : Integer
end

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let countText = parts[0].or("")
  let sidesText = parts[1].or("")

  match Integer.parse(countText) do
    Error(_)  => Error(BadNumber(countText))
    Ok(count) => match Integer.parse(sidesText) do
      Error(_)  => Error(BadNumber(sidesText))
      Ok(sides) => Ok(Dice { count: count, sides: sides })
    end
  end
end

main do
  IO.printLine(parseDice("2d6"))
  IO.printLine(parseDice("six"))
  IO.printLine(parseDice("2dx"))
end
```

```output filename="OUTPUT"
Dice { count: 2, sides: 6 }
Error(MissingD)
Error(BadNumber("x"))
```

`Dice or! DiceError` is the short spelling of `Result<Dice, DiceError>`, read as "a `Dice`, or else a `DiceError`". `IO.printLine` doesn't show the `Ok` around a success, but it does show the `Error` around a failure.

The function works, but look at that `match` inside a `match`. Two numbers need two levels of nesting, a third number would need a third. Every step has to say the same thing: "if this failed, give up and return the error". Kex has a shortcut for exactly that.

## Passing failures on with `.try`

First, let's move the number parsing into a helper. `mapError` changes the error inside a `Result` and leaves a success alone, so `Integer.parse`'s own error becomes our `BadNumber`:

```kex filename="dice.kex"
parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }
```

Now `parseDice` can use `.try`:

```kex filename="dice.kex"
type DiceError = MissingD | BadNumber(String)

record Dice do
  count : Integer
  sides : Integer
end

parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let count = parseNumber(parts[0].or("")).try
  let sides = parseNumber(parts[1].or("")).try

  Ok(Dice { count: count, sides: sides })
end

main do
  IO.printLine(parseDice("2d6"))
  IO.printLine(parseDice("six"))
  IO.printLine(parseDice("2dx"))
end
```

```output filename="OUTPUT"
Dice { count: 2, sides: 6 }
Error(MissingD)
Error(BadNumber("x"))
```

Same output, no nesting. `.try` looks at the `Result` in front of it:

- On `Ok(value)` it unwraps the value, so `count` and `sides` are plain `Integer`s.
- On `Error(reason)` it stops the function right there, and `Error(reason)` becomes the function's result.

If you know [Rust](https://en.wikipedia.org/wiki/Rust_(programming_language)), this is its `?` operator. Unlike an exception, the failure can't fly past anyone unnoticed: it can only leave a function whose return type says it can fail.

### Where `.try` is allowed

That last rule is enforced. This example won't compile:

```kex filename="no_room.kex"
let parseDice(text: String) -> Dice do
  let parts = text.split("d")
  let count = Integer.parse(parts[0].or("")).try  # ERROR: `.try` can fail, and `parseDice`
                                                  # returns Dice, which cannot hold the
                                                  # failure: return a Result or an
                                                  # Optional, or handle it with
                                                  # `trying` or a `rescue`
  let sides = Integer.parse(parts[1].or("")).try  # ERROR: (the same message again)
  Dice { count: count, sides: sides }
end
```

`parseDice` promises a `Dice`, every single time. If `.try` failed there would be nothing to return, so the compiler refuses. The message also lists your options: declare a return type which can hold the failure (like we did above), or handle the failure in place with `rescue` or `trying`, which are explained below.

### Inferred results

The Optional page's `addFirstOf` declared no return type, and its `.try` made the result an `Integer?`. That is the general rule: in a function without a declared return type, a `.try` on an `Optional` makes the result `T?`, a `.try` on a `Result` makes it `T or! E`. Nothing is wrapped for you, so the body ends with the success written out, as `Just(...)` or `Ok(...)`:

```kex filename="inferred.kex"
let initial(names: [String]) = Just(names.first.try.upperCase)
let doubled(text: String) = Ok(Integer.parse(text).try * 2)

main do
  IO.inspect(initial(["ada", "grace"]))
  IO.inspect(initial([]))
  IO.inspect(doubled("21"))
end
```

```output filename="OUTPUT"
Just("ADA") : Optional<String>
None : Optional
Ok(42) : Result<Integer, ?>
```

`initial` declares no return type, yet the compiler knows it is a `String?`. Leave out the `Just(...)` and it won't compile, because a plain `String` can't sit beside the `None` that `.try` may return. For an empty list `names.first` is `None`, so `.try` stops the function and `None` is the result. The `?` in `Result<Integer, ?>` is the error type: `IO.inspect` works the type out from the value, and an `Ok` doesn't say what its error would have been.

The compiler won't guess when a function mixes the `.try` of an `Optional` with the `.try` of a `Result`, or when it also leaves early with `return`. This example won't compile:

```kex filename="mixed.kex"
let firstNumber(texts: [String]) do
  let text = texts.first.try  # ERROR: `.try` can fail, and `firstNumber` declares
                              # no result and mixes an Optional's `.try` with a
                              # Result's: declare it, as `Integer?` or
                              # `Integer or! E`, or handle the failure with
                              # `trying` or a `rescue`
  Integer.parse(text).try
end
```

Declare the result type, and the problem goes away.

> [!TIP]
> **Declare the result type of every function which uses `.try`.** Inference is handy for one-liners, but a declared `Dice or! DiceError` is part of the function's contract: readers see what can go wrong without reading the body.

## Recovering with `rescue`

Passing failures on is only half of the story; at some point somebody has to deal with them. A function can end with a `rescue` section, which runs when a `.try` in the body fails. The section shares the function's `end`.

Let's add one more rule to the parser (nobody owns more than a hundred dice) and write a function that describes a roll in plain English:

```kex filename="describe.kex"
type DiceError = MissingD | BadNumber(String) | TooManyDice(Integer)

record Dice do
  count : Integer
  sides : Integer
end

parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let count = parseNumber(parts[0].or("")).try
  let sides = parseNumber(parts[1].or("")).try
  return Error(TooManyDice(count)) if count > 100

  Ok(Dice { count: count, sides: sides })
end

describeRoll : String -> String
let describeRoll(text) do
  let dice = parseDice(text).try
  "rolling ${dice.count} dice with ${dice.sides} sides"
rescue
  MissingD                     => "where is the 'd'?"
  BadNumber(t)                 => "'${t}' is not a number"
  TooManyDice(n) when n > 1000 => "${n} dice? Seriously?"
  TooManyDice(n)               => "${n} dice won't fit on the table"
end

main do
  ["2d6", "six", "xd6", "999d6", "5000d6"].each do |t|
    IO.printLine(describeRoll(t))
  end
end
```

```output filename="OUTPUT"
rolling 2 dice with 6 sides
where is the 'd'?
'x' is not a number
999 dice won't fit on the table
5000 dice? Seriously?
```

`describeRoll` returns a plain `String`. That is allowed now, because the `rescue` has a value for every failure the `.try` can produce. The arms work exactly like `match` arms: they match the error's constructors, they can take the data out of them (`t`, `n`), and they can have `when` guards. The first arm that matches wins, so the more specific `TooManyDice` arm comes first.

The compiler checks that the arms cover every error, just as it does for a `match`. Leave out the `MissingD` arm, and it says ``this `.try` can fail with MissingD (DiceError), which no arm of the `rescue` takes: add an arm for each, or a catch-all `_ => ...` ``.

### Catch-all rescue and fallback values

When you don't care about the exact reason, there are two shorter forms, both of which you met on the [Optional](../types/optional/#protecting-against-failures) page. `rescue |e|` catches everything, and can be followed by any number of lines; its last value is the function's result. `rescue return value` fits on one line, and is perfect when every failure gets the same value. The parser is the same as before; only `shortName` and `sidesOr6` are new:

```kex filename="catch_all.kex"
type DiceError = MissingD | BadNumber(String)

record Dice do
  count : Integer
  sides : Integer
end

parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let count = parseNumber(parts[0].or("")).try
  let sides = parseNumber(parts[1].or("")).try

  Ok(Dice { count: count, sides: sides })
end

let shortName(text: String) -> String do
  let dice = parseDice(text).try
  "${dice.count}d${dice.sides}"
rescue |e|
  let reason = "${e}"
  "invalid dice (${reason})"
end

let sidesOr6(text: String) -> Integer do
  parseDice(text).try.sides
rescue return 6
end

main do
  IO.printLine(shortName("1d20"))
  IO.printLine(shortName("1x20"))
  IO.printLine(sidesOr6("1d20"))
  IO.printLine(sidesOr6("nope"))
end
```

```output filename="OUTPUT"
1d20
invalid dice (MissingD)
20
6
```

`shortName`'s `rescue |e|` takes two lines just to show that it can; its last line is the result. `sidesOr6` falls back to a standard six-sided die when the text is broken. Notice that `.try` can sit in the middle of a chain: `parseDice(text).try.sides` unwraps the `Dice` and immediately reads its `sides`.

### What a `rescue` can see

A `rescue` can use the function's parameters, but not the bindings made in the body. The failure may have happened before they got a value:

```kex filename="rescue_scope.kex"
let half(text: String) -> String do
  let trimmed = text.trim
  "${Integer.parse(trimmed).try / 2}"
rescue |e|
  "'${trimmed}' is not a number"  # ERROR: the `rescue` cannot read `trimmed`, which its body binds
end
```

Use the parameter instead (`text.trim`), or wrap only the step that can fail in a [`trying` block](#trying-blocks), which can see everything bound before it.

### `.try` on an `Optional`

A missing value is often an error from the caller's point of view. Let's say we keep our favorite dice in a bag, a map from nicknames to the number of sides. `bag.get(name)` returns an `Integer?`, but we want to tell the caller *which* die was missing. `.try` unwraps the `Optional`, and a `rescue return` at the end of the function turns the `None` into a proper error:

```kex filename="bag.kex"
type BagError = EmptyBag | UnknownDie(String)

let favoriteSides(bag: Map<String, Integer>, name: String) -> Integer or! BagError do
  return Error(EmptyBag) if bag.empty?

  let sides = bag.get(name).try
  Ok(sides)
rescue return Error(UnknownDie(name))
end

main do
  let bag = { "classic": 6, "icosahedron": 20 }
  IO.printLine(favoriteSides(bag, "icosahedron"))
  IO.printLine(favoriteSides(bag, "d100"))
  IO.printLine(favoriteSides({}, "classic"))
end
```

```output filename="OUTPUT"
20
Error(UnknownDie("d100"))
Error(EmptyBag)
```

Without the `rescue` this function wouldn't compile: `.try` on an `Optional` fails with a `None`, and a `Result<Integer, BagError>` has nowhere to put one.

### Failing inside a block

A block is a function too, so a `.try` inside a block makes *the block's* result a `Result`, not the surrounding function's. (`~message` passes the parse error's `message` function as a block; [Transforming without unwrapping](#transforming-without-unwrapping) comes back to it.)

```kex filename="block_try.kex"
main do
  let parsed = ["1", "x", "3"].map { |t| Ok(Integer.parse(t).mapError(~message).try * 10) }
  IO.printLine(parsed)
end
```

```output filename="OUTPUT"
[Ok(10), Error("expected a digit at 0"), Ok(30)]
```

Just like a function, the block wraps its own success in `Ok(...)`. Each element got its own outcome: the `"x"` failed, while its neighbors were still parsed. The failure stays inside the block's result and never reaches the function around it.

To give each element a fallback instead, give the block a `rescue`, exactly as you would give one to a function:

```kex filename="ages.kex"
main do
  let ages = ["36", "seventeen", "42"]

  let numbers = ages.map do |text|
    Integer.parse(text).try
  rescue return 0
  end
  IO.printLine(numbers)

  let explained = ages.map do |text|
    "${Integer.parse(text).try} years"
  rescue |e|
    "not a number: ${text}"
  end
  IO.printLine(explained)
end
```

```output filename="OUTPUT"
[36, 0, 42]
["36 years", "not a number: seventeen", "42 years"]
```

The `rescue` replaces the value of the one block call that failed, so the other elements stay intact. A block's own `rescue return 0` is that block's fallback value: it does not leave `main`, even though a `return` written anywhere else in a block leaves the function the block was written in (the [Blocks](../blocks/#returning-from-a-block) chapter shows that rule).

`map` keeps what its block returns, so the failures end up in the list. `each` and `times` throw it away, and a failure would silently disappear with it. The compiler doesn't let that happen:

```kex filename="lost_failure.kex"
main do
  ["36", "seventeen"].each do |text|
    IO.printLine(Integer.parse(text).try)  # ERROR: `.try` can fail, and the result of this block is thrown away
  end
end
```

The fix is the same as before: give the block a `rescue`, so the failure is dealt with on the spot.

```kex filename="skip_bad_ages.kex"
main do
  ["36", "seventeen", "42"].each do |text|
    IO.printLine(Integer.parse(text).try)
  rescue
    _ => IO.printLine("skipping ${text}")
  end
end
```

```output filename="OUTPUT"
36
skipping seventeen
42
```

### `rescue` in `main`

`main` returns nothing, so a failing `.try` there has nobody to pass the failure to, and it stops the program, as you saw on the [Optional](../types/optional/#unwrapping-via-try) page. That is fine for a quick script, but not for anything a user will run: handle failures before they reach `main`, or give `main` a `rescue` section like the ones above.

## Trying blocks

A function-level `rescue` covers the whole body. Sometimes you only want to protect a few lines. `trying do ... rescue ... end` is an expression: its value is either the block's last value or the value of the matching `rescue` arm. Same parser again; the interesting part is `main`:

```kex filename="trying.kex"
type DiceError = MissingD | BadNumber(String)

record Dice do
  count : Integer
  sides : Integer
end

parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let count = parseNumber(parts[0].or("")).try
  let sides = parseNumber(parts[1].or("")).try

  Ok(Dice { count: count, sides: sides })
end

main do
  ["2d6", "1d20", "d6", "3d8"].each do |t|
    let line = trying do
      let dice = parseDice(t).try
      "${t}: up to ${dice.count * dice.sides} points"
    rescue
      BadNumber(n) => "${t}: '${n}' is not a number"
      _            => "${t}: not dice at all"
    end
    IO.printLine(line)
  end

  let total = trying do
    let a = parseDice("2d6").try
    let b = parseDice("1d20").try
    a.count * a.sides + b.count * b.sides
  rescue
    _ => 0
  end
  IO.printLine("maximum of both: ${total}")
end
```

```output filename="OUTPUT"
2d6: up to 12 points
1d20: up to 20 points
d6: '' is not a number
3d8: up to 24 points
maximum of both: 32
```

`d6` failed because there is nothing in front of its `d`, so the empty string `''` is not a number. Every other dice text was parsed, and the failure of one didn't stop the loop.

The second `trying` shows the other big advantage: several `.try`s share one handler. If either roll failed to parse, `total` would simply be `0`.

`trying` blocks can also be nested; the innermost one which has a matching arm handles the failure.

> [!NOTE]
> Prefer arms such as `_ => 0` inside `trying`. A `trying` is not a block call, so a `return` in it leaves the enclosing *function*: unlike a block's own `rescue return 0`, a `rescue return 0` inside a `trying` would return `0` from the whole function, not from the `trying` expression.

### What `trying` doesn't catch

`trying` and `rescue` handle failures of `.try`, nothing else. A fault is still a fault: if `sidesOf("d7")` from the beginning of this chapter is called inside a `trying` block, the program still stops with `fatal: unknown die: d7`.

This is by design. A fault means the program is in a state its author didn't plan for, and catching it would only hide the bug. In [Erlang](https://en.wikipedia.org/wiki/Erlang_(programming_language)) tradition, such failures are left to crash the process, and a [supervisor](../processes/) can restart it in a clean state.

## Transforming without unwrapping

`.try` and `rescue` are great for sequences of steps. For a single value it is often shorter to transform the `Result` or `Optional` directly and unwrap it once at the end. In this table `f` is a function, usually written as a block, like `r.map { |x| x + 1 }`:

| Function | On success | On failure |
| --- | --- | --- |
| `r.map(f)` | Transforms the value, keeps it wrapped | Passes the failure on |
| `r.into(f)` | Runs another step that can fail itself | Passes the failure on |
| `r.mapError(f)` | Keeps the value | Transforms the error |
| `r.or(default)` | Unwraps the value | Returns `default` |
| `r.to(Optional)` | `Just(value)` | `None`, the error is dropped |
| `r.error` | `None` | `Just(error)` |
| `r.ok?`, `r.error?` | Checks which case you have | |

Most of these work on optionals too: `map`, `into` and `or`, with `set?` and `none?` as the checks.

```kex filename="transform.kex"
main do
  IO.printLine(Integer.parse("4").map { |n| n * 2 })
  IO.printLine(Integer.parse("-4").mapError(~message).into { |n| n > 0 then Ok(n) else Error("must be positive") })
  IO.printLine(Integer.parse("x").mapError(~message))
  IO.printLine(Integer.parse("x").or(0))
  IO.inspect(Integer.parse("x").to(Optional))
end
```

```output filename="OUTPUT"
8
Error("must be positive")
Error("expected a digit at 0")
0
None : Optional
```

`map` only runs its block on a success. `into` is for a block which can fail itself: with `map` we would get a `Result` wrapped inside another `Result`. The block has to fail with the same error type as the value it started from, so the second line turns the parse error into a `String` first. `~message` passes the `message` function of the parse error as the block (see [partial application](../functions/#currying-and-partial-application)).

> [!IMPORTANT]
> **The argument of `.or` is always evaluated**, even when the value is present, because it is an ordinary argument. `.or(0)` costs nothing, but don't put expensive or effectful calls there. Pass those as a block, which only runs when it is needed: `optional.or { slowDefault() }`. On a `Result` the block receives the error: `result.or { |e| ... }`.

## Designing error types

So far `DiceError` grew one constructor at a time. It is worth spending a little time on error types, because the caller has to live with them.

### Prefer sum types to strings

The easiest error type is a `String`:

```kex filename="stringly.kex"
parseNumber : String -> Integer or! String
let parseNumber(text) = Integer.parse(text).mapError { |_| "'${text}' is not a number" }

# parseNumber("six") => Error("'six' is not a number")
```

It reads nicely, but a caller who wants to react differently to different problems now has to compare text, and the first rephrasing of a message silently breaks that code. A [sum type](../types/#sum-types) like `DiceError` can be matched by `rescue` and `match` arms, the compiler checks the constructor names, and each constructor carries exactly the data needed to explain the problem.

> [!TIP]
> **Make error types sum types, not `String`s.** Name each constructor after what went wrong (`MissingD`, `TooManyDice(Integer)`), and keep the human-readable text for the edge of the program.

### Wrapping lower-level errors

When one parser uses another, its error type can wrap the other's errors instead of flattening them. Let's extend dice notation with a bonus: `2d6+3` means "roll two six-sided dice and add three". Bad dice and a bad bonus are different problems. The dice parser is unchanged; `ThrowError`, `Throw` and `parseThrow` are new:

```kex filename="throw.kex"
type DiceError = MissingD | BadNumber(String)

record Dice do
  count : Integer
  sides : Integer
end

parseNumber : String -> Integer or! DiceError
let parseNumber(text) = Integer.parse(text).mapError { |_| BadNumber(text) }

parseDice : String -> Dice or! DiceError
let parseDice(text) do
  let parts = text.split("d")
  return Error(MissingD) if parts.count != 2

  let count = parseNumber(parts[0].or("")).try
  let sides = parseNumber(parts[1].or("")).try

  Ok(Dice { count: count, sides: sides })
end

type ThrowError = BadDice(DiceError) | BadBonus(String)

record Throw do
  dice  : Dice
  bonus : Integer
end

parseThrow : String -> Throw or! ThrowError
let parseThrow(text) do
  let parts = text.split("+")
  let diceText = parts[0].or("")
  let bonusText = parts[1].or("0")

  let dice  = parseDice(diceText).mapError { |e| BadDice(e) }.try
  let bonus = Integer.parse(bonusText).mapError { |_| BadBonus(bonusText) }.try

  Ok(Throw { dice: dice, bonus: bonus })
end

main do
  IO.printLine(parseThrow("2d6+3"))
  IO.printLine(parseThrow("1d20"))
  IO.printLine(parseThrow("2x6+3"))
  IO.printLine(parseThrow("2d6+lots"))
end
```

```output filename="OUTPUT"
Throw { dice: Dice { count: 2, sides: 6 }, bonus: 3 }
Throw { dice: Dice { count: 1, sides: 20 }, bonus: 0 }
Error(BadDice(MissingD))
Error(BadBonus("lots"))
```

`mapError` lifts each lower-level error into a `ThrowError` right before `.try`, so the `.try` always passes on the function's own error type. A caller can handle `BadBonus` by itself, or look inside `BadDice(MissingD)` when the details matter.

### Errors with messages

Sooner or later an error has to be shown to a person. The standard library's `Errorable` trait describes error values which can explain themselves:

```kex filename="stdlib"
# In the module Errorable:
trait Errorable do
  message :> String
end
```

Implementing it for `DiceError` puts all the wording in one place, and lets a generic handler report any `Errorable` value (traits are explained in the [Traits chapter](../traits/)). The trait isn't in the prelude, so the file starts by bringing it in:

```kex filename="messages.kex"
using Errorable

type DiceError = MissingD | BadNumber(String) | TooManyDice(Integer)

make DiceError, implement: Errorable do
  let message(@MissingD)       -> String = "expected something like 2d6"
  let message(@BadNumber(t))   -> String = "'${t}' is not a number"
  let message(@TooManyDice(n)) -> String = "${n} dice are too many"
end

foul report(e: Errorable) -> Void = IO.printLine("error: ${e.message}")

main do
  report(MissingD)
  report(BadNumber("six"))
  report(TooManyDice(500))
end
```

```output filename="OUTPUT"
error: expected something like 2d6
error: 'six' is not a number
error: 500 dice are too many
```

Every error type in the standard library implements `Errorable` too, so the same `report` works for a `FS.FileError` or the error of `Integer.parse`. You only need the `using` to *name* the trait. Calling `e.message` on a known error type works without it.

Code that decides what to *do* should still match on the constructors; the message is only for reading.

## Choosing the right tool

These are the spellings this chapter used:

| Spelling | Meaning |
| --- | --- |
| `T?` | `Optional<T>`: either `Just(value)` or `None` |
| `T or! E` | `Result<T, E>`: either `Ok(value)` or `Error(reason)` |
| `x.try` | Unwraps a `Just` or `Ok`, otherwise passes the failure on |
| `rescue` | Handles the failures of a whole function body |
| `trying do ... rescue ... end` | An expression that handles the failures of its block |
| `die("message")` | Stops the program (a fault, not an error value) |

And this is when to reach for which:

| Situation | Use |
| --- | --- |
| A value may be missing, and the reason is obvious | `T?` |
| An operation can fail in more than one way, or the caller needs to know why | `T or! E` with a sum type for the error |
| Several steps can fail, and any failure should stop the rest | `.try` in a function returning `T or! E` |
| A failure has a sensible local fallback | `rescue` or `trying` |
| A bug: something that can't happen in a correct program | `die` |

Continue with [Blocks and small DSLs](../blocks/).
