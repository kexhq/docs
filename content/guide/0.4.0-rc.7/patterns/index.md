---
id: "guide-0-4-0-rc-7-patterns"
title: "Pattern matching"
description: "Match literals, constructors, tuples, lists, strings and records, add guards, and let the compiler check that every case is handled."
path: "/guide/0.4.0-rc.7/patterns/"
draft: false
template: "page"
---
The [Types chapter](../types/) used patterns to read data back out of constructors, and [Optional](../types/optional/) showed `if let`. Patterns are much more than that. They describe the *shape* of a value, and Kex lets you use them wherever a value gets taken apart: in `match`, in function clauses, in `let`, in `if let`, and in block parameters.

In this chapter we'll go through every kind of pattern while building a tiny text adventure. By the end it will understand commands like `go north` and `take brass key`, walk between rooms and fill your bag. There is an old map in the cellar, too, in case you get lost.

## Matching literals

The [Syntax chapter](../syntax/) introduced `match` with numbers. Strings work exactly the same way, which is all we need to answer the first few commands of our game:

```kex filename="respond.kex"
let respond(command: String) -> String do
  match command do
    "look"      => "You are in a dusty hall. Stairs lead north."
    "inventory" => "You carry nothing but hope."
    "quit"      => "Bye!"
    _           => "I don't understand that."
  end
end

main do
  IO.printLine(respond("look"))
  IO.printLine(respond("inventory"))
  IO.printLine(respond("dance"))
end
```

```output filename="OUTPUT"
You are in a dusty hall. Stairs lead north.
You carry nothing but hope.
I don't understand that.
```

`match` compares the value against each arm from top to bottom and evaluates the first one that fits. The arms are written `pattern => result`. The `_` at the end matches anything, so every other command ends up there.

Any literal can be a pattern:

| Pattern | Matches |
| --- | --- |
| `42`, `-1`, `0x2A` | An equal number. `1` also matches `1.0`, since literal patterns follow `==` |
| `"look"` | An equal string |
| `'n'` | An equal character |
| `:north` | An equal atom |
| `true`, `false` | A boolean |

> [!NOTE]
> Arms use `=>`, while `->` belongs to types: `Integer -> String`, or a function's return type. Mixing them up is a syntax error:
>
> ```kex
> match command do
>   "look" -> "A dusty hall."  # ERROR: Expected '=>' in match clause, got ->
> end
> ```

### Several values in one arm

Players are lazy typists, so `l` should work as well as `look`. As in the [Syntax chapter](../syntax/#matching), commas let one arm match any of several values:

```kex filename="shortcuts.kex"
let respond(command: String) -> String do
  match command do
    "look", "l"             => "You are in a dusty hall."
    "inventory", "inv", "i" => "You carry nothing but hope."
    "quit", "exit"          => "Bye!"
    other                   => "I don't know how to ${other}."
  end
end

main do
  IO.printLine(respond("l"))
  IO.printLine(respond("inv"))
  IO.printLine(respond("exit"))
  IO.printLine(respond("dance"))
end
```

```output filename="OUTPUT"
You are in a dusty hall.
You carry nothing but hope.
Bye!
I don't know how to dance.
```

### Binding names

The last arm above isn't `_` anymore. A plain name in a pattern matches anything, just like `_`, but it also binds the matched value, so the arm can use it. `other` is `"dance"` in the last call.

This has a surprising consequence. A lowercase name in a pattern **always** creates a new binding. It never compares against a binding that already exists:

```kex filename="guess.kex"
let check(guess: Integer) -> String do
  let secret = 7
  match guess do
    secret => "You got it!"  # matches every guess, binding it as `secret`
    _      => "Nope."
  end
end

main do
  IO.printLine(check(7))
  IO.printLine(check(3))
end
```

```output filename="OUTPUT"
You got it!
You got it!
```

The `secret` inside the pattern is a brand-new name that shadows the outer one and matches any number, so the game becomes rather easy. The compiler doesn't warn about the unreachable `_` either.

If the value to compare with is a constant, declare it outside the function and write its name in capitals. A constant's name in a pattern matches the constant's value:

```kex filename="guess_constant.kex"
let SECRET = 7

let check(guess: Integer) -> String do
  match guess do
    SECRET => "You got it!"
    _      => "Nope."
  end
end

main do
  IO.printLine(check(7))
  IO.printLine(check(3))
end
```

```output filename="OUTPUT"
You got it!
Nope.
```

For any other existing value, use a guard.

## Guards

A guard is a condition written after the pattern with `when`. The arm is only chosen if both the pattern matches and the guard is `true`:

```kex filename="guess.kex"
let check(guess: Integer) -> String do
  let secret = 7
  match guess do
    n when n == secret => "You got it!"
    n when n > secret  => "Too high."
    _                  => "Too low."
  end
end

main do
  IO.printLine(check(7))
  IO.printLine(check(9))
  IO.printLine(check(3))
end
```

```output filename="OUTPUT"
You got it!
Too high.
Too low.
```

Guards are ordinary expressions, so they can call any pure function. Here they check the player's health:

```kex filename="health.kex"
let health(hp: Integer) -> String do
  match hp do
    0                   => "You are dead."
    n when n < 0        => "You are very dead."
    n when n.in?(1..30) => "You are badly hurt (${n} HP)."
    100                 => "You feel great."
    _                   => "You feel fine."
  end
end

main do
  [0, -5, 12, 100, 64].each { |hp| IO.printLine(health(hp)) }
end
```

```output filename="OUTPUT"
You are dead.
You are very dead.
You are badly hurt (12 HP).
You feel great.
You feel fine.
```

When the shape doesn't matter, only the condition, an arm can be a bare `when`:

```kex filename="weather.kex"
let weather(temperature: Integer) -> String do
  match temperature do
    when temperature < 0  => "The lake is frozen."
    when temperature < 20 => "A chilly wind blows."
    _                     => "The sun is shining."
  end
end

main do
  IO.printLine(weather(-3))
  IO.printLine(weather(12))
  IO.printLine(weather(31))
end
```

```output filename="OUTPUT"
The lake is frozen.
A chilly wind blows.
The sun is shining.
```

Since arms are tried in order, put the more specific ones first. Swap the first two arms of `weather` and the lake never freezes again, because `-3 < 20` already holds.

> [!TIP]
> **Don't `match` on `true` and `false`.** If every arm is a bare `when`, an [`if ... elif ... else`](../syntax/) says the same thing with less noise. Reach for `match` when the shape of the value matters.

## Every case must be covered

`match` is an expression, so it has to produce a value whatever comes in. The compiler checks this before the program runs. Without the final `_`, the `health` function would have no result for `55`, so this version won't compile:

```kex filename="health.kex"
let health(hp: Integer) -> String do
  match hp do  # ERROR: non-exhaustive match: missing case(s) _
    0   => "You are dead."
    100 => "You feel great."
  end
end
```

For a sum type the compiler knows every constructor, so it can tell you exactly which ones you've forgotten. Let's give our commands a proper type and forget one of them:

```kex filename="commands.kex"
type Direction = North | South | East | West
type Command = Go(Direction) | Take(String) | Look | Quit

let respond(command: Command) -> String do
  match command do  # ERROR: non-exhaustive match on Command: missing case(s) Quit
    Go(direction) => "You walk ${direction}."
    Take(item)    => "You pick up the ${item}."
    Look          => "A dusty hall."
  end
end
```

The opposite mistake is caught as well: an arm that could never match, like `"look"` in a `match` on an `Integer`, is an error too (``the pattern `"look"` never matches a value of type Integer``).

The check for missing cases is one of the most useful ones in the language. When you add a new constructor to a type later, every `match` that doesn't handle it becomes a compile error, so the compiler finds every place you have to update for you.

> [!TIP]
> **Avoid `_` on your own sum types.** A catch-all arm also catches the constructors you add next year, and then the compiler can't remind you about them. List the constructors instead, and keep `_` for values that really have endless possibilities, like numbers and strings.

## Taking data apart

### Constructors

A constructor pattern matches one alternative of a sum type and binds the data inside it. Patterns nest as deep as the data does, so `Just(Go(North))` matches an optional command that is a `Go` whose direction is `North`:

```kex filename="respond.kex"
type Direction = North | South | East | West
type Command = Go(Direction) | Take(String) | Look | Quit

let respond(command: Command?) -> String do
  match command do
    Just(Go(North))  => "You climb the creaky stairs."
    Just(Go(other))  => "You can't go ${other} from here."
    Just(Take(item)) => "You pick up the ${item}."
    Just(Look)       => "A dusty hall. Stairs lead north."
    Just(Quit)       => "Bye!"
    None             => "I don't understand that."
  end
end

main do
  IO.printLine(respond(Just(Go(North))))
  IO.printLine(respond(Just(Go(West))))
  IO.printLine(respond(Just(Take("lamp"))))
  IO.printLine(respond(None))
end
```

```output filename="OUTPUT"
You climb the creaky stairs.
You can't go West from here.
You pick up the lamp.
I don't understand that.
```

`Just(Go(North))` comes before `Just(Go(other))`, so going north gets its own message and every other direction falls through to the second arm with `other` bound to it.

The same works for `Result`. `Ok(Just(x))` matches a successful result holding a value, and `Error(_)` any failure.

### Tuples

Sometimes a decision depends on two values at once. Put them in a tuple and match on that. Here is the map of our world: which room you get to from which room, going which way:

```kex filename="world.kex"
type Direction = North | South | East | West

let move(room: String, direction: Direction) -> String? do
  match (room, direction) do
    ("hall", North)    => Just("kitchen")
    ("kitchen", South) => Just("hall")
    ("kitchen", East)  => Just("cellar")
    ("cellar", West)   => Just("kitchen")
    _                  => None
  end
end

main do
  IO.printLine(move("hall", North).or("nowhere"))
  IO.printLine(move("kitchen", East).or("nowhere"))
  IO.printLine(move("hall", West).or("nowhere"))
end
```

```output filename="OUTPUT"
kitchen
cellar
nowhere
```

Each element of a tuple pattern is a pattern of its own, so `("hall", North)` checks the room and the direction in one go.

> [!NOTE]
> A name can appear only once in a pattern. `(x, x)` doesn't mean "both elements are equal", it's an error: `cannot redeclare immutable binding: x`. Write `(x, y) when x == y` instead.

### Lists

List patterns match on how many elements a list has, and what they are:

- `[]` matches an empty list.
- `[x]` matches a list with exactly one element.
- `[x, y]` matches exactly two elements.
- `[first | rest]` matches at least one element. `rest` is the list of the remaining ones, possibly empty.
- `[a, b | rest]` matches at least two elements.

Splitting what the player typed into words gives a list of strings, which is exactly what our parser needs:

```kex filename="parse.kex"
type Direction = North | South | East | West
type Command = Go(Direction) | Take(String) | Look | Quit

directionOf : String -> Direction?
let directionOf("north") = Just(North)
let directionOf("south") = Just(South)
let directionOf("east")  = Just(East)
let directionOf("west")  = Just(West)
let directionOf(_)       = None

let parse(input: String) -> Command? do
  match input.split(" ") do
    ["look"]         => Just(Look)
    ["quit"]         => Just(Quit)
    ["take"]         => None
    ["take" | words] => Just(Take(words.join(" ")))
    ["go", word]     => directionOf(word).map { |d| Go(d) }
    _                => None
  end
end

main do
  IO.inspect(parse("look"))
  IO.inspect(parse("go north"))
  IO.inspect(parse("take brass key"))
  IO.inspect(parse("take"))
  IO.inspect(parse("go up"))
end
```

```output filename="OUTPUT"
Just(Look) : Optional<Command>
Just(Go(North)) : Optional<Command>
Just(Take("brass key")) : Optional<Command>
None : Optional
None : Optional
```

`["look"]` matches only a single word, so `look around` falls through to `_`. The bare `["take"]` arm comes before `["take" | words]`, so by the time the second one matches, `words` can't be empty.

### Strings as lists

That `directionOf` is a bit strict: nobody wants to type `north` in full. A string can be matched with list patterns too. The elements are its characters, and the rest is the remaining `String`:

```kex filename="directions.kex"
type Direction = North | South | East | West

directionOf : String -> Direction?
let directionOf(['n' | _]) = Just(North)
let directionOf(['s' | _]) = Just(South)
let directionOf(['e' | _]) = Just(East)
let directionOf(['w' | _]) = Just(West)
let directionOf(_)         = None

main do
  IO.inspect(directionOf("n"))
  IO.inspect(directionOf("north"))
  IO.inspect(directionOf("up"))
end
```

```output filename="OUTPUT"
Just(North) : Optional<Direction>
Just(North) : Optional<Direction>
None : Optional
```

Now `n`, `north` and even `nowhere` all lead north. Close enough for a game. String literals and list patterns can be mixed freely: `""` matches the empty string, and `[c | "!"]` matches a single character followed by an exclamation mark.

### Records

A record pattern names the record type, then lists the fields it cares about between `{` and `}`. Each field can be matched against another pattern (`room: "cellar"`, `bag: []`), and a field name on its own binds the field's value under the same name:

```kex filename="status.kex"
record Player do
  name : String
  room : String
  hp   : Integer  = 100
  bag  : [String] = []
end

let status(player: Player) -> String do
  match player do
    Player { hp: 0 }                => "${player.name} has fallen."
    Player { room: "cellar", name } => "${name} stumbles around in the dark."
    Player { name, bag: [] }        => "${name} carries nothing."
    Player { name, bag }            => "${name} carries: ${bag.join(", ")}."
  end
end

main do
  let ada = Player { name: "Ada", room: "hall", bag: ["lamp", "brass key"] }
  let bob = Player { name: "Bob", room: "kitchen" }
  let eve = Player { name: "Eve", room: "cellar" }
  let zed = Player { name: "Zed", room: "hall", hp: 0 }

  [ada, bob, eve, zed].each { |p| IO.printLine(status(p)) }
end
```

```output filename="OUTPUT"
Ada carries: lamp, brass key.
Bob carries nothing.
Eve stumbles around in the dark.
Zed has fallen.
```

Fields you don't mention are ignored, so `Player { hp: 0 }` matches any fallen player, whatever their name, room or bag.

The record's name in front of the braces is part of the pattern. `Player { name }` only matches a `Player`, even if another record type also has a `name` field. When the type is already known, as in a `let`, you can leave the name out. To bind a field under a different name, write `field: newName`:

```kex filename="destructure.kex"
record Player do
  name : String
  room : String
  hp   : Integer = 100
end

main do
  let ada = Player { name: "Ada", room: "hall" }

  let { name, room } = ada
  IO.printLine("${name} is in the ${room}.")

  let { name: who, hp: health } = ada
  IO.printLine("${who} has ${health} HP.")
end
```

```output filename="OUTPUT"
Ada is in the hall.
Ada has 100 HP.
```

[Records](../records/) covers records themselves in detail.

### Maps

A map pattern takes values out by key:

```kex filename="stats.kex"
main do
  let stats = { "hp": 80, "gold": 12 }
  let { "hp": hp, "gold": gold } = stats

  IO.printLine("${hp} HP, ${gold} gold")
end
```

```output filename="OUTPUT"
80 HP, 12 gold
```

The compiler can't know which keys a map will have at runtime, so a missing key only shows up when the program runs: `let { "mana": mana } = stats` stops with `runtime error: pattern mismatch`. When a key might be missing, use `stats.get("mana")`, which returns an [optional](../types/optional/).

### Ranges

When the matched value is a number, a range pattern checks whether the number is inside the range. That makes the `health` function from the [Guards](#guards) section shorter:

```kex filename="health_ranges.kex"
let health(hp: Integer) -> String do
  match hp do
    _..0  => "You are dead."
    1..30 => "You are badly hurt (${hp} HP)."
    _     => "You feel fine."
  end
end

main do
  [-5, 0, 30, 64].each { |hp| IO.printLine(health(hp)) }
end
```

```output filename="OUTPUT"
You are dead.
You are dead.
You are badly hurt (30 HP).
You feel fine.
```

Both ends belong to the range, and `_` leaves an end open, so `_..0` is "zero or less". The ends have to be literals; for anything calculated, use a guard such as `n when n.in?(low..high)`. Characters work too: `'a'..'z'` matches a lowercase letter. The compiler doesn't add ranges up, so finish with a catch-all arm even if yours cover every number.

When the matched value is itself a `Range`, the same pattern takes it apart into its two ends instead:

```kex filename="dice.kex"
let describeRange(r: Range<Integer>) -> String do
  match r do
    (1..6)      => "a standard dice roll"
    (low..high) => "anything from ${low} to ${high}"
  end
end

main do
  IO.printLine(describeRange(1..6))
  IO.printLine(describeRange(2..12))
end
```

```output filename="OUTPUT"
a standard dice roll
anything from 2 to 12
```

Here `(1..6)` only matches the range `1..6` itself, not a smaller range inside it, and `low` and `high` are bound to the ends of any other range.

### Type patterns

`Any` is the type every value has, so a value of type `Any` can be anything at all, and the compiler knows nothing more about it. A type pattern, written `name : Type`, checks which type the value actually has. Inside the arm, the name has that type:

```kex filename="kinds.kex"
let kind(value: Any) -> String = match value do
  s : String  => "the text '${s.upperCase}'"
  n : Integer => "the number ${n + 1}"
  _           => "something else"
end

main do
  IO.printLine(kind("lamp"))
  IO.printLine(kind(41))
  IO.printLine(kind(2.5))
end
```

```output filename="OUTPUT"
the text 'LAMP'
the number 42
something else
```

You won't need this often, since most values in Kex have a more precise type than `Any`.

## More about `match`

### Multi-line arms

An arm whose result needs more than one line can use a `do ... end` block. The value of the block's last expression is the arm's result:

```kex filename="look.kex"
let respond(command: String) -> String do
  match command do
    "look" => do
      let exits = ["north", "east"]
      "A dusty hall. Exits: ${exits.join(", ")}."
    end
    _ => "I don't understand that."
  end
end

main do
  IO.printLine(respond("look"))
end
```

```output filename="OUTPUT"
A dusty hall. Exits: north, east.
```

### Naming the matched value

`match` can also give a name to the whole value it matches, written like a block parameter after `do`. That's handy when an arm wants to return the value untouched. Say the player types how many coins to drop. `Integer.parse` returns a [`Result`](../types/result/), and only negative amounts need fixing:

```kex filename="coins.kex"
let coins(input: String) -> Integer or! NumberParseError do
  match Integer.parse(input) do |parsed|
    Ok(n) when n < 0 => Ok(0)
    _                => parsed
  end
end

main do
  IO.printLine(coins("12"))
  IO.printLine(coins("-5"))
  IO.printLine(coins("lots").ok?)
end
```

```output filename="OUTPUT"
12
0
false
```

Negative amounts are corrected to zero, so nobody drops `-5` coins and ends up richer. Everything else, including parse errors, is passed on as it was.

## Patterns in function clauses

The [Functions chapter](../functions/) showed that a function can be split into clauses with a pattern in place of each parameter. `directionOf` above is one. Every pattern from this chapter works there, and the clauses are tried from top to bottom, just like `match` arms:

```kex filename="items.kex"
itemIn : String -> String?
let itemIn("kitchen") = Just("lamp")
let itemIn("cellar")  = Just("old map")
let itemIn(_)         = None

swap : (String, Integer) -> (Integer, String)
let swap((name, count)) = (count, name)

main do
  IO.printLine(itemIn("cellar").or("nothing"))
  IO.printLine(itemIn("hall").or("nothing"))
  IO.printLine(swap(("lamp", 1)))
end
```

```output filename="OUTPUT"
old map
nothing
(1, "lamp")
```

`swap` takes one tuple and takes it apart right in its parameter list. Note the double parentheses: `swap(name, count)` would be a function of two parameters.

Function clauses can't have guards. This example won't compile:

```kex filename="clause_guard.kex"
health : Integer -> String
let health(n) when n < 0 = "You are very dead."  # ERROR: a function clause cannot have a `when`
let health(_) = "You feel fine."                 #        guard: match on the parameter in the body instead
```

Use a `match` with guards in the function's body instead, as `health` did earlier.

> [!NOTE]
> The clauses of a function have to cover every case, just like the arms of a `match`. Forget `Square` in an `area` function and you get ``non-exhaustive clauses of `area`: missing case(s) Square of Shape``. Numbers and strings have endless possibilities, so clauses on those need a catch-all at the end. Without the last clause of `itemIn`, the error is ``non-exhaustive clauses of `itemIn`: no clause takes itemIn(_)``.

## Patterns in `let`

You've used patterns in `let` since the [Compound values](../overview/compound-types/) chapter: `let (city, lat, lon) = location`. Every pattern from this chapter works there, but there is no other arm to fall back to. If the value doesn't fit, the program stops:

```kex filename="lantern.kex"
main do
  let (_, second) = ("lamp", "rope")
  IO.printLine(second)

  let Just(item) = [].first  # compiles, but fails at runtime
  IO.printLine(item)
end
```

The program prints `rope`, then stops at the second `let` with `runtime error: pattern mismatch — got None`, because the empty list has no first element. The compiler accepts the program, since `Just(item)` is a perfectly valid pattern for an optional. It just can't know that this particular optional will be `None`.

Tuples and records always have the same shape, so their patterns are safe in a `let`. For lists, optionals and other sum types, use `match` or `if let`, which handle the case where the value doesn't fit.

## Patterns in `if let`

`if let` runs its body only when the pattern matches, and an optional `else` handles everything else. The bindings exist only inside the body:

```kex filename="dark.kex"
main do
  let bag = ["lamp", "brass key"]

  if let Just(item) = bag.first
    if item == "lamp"
      IO.printLine("The lamp lights up the room.")
    end
  else
    IO.printLine("It is pitch dark.")
  end
end
```

```output filename="OUTPUT"
The lamp lights up the room.
```

You might be tempted to write the two conditions in one line. That doesn't work, because the `&&` becomes part of the matched value:

```kex filename="dark.kex"
if let Just(item) = bag.first && item == "lamp"
  IO.printLine("The lamp lights up the room.")
end
# ERROR: undefined name: `item`
# ERROR: `Just` is a constructor of `Optional`, but the value being matched
#        has type `Bool`. This pattern can never match
```

Nest the condition as above, or use a `match` arm with a guard: `Just(item) when item == "lamp" => ...`.

There is also no `while let`. To keep taking a list apart in a loop, combine `loop` with `match` and `break`:

```kex filename="queue.kex"
main do
  var queue = ["look", "go north", "quit"]

  loop do
    match queue do
      [] => break
      [command | rest] => do
        IO.printLine("> ${command}")
        queue = rest
      end
    end
  end
end
```

```output filename="OUTPUT"
> look
> go north
> quit
```

Most of the time `queue.each { |command| ... }` is simpler, though. Keep the loop for when you need to decide how much of the list to consume at each step.

## Patterns in blocks

Block parameters take tuples apart automatically. Iterating a list of pairs, or a map, gives you the parts as separate names:

```kex filename="loot.kex"
main do
  let loot = [("lamp", 1), ("coin", 12)]
  loot.each { |item, count| IO.printLine("${count} × ${item}") }

  let prices = { "lamp": 5, "rope": 2 }
  prices.each { |item, price| IO.printLine("${item} costs ${price} gold") }
end
```

```output filename="OUTPUT"
1 × lamp
12 × coin
lamp costs 5 gold
rope costs 2 gold
```

## Putting it together

Here is the whole adventure. `parse` turns text into a `Command?`, `move` and `itemIn` describe the world, and `step` takes the player and a command and returns the updated player along with a message. Each clause of `step` handles one kind of command:

```kex filename="adventure.kex"
type Direction = North | South | East | West
type Command = Go(Direction) | Take(String) | Look | Quit

record Player do
  room : String
  bag  : [String] = []
end

directionOf : String -> Direction?
let directionOf(['n' | _]) = Just(North)
let directionOf(['s' | _]) = Just(South)
let directionOf(['e' | _]) = Just(East)
let directionOf(['w' | _]) = Just(West)
let directionOf(_)         = None

let parse(input: String) -> Command? do
  match input.split(" ") do
    ["look"]         => Just(Look)
    ["quit"]         => Just(Quit)
    ["take"]         => None
    ["take" | words] => Just(Take(words.join(" ")))
    ["go", word]     => directionOf(word).map { |d| Go(d) }
    _                => None
  end
end

let move(room: String, direction: Direction) -> String? do
  match (room, direction) do
    ("hall", North)    => Just("kitchen")
    ("kitchen", South) => Just("hall")
    ("kitchen", East)  => Just("cellar")
    ("cellar", West)   => Just("kitchen")
    _                  => None
  end
end

itemIn : String -> String?
let itemIn("kitchen") = Just("lamp")
let itemIn("cellar")  = Just("old map")
let itemIn(_)         = None

step : Player -> Command? -> (Player, String)
let step(player, None)       = (player, "I don't understand that.")
let step(player, Just(Look)) = (player, "You are in the ${player.room}.")
let step(player, Just(Quit)) = (player, "Bye!")
let step(player, Just(Go(direction))) do
  let way = "${direction}".lowerCase

  match move(player.room, direction) do
    Just(room) => (Player { ...player, room: room }, "You walk ${way} to the ${room}.")
    None       => (player, "You can't go ${way} from here.")
  end
end
let step(player, Just(Take(item))) do
  match itemIn(player.room) do
    Just(found) when found == item => (Player { ...player, bag: [item | player.bag] }, "Taken: ${item}.")
    _                              => (player, "There is no ${item} here.")
  end
end

main do
  let script = ["look", "go north", "take lamp", "go e", "take sword",
                "take old map", "go up", "go west", "quit"]

  let player = script.reduce(Player { room: "hall" }) do |player, input|
    let (after, message) = step(player, parse(input))
    IO.printLine("> ${input}")
    IO.printLine(message)
    after
  end

  IO.printLine("You finish in the ${player.room}, carrying ${player.bag.join(" and ")}.")
end
```

```output filename="OUTPUT"
> look
You are in the hall.
> go north
You walk north to the kitchen.
> take lamp
Taken: lamp.
> go e
You walk east to the cellar.
> take sword
There is no sword here.
> take old map
Taken: old map.
> go up
I don't understand that.
> go west
You walk west to the kitchen.
> quit
Bye!
You finish in the kitchen, carrying old map and lamp.
```

There isn't a single `if` in the game logic. Every decision is a pattern: a list of words in `parse`, a tuple in `move`, a string in `itemIn`, nested constructors in `step`, and a guard to check that the item you asked for is the one in the room. `reduce` feeds each command to `step` and carries the updated player on to the next one. `Player { ...player, room: room }` makes a copy of the player with a new room, and the [Records chapter](../records/) explains it.

Continue with [Records](../records/).
