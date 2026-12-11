---
id: "guide-0-4-0-rc-5-effects"
title: "Effects and local state"
description: "Pure functions, foul functions, local mutation, and capabilities you can replace with `with`."
path: "/guide/0.4.0-rc.5/effects/"
draft: false
template: "page"
---
The [Functions chapter](../functions/#side-effects) introduced `foul`: the keyword which marks a function that does more than turn its inputs into a result. This chapter goes deeper. It shows where the line between pure and foul code runs, why local mutation doesn't cross it, and how capabilities let you swap an effect for a fake one without passing anything around.

## Pure by default

Every function defined with `let` is pure. The compiler checks this, so a `let` function can't print, read files, ask the clock or roll a die, and neither can anything it calls. Only `foul` functions and `main` can.

Our running example is a dice game: roll some dice, and you win if the total is at least ten. Rolling is an effect, because the answer is different every time. Deciding who won is not:

```kex filename="game.kex"
verdict : [Integer] -> String
let verdict(rolls) do
  let total = rolls.sum
  return "${rolls} = ${total}, you win!" if total >= 10
  "${rolls} = ${total}, try again"
end

foul rollDice(count: Integer, sides: Integer) -> [Integer] do
  (1..count).map { |_| Random.integer(1..sides) }
end

main do
  IO.printLine(verdict([6, 5]))
  IO.printLine(verdict([1, 2]))
  IO.printLine(verdict(rollDice(2, 6)))
end
```

```output filename="EXAMPLE OUTPUT"
[6, 5] = 11, you win!
[1, 2] = 3, try again
[4, 6] = 10, you win!
```

The last line depends on your luck. `Random` is not part of the prelude, but you can always call its functions by their full name, like `Random.integer`, without any `using` line. A `using Random` would let you write the bare `integer` instead (see the [Modules chapter](../modules/)).

`verdict` is pure, so it gives the same answer for the same rolls, forever. That makes it trivial to test, and safe to call from anywhere. `rollDice` is `foul` because `Random.integer` is.

Forgetting the `foul` is a compile error:

```kex filename="forgot_foul.kex"
let rollDice(count: Integer, sides: Integer) -> [Integer] do
  (1..count).map { |_| Random.integer(1..sides) }  # ERROR: cannot call foul function 'Random.integer' from pure context
end
```

So is sneaking an effect into a pure function, even a harmless-looking one:

```kex filename="chatty.kex"
let verdict(rolls: [Integer]) -> String do
  IO.printLine("rolled ${rolls}")  # ERROR: cannot call foul function 'IO.printLine' from pure context
  "${rolls} = ${rolls.sum}"
end
```

### What counts as an effect

A call is an effect when it can observe or change the world outside the function. In the standard library, these are `foul`:

| Area | Examples |
| --- | --- |
| Console | `IO.printLine`, `IO.printError`, `IO.readLine` |
| Files | `FS.File.read`, `FS.File.write`, `FS.Directory.create` |
| Environment | `ENV.get` |
| Time | `Time.now`, `Date.today`, `DateTime.now` |
| Randomness | `Random.integer`, `Random.shuffle` |
| Network | HTTP clients, sockets |
| Concurrency | `Task.start`, `Process.spawn`, sending messages |

Purity is decided per function, not per module. A module can mix pure helpers with foul functions, and a `let` function is pure wherever it appears. There is no `foul module` and no `foul` block: one look at a definition tells you whether it has effects.

`match` guards must be pure too, because a guard that rolls a die would make the choice of the arm unpredictable:

```kex filename="guard.kex"
main do
  let r = match 3 do
    x when Random.boolean => "lucky ${x}"  # ERROR: cannot call foul function 'Random.boolean' in a guard
    _                     => "unlucky"
  end
end
```

### The debugging exception

There is exactly one foul-looking call that pure code may make: `IO.inspect`. It prints a value together with its type, and the compiler pretends it isn't there:

```kex filename="inspect.kex"
let verdict(rolls: [Integer]) -> String do
  IO.inspect(rolls)  # allowed, even in a pure function
  "${rolls} = ${rolls.sum}"
end

main do
  IO.printLine(verdict([3, 4]))
end
```

```output filename="OUTPUT"
[3, 4] : [Integer]
[3, 4] = 7
```

`IO.inspect` writes to the standard error. It is a debugging aid, never a way to produce output, so don't put anything into it which has to run.

## Blocks inherit purity

Blocks are never marked `foul` themselves. Whether a block may have effects depends on the function it is written in:

```kex filename="block_purity.kex"
let doubled(rolls: [Integer]) -> [Integer] do
  rolls.map { |r| IO.printLine(r); r * 2 }  # ERROR: cannot call foul function 'IO.printLine' from pure context
end
```

The same block is fine inside a `foul` function or in `main`. Thanks to this, `map`, `each` and other [higher-order functions](../functions/#higher-order-functions) need only one version: there is no separate "effectful map", as in some other languages.

## Push effects to the edges

A good Kex program keeps a large pure core and a thin foul shell around it. The shell collects the input (rolls, files, the time), the core decides what to do with it, and the shell shows the result. Our game already looks like that: `verdict` is the core, `rollDice` and `main` are the shell.

Sometimes even the "random" part can be made pure. `Random.seeded` creates a generator from a seed. Each draw returns the value *and* the next generator, so nothing changes behind your back:

```kex filename="seeded.kex"
let twoRolls(seed: Integer) -> (Integer, Integer) do
  let generator = Random.seeded(seed)
  let (first, afterFirst) = generator.integer(1..6)
  let (second, _) = afterFirst.integer(1..6)
  (first, second)
end

main do
  IO.printLine(twoRolls(42))
  IO.printLine(twoRolls(42))
  IO.printLine(twoRolls(7))
end
```

```output filename="OUTPUT"
(2, 2)
(2, 2)
(4, 1)
```

`twoRolls` is a plain `let`: the same seed always gives the same two rolls. This is how simulations and replays stay reproducible.

> [!TIP]
> **Keep `foul` functions short and push decisions into pure ones.** A pure function can be tested with a single `assert`, reused anywhere and run concurrently without surprises. The less code is foul, the less code can surprise you.

## Local state stays local

A pure function may still use `var`. Reassigning a local binding is invisible from the outside, so the function remains pure:

```kex filename="local_state.kex"
let countSixes(rolls: [Integer]) -> Integer do
  var sixes = 0
  rolls.each do |r|
    sixes += 1 if r == 6
  end
  sixes
end

main do
  IO.printLine(countSixes([6, 2, 6, 6, 1]))
end
```

```output filename="OUTPUT"
3
```

`sixes` lives and dies within one call of `countSixes`. The block passed directly to `each` may update it, as the [Blocks chapter](../blocks/#updating-variables-from-a-block) explains. The caller only sees the result, and it is always `3` for those rolls.

### Bang functions rebind, they don't share

Functions called with `!`, like `push!` and `sort!`, look like they change a value in place. What they really do is rebind the `var` to the result of the call: `rolls.push!(5)` is short for `rolls = rolls.push(5)`. Other bindings, which got the old value, are not affected:

```kex filename="bang.kex"
main do
  var rolls = [3, 6]
  let before = rolls

  rolls.push!(5)
  rolls.sort!

  IO.printLine(rolls)
  IO.printLine(before)
end
```

```output filename="OUTPUT"
[3, 5, 6]
[3, 6]
```

Since `!` rebinds, it only works on a `var`:

```kex filename="bang_let.kex"
main do
  let rolls = [3, 6]
  rolls.push!(5)  # ERROR: cannot use '!' on immutable binding: rolls
end
```

### Blocks capture values

A block stored in a binding remembers the *value* of each variable at the moment the block was created, not the variable itself:

```kex filename="capture.kex"
main do
  var luckyNumber = 7
  let remembered = { luckyNumber }
  luckyNumber = 13

  IO.printLine(remembered())
end
```

```output filename="OUTPUT"
7
```

Only a block passed directly to a call can update the variables around it, and only while that call runs. A stored block can't share a mutable variable with the rest of the program, and there are no global variables either: `var` only exists inside functions and blocks. When several parts of a program really need to share changing state, that state gets its own process, see [Processes and tasks](../processes/).

## Capabilities

Back to the game. `rollDice` is honest, but testing it is a pain: how do you check the "you win!" branch when every run rolls something different? You could pass a "roller" parameter to every function between `main` and `Random.integer`, but that clutters every signature on the way just for the sake of tests.

Kex solves this with capabilities. A capability is a module whose implementation can be replaced for a region of code. You declare it like a module, with `capability` instead of `module`. Its members are `foul`, and their bodies are the real implementation:

```kex filename="luck.kex"
capability Luck do
  foul roll(sides: Integer) -> Integer = Random.integer(1..sides)
end
```

A replacement is an ordinary record, which implements the capability in a `make` block (more on `make` in [Records](../records/), and on `implement:` in [Traits](../traits/)). Here is a loaded die which always lands on the same face:

```kex filename="luck.kex"
record LoadedDie do
  face : Integer
end

make LoadedDie, implement: Luck do
  foul roll(sides: Integer) -> Integer = @face
end
```

`with` swaps the implementation for the duration of a block:

```kex filename="luck.kex"
capability Luck do
  foul roll(sides: Integer) -> Integer = Random.integer(1..sides)
end

record LoadedDie do
  face : Integer
end

make LoadedDie, implement: Luck do
  foul roll(sides: Integer) -> Integer = @face
end

verdict : [Integer] -> String
let verdict(rolls) do
  let total = rolls.sum
  return "${rolls} = ${total}, you win!" if total >= 10
  "${rolls} = ${total}, try again"
end

foul rollDice(count: Integer, sides: Integer) -> [Integer] do
  (1..count).map { |_| Luck.roll(sides) }
end

foul play(count: Integer, sides: Integer) -> Void = IO.printLine(verdict(rollDice(count, sides)))

main do
  with Luck = LoadedDie { face: 6 } do
    play(2, 6)

    with Luck = LoadedDie { face: 1 } do
      play(2, 6)
    end

    play(3, 6)
  end

  IO.printLine(Luck.roll(6) <= 6)
end
```

```output filename="OUTPUT"
[6, 6] = 12, you win!
[1, 1] = 2, try again
[6, 6, 6] = 18, you win!
true
```

A few things to notice:

- `play` and `rollDice` don't know anything about loaded dice. They call `Luck.roll` exactly as they would in production, and the replacement still reaches them, however deep the call is.
- Replacements nest. The innermost `with` wins, and leaving it restores the outer one: the third game is played with sixes again.
- A replacement can't outlive its block, not even when an error escapes from it. After the outer `with`, `Luck.roll` is real again, so the last line rolls a real die. (Its value is random, so we only print that it's a valid face.)

This is [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) without the ceremony: no parameters, no containers, no global "test mode" flag.

> [!NOTE]
> Under the hood every `foul` function carries one hidden context value, which holds the active replacements. Pure functions can't call capabilities anyway, so they don't need it.

### The rules of replacement

The compiler keeps replacements honest. A stand-in must implement **every** member of the capability, because the members are its interface. A fake that forgot one would quietly let that call through to the real thing. And only a capability can be replaced, so a typo is an error instead of a silent no-op:

```kex filename="rules.kex"
capability Luck do
  foul roll(sides: Integer) -> Integer = Random.integer(1..sides)
  foul flip -> Bool = Random.boolean
end

record LoadedDie do
  face : Integer
end

make LoadedDie, implement: Luck do  # ERROR: make LoadedDie, implement: Luck. Missing required function 'flip'
  foul roll(sides: Integer) -> Integer = @face
end

module Dicey do
  foul roll(sides: Integer) -> Integer = 4
end

main do
  with Dicey = LoadedDie { face: 6 } do  # ERROR: 'Dicey' is not a capability, so it cannot be replaced by 'with'. Declare it as `capability Dicey do ... end`
    IO.printLine(Luck.roll(6))
  end
end
```

### Where a replacement reaches

A replacement is lexical: it belongs to the code written inside the `with`, and to everything that code calls. Two cases are worth knowing:

- **A block keeps the replacements of the place where it was written**, not where it is called. A block created inside a `with` still sees the loaded die after the region ended. A block created outside doesn't see it, even when it is called inside.
- **Processes take a snapshot when they start.** A task started inside a `with` inherits its replacements. A task that was already running is not affected by a `with` in another process.

```kex filename="reach.kex"
capability Luck do
  foul roll(sides: Integer) -> Integer = 4  # chosen by fair dice roll
end

record LoadedDie do
  face : Integer
end

make LoadedDie, implement: Luck do
  foul roll(sides: Integer) -> Integer = @face
end

foul rollTwice -> Integer = Luck.roll(6) + Luck.roll(6)

main do
  let later = with Luck = LoadedDie { face: 6 } do
    { Luck.roll(6) }
  end
  IO.printLine(later())

  let wrapped = { rollTwice }
  with Luck = LoadedDie { face: 1 } do
    IO.printLine(wrapped())
    IO.printLine(rollTwice)
  end

  let outside = Task.start do
    Task.sleep(50.millisecond)
    Luck.roll(6)
  end
  with Luck = LoadedDie { face: 3 } do
    let inside = Task.start { Luck.roll(6) }
    IO.printLine("task started inside: ${inside.await}")
    IO.printLine("task started outside: ${outside.await}")
  end
end
```

```output filename="OUTPUT"
6
8
2
task started inside: 3
task started outside: 4
```

To keep the output predictable, this `Luck` is the famous [random number generator](https://xkcd.com/221/) which always returns 4.

- `later` was written inside the first `with`, so it rolls a six even though it is called after the region ended.
- `wrapped` was written outside, so inside the second `with` it still rolls two real fours: `8`. The direct call to `rollTwice` inside the region gets the replacement: `1 + 1 = 2`.
- The task started inside the third `with` rolls `3`. The one started before it keeps the real `4`, even though we waited for it inside the region.

This makes `with` safe to use in concurrent code: one process can never change what another process's code means.

### Capabilities in the standard library

The standard library uses the same mechanism for its own effects. `FS.File`, `ENV`, `IO` and `Time.Clock` are capabilities, so you can replace them exactly like `Luck`. The clock has a single member:

```kex filename="stdlib"
# In the standard library:
capability Time.Clock do
  foul now -> DateTime
end
```

Every reading of the time (`Time.now`, `Date.today`, `DateTime.now`) goes through `Time.Clock.now`, so replacing it changes the whole calendar. This makes the question "is it game night?" testable on any day of the week:

```kex filename="game_night.kex"
record FixedTime do
  at : DateTime.DateTime
end

make FixedTime, implement: Time.Clock do
  foul now -> DateTime.DateTime = @at
end

foul tonight -> String do
  let day = Date.today.weekday
  day == Date.Weekday.Friday then "game night!" else "${day}, no games today"
end

main do
  with Time.Clock = FixedTime { at: DateTime.parse("2026-11-27T19:00:00Z").try } do
    IO.printLine(tonight)
  end

  with Time.Clock = FixedTime { at: DateTime.parse("2026-11-30T19:00:00Z").try } do
    IO.printLine(tonight)
  end
end
```

```output filename="OUTPUT"
game night!
Monday, no games today
```

The type of an instant is spelled `DateTime.DateTime` here, since the type lives in the `DateTime` module. A `using DateTime` at the top would let you write just `DateTime`, as the [Time chapter](../time/#reading-the-clock) explains for `Date`. The same goes for the weekdays: without a `using`, Friday is `Date.Weekday.Friday`.

You rarely have to write these stand-ins yourself. The `Mock` module has ready-made ones: `Mock.Clock`, `Mock.Files`, `Mock.Env` and others. They are meant for tests, so they only work in spec files, in the REPL, or when the program is run with `--allow-mocks`. Anywhere else the program stops:

```output filename="OUTPUT"
Error: Mock.Clock is test-only — Mock.* runs in spec files (*.spec.kex), the REPL, or with --allow-mocks
```

The [Testing chapter](../testing/) shows them in action.

> [!IMPORTANT]
> **A replacement doesn't make code pure.** Code which calls `Luck.roll` is still `foul`, with or without a loaded die. Capabilities change *which* implementation runs, not the rules about where effects are allowed.

Continue with [Modules](../modules/).
