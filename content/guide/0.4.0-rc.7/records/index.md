---
id: "guide-0-4-0-rc-7-records"
title: "Records"
description: "Declare records with named fields and defaults, attach functions to them with make, and build updated copies with spreads, New, new and This."
path: "/guide/0.4.0-rc.7/records/"
draft: false
template: "page"
---
Tuples are a quick way to group a few values, but their positions have no names. Records fix that: they bundle named fields into a single value, and `make` blocks let you attach functions to them. This chapter builds a tiny role-playing game hero step by step.

## Declaring a record

A tuple such as `("Beowulf", 1, 100)` could describe a hero, but anyone reading it has to guess what `1` and `100` mean, and nothing stops you from swapping them by accident. A record gives every value a name:

```kex filename="hero.kex"
record Hero do
  name : String
  level : Integer
  health : Integer
end

main do
  let hero = Hero { name: "Beowulf", level: 1, health: 100 }

  IO.printLine(hero.name)
  IO.printLine(hero.level)
  IO.printLine("${hero.name} is level ${hero.level}")
  IO.printLine(hero)
  IO.inspect(hero)
end
```

```output filename="OUTPUT"
Beowulf
1
Beowulf is level 1
Hero { name: "Beowulf", level: 1, health: 100 }
Hero { name: "Beowulf", level: 1, health: 100 } : Hero
```

The `record` keyword declares a new type called `Hero`. Each line between `do` and `end` declares a field with its type, using the same `name : Type` notation as [separate function declarations](../functions/#separate-declarations). Record names start with a capital letter, just like every other type.

To create a hero, write the record's name followed by the fields between `{` and `}`. Each field is written as `field: value`. Read a field back with a dot: `hero.name`.

When you print a whole record, its fields are listed in the order they were declared. Strings inside it keep their quotes, so you can tell the text `"1"` from the number `1`. `IO.inspect` adds the type after the `:`.

> [!NOTE]
> If you come from C, Go or Rust, a record is similar to a `struct`. If you come from Java or Ruby, it is like a class with only data in it. Unlike those, a Kex record is always [immutable](https://en.wikipedia.org/wiki/Immutable_object): once created, it never changes. Later sections show how to make an updated copy instead.

### Default values

Most heroes start at level 1 with full health, so writing those fields every time gets old quickly. A field can declare a default value after `=`:

```kex filename="defaults.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
  alive? : Bool = true
end

main do
  let beowulf = Hero { name: "Beowulf" }
  let boss = Hero { name: "Grumpy Dragon", level: 40, health: 9000 }

  IO.printLine(beowulf)
  IO.printLine(boss)
  IO.printLine(boss.alive?)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 1, health: 100, alive?: true }
Hero { name: "Grumpy Dragon", level: 40, health: 9000, alive?: true }
true
```

`beowulf` only supplied a `name`, so the other fields took their defaults. `boss` overrode `level` and `health`, but kept the default for `alive?`. Fields without a default, like `name`, are mandatory.

Field names follow the same rules as [binding names](../syntax/#binding-names). Boolean fields usually end with `?`, just like predicate functions.

### Optional fields

Not every hero has a nickname. A field with an [Optional](../types/optional/) type can be left out entirely, and its value becomes `None`. When you do set it, wrap the value in `Just`. This example won't compile:

```kex filename="nickname_error.kex"
record Hero do
  name : String
  level : Integer = 1
  nickname : String?
end

main do
  let beowulf = Hero { name: "Beowulf" }
  let boss = Hero { name: "Grumpy Dragon", level: 40, nickname: "Grumpy" }
  # ERROR: `Hero.nickname` expects String?, but got String
end
```

The fixed version:

```kex filename="nickname.kex"
record Hero do
  name : String
  level : Integer = 1
  nickname : String?
end

main do
  let beowulf = Hero { name: "Beowulf" }
  let boss = Hero { name: "Grumpy Dragon", level: 40, nickname: Just("Grumpy") }

  IO.printLine(beowulf)
  IO.printLine(boss)
  IO.printLine("Beware of ${boss.nickname.or("the nameless")}!")
  IO.printLine("Beware of ${beowulf.nickname.or("the nameless")}!")
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 1, nickname: None }
Hero { name: "Grumpy Dragon", level: 40, nickname: Just("Grumpy") }
Beware of Grumpy!
Beware of the nameless!
```

`or` unwraps the optional, or falls back to the given value when it is `None`.

### Mistakes the compiler catches

Since a record's fields are known at compile time, typos and missing values never reach a running program:

```kex filename="record_errors.kex"
record Hero do
  name : String
  level : Integer = 1
end

main do
  let nobody = Hero { level: 3 }              # ERROR: missing mandatory field `name` constructing `Hero`
  let typo = Hero { name: "Beowulf", levle: 2 } # ERROR: record `Hero` has no field `levle`. It has level, name
  let wrong = Hero { name: 42 }               # ERROR: `Hero.name` expects String, but got Integer

  let hero = Hero { name: "Beowulf" }
  hero.level = 2                              # ERROR: cannot assign to immutable binding: hero
end
```

The last error is the same one you saw for [immutable bindings](../syntax/#binding-names). The [Updating records](#updating-records) section shows what to do instead.

Watch out for the field syntax, too: record fields always use `:`, so writing `Hero { name = "Beowulf" }` is a syntax error (`expected '}' to close record, got =`).

### Field shorthand

When a binding has the same name as a field, you can write the name alone. `Hero { name }` is short for `Hero { name: name }`:

```kex filename="shorthand.kex"
record Hero do
  name : String
  level : Integer = 1
end

main do
  let name = "Beowulf"
  let a = Hero { name }
  let b = Hero { name: "Beowulf" }
  let c = Hero { name, level: 9 }

  IO.printLine(a == b)
  IO.printLine(a == c)
end
```

```output filename="OUTPUT"
true
false
```

This example also shows that `==` compares records by their contents. `a` and `b` were created separately, but every field matches, so they are equal. `c` has a different level, so it is not. (A type can also bring its own idea of equality, by implementing [`Comparable`](../traits/#comparable).)

## Functions with `make`

A hero that only holds data is a bit boring. A `make` block attaches functions to a type:

```kex filename="make_hero.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

make Hero do
  let title -> String = "${this.name}, level ${this.level}"

  let tough? -> Bool = @health > 150

  let damageAfter(hits: Integer) -> Integer = hits * 12 - @level
end

main do
  let beowulf = Hero { name: "Beowulf" }

  IO.printLine(beowulf.title)
  IO.printLine(beowulf.tough?)
  IO.printLine(beowulf.damageAfter(3))
  IO.printLine(title(beowulf))
end
```

```output filename="OUTPUT"
Beowulf, level 1
false
35
Beowulf, level 1
```

Inside a `make Hero` block every function receives an extra, invisible first parameter called `this`, which is the hero the function was called on. `this.name` reads its name. Since reading the receiver's fields is so common, `@name` is a shorthand for `this.name`.

If you are coming from an object-oriented language, these may look like methods, but Kex has none. They are ordinary functions: the last line shows that `title(beowulf)` and `beowulf.title` are the same call, thanks to [UFCS](../functions/#uniform-function-call-syntax-and-chaining).

`@` also works for calling the other functions of the same `make` block. Inside the block you can even call them without any prefix:

```kex filename="siblings.kex"
record Hero do
  name : String
  level : Integer = 1
end

make Hero do
  let rank -> String = @level > 10 then "Knight" else "Squire"

  let title -> String = "${rank} ${@name}"
  let formalTitle -> String = "${@rank} ${this.name}"
end

main do
  let hero = Hero { name: "Beowulf", level: 11 }
  IO.printLine(hero.title)
  IO.printLine(hero.formalTitle)
end
```

```output filename="OUTPUT"
Knight Beowulf
Knight Beowulf
```

`rank`, `@rank` and `this.rank` all call the same function. Pick one style per block: the bare name is the shortest, while `@` makes it obvious that the value comes from the receiver.

### Several clauses

A function in a `make` block can have several clauses, just like the [multi-clause functions](../functions/#multiple-clauses) you already know:

```kex filename="cheer.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

make Hero do
  cheer :> Integer -> String
  let cheer(0) = "${@name} stays silent."
  let cheer(times) = "${@name.upperCase}: Hurray! (x${times})"
end

main do
  let beowulf = Hero { name: "Beowulf" }

  IO.printLine(beowulf.cheer(0))
  IO.printLine(beowulf.cheer(3))
end
```

```output filename="OUTPUT"
Beowulf stays silent.
BEOWULF: Hurray! (x3)
```

The type is declared once above the clauses, but with a different arrow: `:>` means the receiver is implicit, so `Integer -> String` only lists the parameters after `this`. You can read `cheer :> Integer -> String` as "called on a hero, `cheer` takes an `Integer` and returns a `String`". A single-clause function doesn't need a declaration, since its `let` line already carries the types.

The clauses of `cheer` match on its parameter. To match on the receiver itself, the hero in front of the dot, write a pattern with an `@` in front of it:

```kex filename="status.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

make Hero do
  status :> String
  let status(@Hero { name, health: 0 }) = "${name} has fallen."
  let status(@Hero { name, level: 1 }) = "${name} is new here."
  let status(@Hero { name }) = "${name} is ready."
end

main do
  IO.printLine(Hero { name: "Beowulf" }.status)
  IO.printLine(Hero { name: "Gilgamesh", level: 9 }.status)
  IO.printLine(Hero { name: "Mulan", health: 0 }.status)
end
```

```output filename="OUTPUT"
Beowulf is new here.
Gilgamesh is ready.
Mulan has fallen.
```

`@Hero { name, health: 0 }` is the clause for fallen heroes, and it binds the hero's `name` on the way. The `@` is what makes it the receiver. Without it, the pattern would stand for an argument, as the `0` of `cheer(0)` does, and `status` doesn't take any. When a function has both, the receiver comes first: `let cheer(@Hero { health: 0 }, times) = ...`.

The record patterns inside work exactly as in the [Pattern matching chapter](../patterns/#records), and `@` takes any other pattern too: in a `make` block for lists, `let secondItem(@[_, x | _]) = Just(x)` works on any list with at least two elements.

### Plain functions or `make`

A plain function with a `Greeter` parameter works too, and you can still call it with a dot:

```kex filename="greeter.kex"
record Greeter do
  name : String = "Anonymous"
end

let greet(greeter: Greeter) -> String = "Hello, ${greeter.name}!"

main do
  let john = Greeter { name: "John" }
  let stranger = Greeter {}

  IO.printLine(john.greet)
  IO.printLine(stranger.greet)
end
```

```output filename="OUTPUT"
Hello, John!
Hello, Anonymous!
```

`Greeter {}` creates a greeter from defaults only. Outside a `make` block there is no receiver, so there is no `this` and no `@` either. This example won't compile:

```kex filename="greeter_error.kex"
record Greeter do
  name : String = "Anonymous"
end

let greet(greeter: Greeter) -> String = "Hello, ${@name}!"
# ERROR: 'this' has no receiver here: it is only bound inside a function of a `make` block

main do
  IO.printLine(Greeter {}.greet)
end
```

So why bother with `make`? Inside it you get `this` and `@`, along with `New` and `new`, which [make updated copies](#updating-records) of the receiver. It also keeps the functions about one type together, and it is how a type implements a [trait](../traits/).

Either way, two types can have functions with the same name. The value in front of the dot decides which one runs:

```kex filename="introductions.kex"
record Hero do
  name : String
end

record Dragon do
  name : String
  heads : Integer = 3
end

make Hero do
  let introduce -> String = "I am ${@name}, and I am here to help."
end

make Dragon do
  let introduce -> String = "I am ${@name}. All ${@heads} of me are hungry."
end

main do
  IO.printLine(Hero { name: "Beowulf" }.introduce)
  IO.printLine(Dragon { name: "Grumpy" }.introduce)
end
```

```output filename="OUTPUT"
I am Beowulf, and I am here to help.
I am Grumpy. All 3 of me are hungry.
```

Keep this example in mind: the [Traits chapter](../traits/) shows how to write a function that works with anything that can `introduce` itself.

### `make` for other types

`make` is not limited to records. Any named type can receive functions, including a tuple alias. Our hero walks on a grid, and the number of steps to the dragon is the [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry) between them:

```kex filename="grid.kex"
type Position = (Integer, Integer)

make Position do
  # Steps on a grid, without diagonals
  let distanceTo(other: This) -> Integer do
    let (x, y) = this
    let (otherX, otherY) = other
    (otherX - x).abs + (otherY - y).abs
  end
end

main do
  let hero : Position = (2, 3)
  let dragon : Position = (7, 1)

  IO.printLine(hero.distanceTo(dragon))
end
```

```output filename="OUTPUT"
7
```

Here `this` is the whole tuple, so `distanceTo` takes it apart with a [tuple pattern](../overview/compound-types/#tuples). `This` (with a capital `T`) is the type the block is for, `Position` in this case, so `distanceTo` only accepts another position.

> [!CAUTION]
> `Position` is a plain alias, so these functions work on **every** `(Integer, Integer)` tuple. `(0, 0).distanceTo((3, 4))` happily returns `7`, even if the pairs were never meant to be positions. If that is a problem, declare it as a [distinct type](../types/#distinct-types) instead. Then a plain tuple is rejected with `` `distanceTo` expects argument 1 to be Position, but got (Integer, Integer) ``, and you convert it via `.as(Position)`.

### Operators

A function's name can also be an operator. Gold coins are a good candidate for `+`:

```kex filename="gold.kex"
record Gold do
  coins : Integer
end

make Gold do
  let +(other: This) -> Gold = Gold { coins: @coins + other.coins }
  let *(times: Integer) -> Gold = Gold { coins: @coins * times }
end

main do
  let reward = Gold { coins: 30 }
  let loot = Gold { coins: 12 }

  IO.printLine(reward + loot)
  IO.printLine(loot * 3)
  IO.printLine([reward, loot, loot].reduce(Gold { coins: 0 }) { |sum, g| sum + g })
end
```

```output filename="OUTPUT"
Gold { coins: 42 }
Gold { coins: 36 }
Gold { coins: 54 }
```

Without the `make` block, `Gold { coins: 1 } + Gold { coins: 2 }` fails with `` `+` is not defined for Gold and Gold; declare it in a `make Gold` block ``.

> [!TIP]
> **Only define an operator when its meaning is obvious.** Adding two piles of gold is clear. Adding two heroes is not, so give that a named function instead.

## Updating records

Records never change, but games do. Heroes level up, take damage and occasionally die. Instead of modifying a record, you build a new one that differs in a few fields. Kex has several spellings for this, each suited to a different situation.

### Spreading a record

The spread operator `...`, which you have already seen [with lists](../overview/compound-types/#lists), copies every field of an existing record into a new one. Fields listed after it override the copied values:

```kex filename="spread.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

main do
  let beowulf = Hero { name: "Beowulf" }
  let veteran = Hero { ...beowulf, level: 12 }
  let renamed = Hero { ...veteran, name: "Sir Beowulf" }
  let confused = Hero { name: "first", ...beowulf, name: "last" }

  IO.printLine(beowulf)
  IO.printLine(veteran)
  IO.printLine(renamed)
  IO.printLine(confused.name)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 1, health: 100 }
Hero { name: "Beowulf", level: 12, health: 100 }
Hero { name: "Sir Beowulf", level: 12, health: 100 }
last
```

`beowulf` is untouched: `veteran` and `renamed` are brand new values. Entries apply from left to right, so in `confused` the spread overwrote `"first"`, then `"last"` overwrote the spread.

### `New` inside `make`

In a `make` block you usually want a copy of the receiver itself. `New { ... }` is short for `This { ...this, ... }`:

```kex filename="level_up.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
  alive? : Bool = true
end

make Hero do
  let levelUp -> Hero = New { level: @level + 1 }
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }

  IO.printLine(beowulf.levelUp)
  IO.printLine(beowulf.levelUp.levelUp.level)
  IO.printLine(beowulf.level)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 5, health: 100, alive?: true }
6
4
```

Every call returns a new hero, so calls chain nicely, while `beowulf` itself stays at level 4.

### Several steps with `new`

Taking a hit is more complicated: health goes down, and if it reaches zero the hero dies. One `New { ... }` expression gets awkward with conditions, so every function in a `make` block for a record also gets a local binding called `new`. It starts as a copy of `this`, and you can assign its fields one by one:

```kex filename="hit.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
  alive? : Bool = true
end

make Hero do
  let hit(damage: Integer) -> Hero do
    new.health = @health - damage

    if new.health <= 0
      new.health = 0
      new.alive? = false
    end

    return new
  end
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }

  IO.printLine(beowulf.hit(30))
  IO.printLine(beowulf.hit(30).hit(80))
  IO.printLine(beowulf)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 4, health: 70, alive?: true }
Hero { name: "Beowulf", level: 4, health: 0, alive?: false }
Hero { name: "Beowulf", level: 4, health: 100, alive?: true }
```

Each assignment builds a fresh record and rebinds `new` to it. Nothing is mutated: `@health` still reads the original receiver, and `beowulf` is unchanged at the end. Don't forget to `return new`, otherwise your changes are thrown away.

### Starting over with `This`

`This { ... }` builds a record of the block's type from the declared defaults, ignoring the receiver. Mandatory fields still have to be given:

```kex filename="reborn.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
  alive? : Bool = true
end

make Hero do
  let fall -> Hero = New { health: 0, alive?: false }

  let reborn -> Hero = This { name: @name }
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }
  IO.printLine(beowulf.fall.reborn)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 1, health: 100, alive?: true }
```

Beowulf came back to life, but lost all of his levels. Choose `New` to keep the receiver's fields and `This` to start from scratch.

`New`, `This { ... }` and `new` only make sense where there is a receiver. Elsewhere they are errors:

```kex filename="new_error.kex"
record Hero do
  name : String
  level : Integer = 1
end

let levelUp(hero: Hero) -> Hero = New { level: hero.level + 1 }
# ERROR: `New` construction requires a make block receiver

make Hero do
  let fresh -> Hero = This { level: 2 }
  # ERROR: missing mandatory field `name` constructing `Hero`
end
```

### Updating a `var`

Outside `make` blocks you can get the same convenience with a [mutable binding](../syntax/#mutable-bindings). Assigning a field of a `var` replaces the whole record with an updated copy:

```kex filename="var_update.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

make Hero do
  let levelUp -> Hero = New { level: @level + 1 }
end

main do
  let original = Hero { name: "Beowulf" }

  var hero = original
  hero.health = 40
  hero.level = hero.level + 1

  IO.printLine(hero)
  IO.printLine(original)

  hero.levelUp!
  hero.levelUp!
  IO.printLine(hero.level)
end
```

```output filename="OUTPUT"
Hero { name: "Beowulf", level: 2, health: 40 }
Hero { name: "Beowulf", level: 1, health: 100 }
4
```

`original` keeps its values, because `hero.health = 40` rebinds `hero` to a new record. It does not reach into the value that `original` also refers to.

The `!` after a function name is shorthand for calling it and assigning the result back: `hero.levelUp!` is the same as `hero = hero.levelUp`. It works with any function that returns the same type as its receiver, and only on `var` bindings. On a `let` binding it fails with `cannot use '!' on immutable binding: hero`.

### Nested records

Field assignment only goes one level deep. With a `var party` that has a `leader : Hero` field, `party.leader.level = 5` fails with `nested record-field assignment is not supported yet`. Rebuild the inner record first, then assign it to the outer one:

```kex filename="nested.kex"
record Hero do
  name : String
  level : Integer = 1
end

record Party do
  leader : Hero
  gold : Integer = 0
end

main do
  var party = Party { leader: Hero { name: "Beowulf" } }
  party.leader = Hero { ...party.leader, level: 5 }
  party.gold = 250

  IO.printLine(party)
end
```

```output filename="OUTPUT"
Party { leader: Hero { name: "Beowulf", level: 5 }, gold: 250 }
```

### Which spelling to use

| Spelling | Where | Meaning |
| --- | --- | --- |
| `Hero { name: "Beowulf" }` | anywhere | A new record from the given fields and the defaults |
| `Hero { ...hero, level: 2 }` | anywhere | A copy of `hero` with `level` replaced |
| `New { level: 2 }` | `make` block | A copy of `this` with `level` replaced |
| `This { name: "Beowulf" }` | `make` block | A new record from the defaults, ignoring `this` |
| `new.level = 2` | `make` block for a record | Rebinds the local copy `new`; return it at the end |
| `hero.level = 2` | `var` binding | Rebinds `hero` to an updated copy |
| `hero.levelUp!` | `var` binding | Short for `hero = hero.levelUp` |

> [!TIP]
> **Prefer `New { ... }` for one compact change and `new` for several steps.** Both leave the original value alone, so a function can never surprise its caller by modifying a hero it was only asked to look at.

## Constructors in a module

Sometimes there are a few common ways to create a record, and you want to give them names. A [module](../modules/) with the same name as the record can hold those constructors and constants:

```kex filename="constructors.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

module Hero do
  let Peasant = Hero { name: "Nameless peasant", health: 20 }

  let Named(name: String) -> Hero = Hero { name: name }

  let Veteran(name: String, level: Integer) -> Hero = Hero { name: name, level: level, health: 100 + level * 10 }
end

make Hero do
  let title -> String = "${@name} (level ${@level}, ${@health} HP)"
end

main do
  IO.printLine(Hero.Peasant.title)
  IO.printLine(Hero.Named("Beowulf").title)
  IO.printLine(Hero.Veteran("Old Gilgamesh", 30).title)
end
```

```output filename="OUTPUT"
Nameless peasant (level 1, 20 HP)
Beowulf (level 1, 100 HP)
Old Gilgamesh (level 30, 400 HP)
```

`Hero.Peasant` is a ready-made value, while `Hero.Named` and `Hero.Veteran` are functions that build one. By convention their names are capitalized, which makes them look like the constructors of a [sum type](../types/#sum-types).

The three declarations split the work: the `record` defines the data, the `module` holds ready-made values and functions that build new heroes, and the `make` block holds the functions you call on an existing hero. Module functions have no receiver, so they cannot use `this` or `@`.

The constructors stay inside their module. This example won't compile:

```kex filename="constructor_error.kex"
record Hero do
  name : String
end

module Hero do
  let Named(name: String) -> Hero = Hero { name: name }
end

main do
  IO.printLine(Named("Beowulf"))  # ERROR: undefined function: `Named`. `Hero.Named` is not imported here
end
```

Write `Hero.Named("Beowulf")` instead. The qualified name tells the reader exactly which type is being built.

## Generic records

Records can take [type parameters](../types/#generic-types), just like sum types. A pair of anything, as long as both sides have the same type:

```kex filename="pair.kex"
record Pair<A> do
  left : A
  right : A
end

make Pair<A> do
  let swapped -> Pair<A> = New { left: @right, right: @left }
end

main do
  let numbers = Pair { left: 1, right: 2 }
  let cities = Pair { left: "Lisbon", right: "Osaka" }

  IO.printLine(numbers.swapped)
  IO.printLine(cities.swapped)
end
```

```output filename="OUTPUT"
Pair { left: 2, right: 1 }
Pair { left: "Osaka", right: "Lisbon" }
```

You don't have to write `Pair<Integer>` when creating one: the compiler infers `A` from the field values.

## Matching records

Records work in every `match`, not only in `make` clauses, with the same `{ field }` shorthand as construction:

```kex filename="match_hero.kex"
record Hero do
  name : String
  level : Integer = 1
end

let describeHero(hero: Hero) -> String do
  match hero do
    Hero { name, level: 1 } => "${name} is a beginner"
    Hero { name, level } => "${name} is level ${level}"
  end
end

main do
  IO.printLine(describeHero(Hero { name: "Beowulf" }))
  IO.printLine(describeHero(Hero { name: "Gilgamesh", level: 9 }))
end
```

```output filename="OUTPUT"
Beowulf is a beginner
Gilgamesh is level 9
```

The [Pattern matching chapter](../patterns/#records) showed the rest: fields you leave out, renaming a field, and taking a record apart in a `let`.

Continue with [Traits](../traits/).
