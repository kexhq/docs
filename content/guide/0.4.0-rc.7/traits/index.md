---
id: "guide-0-4-0-rc-7-traits"
title: "Traits"
description: "Declare contracts with traits, implement them with make, get default functions for free, and use standard library traits such as Showable, Comparable, Monoid and Enumerable."
path: "/guide/0.4.0-rc.7/traits/"
draft: false
template: "page"
---
In the [Records chapter](../records/) both `Hero` and `Dragon` could `introduce` themselves, but there was no way to write one function that accepts either of them. Traits solve this. A trait is a contract: it lists what a type has to provide, and in return every type that keeps the contract can be used wherever the trait is expected.

## Declaring a trait

A trait lists the functions a type must have, using the same `:>` declarations you have seen in `make` blocks. Types sign the contract with `implement:`:

```kex filename="herald.kex"
trait Introducing do
  introduce :> String
end

record Hero do
  name : String
end

record Dragon do
  name : String
  heads : Integer = 3
end

make Hero, implement: Introducing do
  let introduce -> String = "I am ${@name}, and I am here to help."
end

make Dragon, implement: Introducing do
  let introduce -> String = "I am ${@name}. All ${@heads} of me are hungry."
end

foul announce(someone: Introducing) do
  IO.printLine("The herald says: ${someone.introduce}")
end

main do
  announce(Hero { name: "Beowulf" })
  announce(Dragon { name: "Grumpy" })
end
```

```output filename="OUTPUT"
The herald says: I am Beowulf, and I am here to help.
The herald says: I am Grumpy. All 3 of me are hungry.
```

`introduce :> String` says: "every `Introducing` type must have an `introduce` function, called on a value of that type, returning a `String`". A declaration without a body is a requirement.

`make Hero, implement: Introducing do` is an ordinary `make` block, with one extra promise: it contains everything `Introducing` requires. The compiler checks that promise, and since the trait already declared the types, the implementations don't repeat them with `:>`.

`announce` doesn't know or care about heroes and dragons. Its parameter has the type `Introducing`, so it accepts any value whose type implements the trait, and the only thing it can do with that value is what the trait offers.

> [!NOTE]
> If you have used Java, Go or TypeScript, a trait is close to an `interface`. Rust calls them traits too, and Haskell has [type classes](https://en.wikipedia.org/wiki/Type_class). There is no inheritance between types in Kex: a type gets behavior by implementing traits, not by extending another type.

### A trait is a type

Since a trait is a type, you can use it anywhere a type goes, for example in a list holding different kinds of values:

```kex filename="crowd.kex"
trait Introducing do
  introduce :> String
end

record Hero do
  name : String
end

record Dragon do
  name : String
  heads : Integer = 3
end

make Hero, implement: Introducing do
  let introduce -> String = "I am ${@name}, and I am here to help."
end

make Dragon, implement: Introducing do
  let introduce -> String = "I am ${@name}. All ${@heads} of me are hungry."
end

main do
  let crowd : [Introducing] = [
    Hero { name: "Gilgamesh" },
    Dragon { name: "Smoky", heads: 1 },
    Hero { name: "Mulan" }
  ]

  crowd.each do |someone|
    IO.printLine(someone.introduce)
  end
end
```

```output filename="OUTPUT"
I am Gilgamesh, and I am here to help.
I am Smoky. All 1 of me are hungry.
I am Mulan, and I am here to help.
```

Each `introduce` call runs the function of the value's own type. Smoky's grammar is not great, but dragons rarely care.

### Breaking the contract

Every part of the contract is checked at compile time. This example won't compile:

```kex filename="contract_errors.kex"
trait Introducing do
  introduce :> String
  shout :> Integer -> String
end

record Hero do
  name : String
end

record Dragon do
  name : String
end

record Goblin do
  name : String
end

make Hero, implement: Introducing do   # ERROR: make Hero, implement: Introducing. Missing required function 'introduce'
  let introduceSelf -> String = "I am ${@name}."
  let shout(times: Integer) -> String = "Hey!"
end

make Dragon, implement: Introducing do
  let introduce -> String = "I am ${@name}."
  let shout(times: String) -> String = times
  # ERROR: `shout` is required to take Integer for `times`, but takes String
end

foul announce(someone: Introducing) do
  IO.printLine(someone.introduce)
end

main do
  announce(Goblin { name: "Snag" })
  # ERROR: `announce` expects argument 1 to be Introducing, but got Goblin
end
```

The hero misspelled its function, the dragon took the wrong parameter type, and the goblin never signed the contract at all. Goblins are like that.

## Default functions

A trait can also contain functions with a body. These are defaults: every implementing type gets them for free, built on top of the required functions:

```kex filename="bow.kex"
trait Introducing do
  introduce :> String

  let bow -> String = "${this.introduce} *bows deeply*"
  let introduceTwice -> String = "${@introduce} ${@introduce}"
end

record Hero do
  name : String
end

record Dragon do
  name : String
  heads : Integer = 3
end

make Hero, implement: Introducing do
  let introduce -> String = "I am ${@name}."
end

make Dragon, implement: Introducing do
  let introduce -> String = "I am ${@name}."
  let bow -> String = "${@name} does not bow to anyone."
end

main do
  let beowulf = Hero { name: "Beowulf" }
  let grumpy = Dragon { name: "Grumpy" }

  IO.printLine(beowulf.bow)
  IO.printLine(grumpy.bow)
  IO.printLine(beowulf.introduceTwice)
end
```

```output filename="OUTPUT"
I am Beowulf. *bows deeply*
Grumpy does not bow to anyone.
I am Beowulf. I am Beowulf.
```

Inside a trait, `this` is whichever value the function was called on, so `this.introduce` (or `@introduce`) calls the implementing type's own `introduce`. `Hero` only wrote `introduce` and got `bow` and `introduceTwice` with it. `Dragon` wrote its own `bow`, which replaces the default.

> [!TIP]
> **Keep the required part of a trait small.** Every required function is work for each implementing type. Ask for the one or two operations that really differ between types, and build the rest as defaults on top of them. The standard library's `Comparable` asks for a single function, and gives back every comparison operator and more.

## Several traits

A type can implement several traits in one `make` block, separated by commas. It can also have several `make` blocks: each one adds to the type.

```kex filename="fighting.kex"
trait Introducing do
  introduce :> String
end

trait Fighting do
  attack :> Integer

  let dangerous? -> Bool = @attack > 50
end

record Hero do
  name : String
  level : Integer = 1
end

make Hero do
  let levelUp -> Hero = New { level: @level + 1 }
end

make Hero, implement: Introducing, Fighting do
  let introduce -> String = "I am ${@name}."
  let attack -> Integer = @level * 10
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }

  IO.printLine(beowulf.introduce)
  IO.printLine(beowulf.attack)
  IO.printLine(beowulf.dangerous?)
  IO.printLine(beowulf.levelUp.levelUp.dangerous?)
end
```

```output filename="OUTPUT"
I am Beowulf.
40
false
true
```

The first `make Hero` block has no `implement:` at all, it just adds `levelUp`. The second one keeps both contracts. Splitting them this way makes it easy to see which functions belong to which trait.

### Traits that build on other traits

Sometimes a contract only makes sense on top of another one. A challenge starts with an introduction, so whoever is `Fighting` should be `Introducing` too. `require:` says exactly that:

```kex filename="challenge.kex"
trait Introducing do
  introduce :> String
end

trait Fighting, require: Introducing do
  attack :> Integer

  let challenge -> String = "${@introduce} Prepare to lose ${@attack} health!"
end

record Hero do
  name : String
end

make Hero, implement: Fighting do
  let introduce -> String = "I am ${@name}."
  let attack -> Integer = 40
end

foul announce(someone: Introducing) do
  IO.printLine("The herald says: ${someone.introduce}")
end

main do
  let beowulf = Hero { name: "Beowulf" }

  IO.printLine(beowulf.challenge)
  announce(beowulf)
end
```

```output filename="OUTPUT"
I am Beowulf. Prepare to lose 40 health!
The herald says: I am Beowulf.
```

`challenge` can call `introduce`, because every `Fighting` type is guaranteed to have it. The `make` block only names `Fighting`, but it signs both contracts: it has to define `introduce` as well, and in return `announce` accepts the hero as an `Introducing` value. Leave `introduce` out, and the compiler reports `Missing required function 'introduce'`.

## Traits from the standard library

The standard library is built on the same mechanism. Numbers, strings, lists and maps get many of their functions by implementing traits, and your own types can join in. Some of the most useful ones:

| Trait | Required | You get |
| --- | --- | --- |
| `Showable` | `showValue :> String` | Your own text in `IO.printLine` and `"${...}"` interpolation |
| `Comparable` | `compare :> This -> Ordering` | `<`, `>`, `<=`, `>=`, `==`, `!=`, `max`, `min`, `clamp`, and sorting |
| `Monoid` | `identity :> This`, `combine :> This -> This` | `repeat`, and a common shape for "adding things up" |
| `Enumerable` | `reduce`, `items` (see below) | `count`, `any?`, `find`, `map`, `filter`, `sortBy`, `sum`, ... |
| `Blankable` | `blank? :> Bool` | `present?` |

`Blankable` is the smallest one: tell it when your value holds nothing meaningful, and `present?` comes for free. The others get a section each.

### Showable

The [Records chapter](../records/) printed heroes as `Hero { name: "Beowulf", level: 1, health: 100 }`. That is handy for debugging, but a game would rather show something friendlier. Implementing `Showable` changes how a value is printed and interpolated:

```kex filename="showable.kex"
record Hero do
  name : String
  level : Integer = 1
  health : Integer = 100
end

make Hero do
  let levelUp -> Hero = New { level: @level + 1 }
end

make Hero, implement: Showable do
  let showValue -> String = "${@name} (level ${@level}, ${@health} HP)"
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }

  IO.printLine(beowulf)
  IO.printLine("Look, it is ${beowulf.levelUp.levelUp}!")
  IO.inspect(beowulf)
end
```

```output filename="OUTPUT"
Beowulf (level 4, 100 HP)
Look, it is Beowulf (level 6, 100 HP)!
Hero { name: "Beowulf", level: 4, health: 100 } : Hero
```

`IO.inspect` still shows the structure. It uses a separate trait, `Inspectable`, because debugging output should show what a value is made of, not what it would like to be called.

Traits are not limited to records. A [sum type](../types/#sum-types) can implement them too, and its functions can match on the receiver. As in the [Records chapter](../records/#several-clauses), `@Healing(hp)` matches the receiver against a pattern, here the clause for healing potions:

```kex filename="potions.kex"
type Potion = Healing(Integer) | Poison | Mystery

make Potion, implement: Showable do
  showValue :> String
  let showValue(@Healing(hp)) = "a healing potion (+${hp} HP)"
  let showValue(@Poison) = "a vial of poison"
  let showValue(@Mystery) = "something that smells like old socks"
end

main do
  let shelf = [Healing(25), Poison, Mystery]

  shelf.eachIndexed do |potion, i|
    IO.printLine("Shelf ${i + 1}: ${potion}")
  end
end
```

```output filename="OUTPUT"
Shelf 1: a healing potion (+25 HP)
Shelf 2: a vial of poison
Shelf 3: something that smells like old socks
```

### Comparable

Which hero is stronger? `Comparable` is the standard way to answer such questions. Its declaration in the standard library shows the "small requirement, many defaults" idea in practice:

```kex filename="stdlib"
# In the prelude:
type Ordering = Less | Equal | Greater

trait Comparable do
  compare :> This -> Ordering

  let max(other) = this.compare(other) == Less then other else this
  let min(other) = this.compare(other) == Greater then other else this
  let clamp(low, high) = this.max(low).min(high)
  let <(other) -> Bool = this.compare(other) == Less
  let >(other) -> Bool = this.compare(other) == Greater
  let ==(other) -> Bool = this.compare(other) == Equal
  let <=(other) -> Bool = this.compare(other) != Greater
  let >=(other) -> Bool = this.compare(other) != Less
end
```

In a trait, `This` means "the type that implements this trait". For `Hero`, `compare :> This -> Ordering` becomes "compare a hero with another hero". Let's order heroes by level, and by name when the levels are equal:

```kex filename="ranking.kex"
record Hero do
  name : String
  level : Integer = 1
end

make Hero, implement: Comparable do
  let compare(other: This) -> Ordering = @level.compare(other.level).thenBy { @name.compare(other.name) }
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }
  let gilgamesh = Hero { name: "Gilgamesh", level: 30 }
  let anna = Hero { name: "Anna", level: 4 }

  IO.printLine(beowulf.compare(gilgamesh))
  IO.printLine(beowulf < gilgamesh)
  IO.printLine(anna < beowulf)
  IO.printLine(beowulf.max(gilgamesh).name)
  IO.printLine([beowulf, gilgamesh, anna].sort.map(&.name))
end
```

```output filename="OUTPUT"
Less
true
true
Gilgamesh
["Anna", "Beowulf", "Gilgamesh"]
```

`compare` returns `Less`, `Equal` or `Greater` instead of a `Bool`. A single "less than" boolean could not tell equal heroes apart from greater ones, and you would need a second function for that. Numbers and strings already implement `Comparable`, so `@level.compare(other.level)` does the heavy lifting. `thenBy` only runs its block when the first comparison was `Equal`, which is how Anna ends up before Beowulf.

Once `compare` exists, `<`, `max` and `sort` all work on heroes, without writing any of them.

`==` comes from `compare` as well. Without `Comparable`, two records are equal when all their fields are. With it, they are equal when they compare `Equal`, even if some fields differ. See what happens when we only compare levels:

```kex filename="equal_heroes.kex"
record Hero do
  name : String
  level : Integer = 1
end

make Hero, implement: Comparable do
  let compare(other: This) -> Ordering = @level.compare(other.level)
end

main do
  let beowulf = Hero { name: "Beowulf", level: 4 }
  let anna = Hero { name: "Anna", level: 4 }

  IO.printLine(beowulf == anna)
  IO.printLine([beowulf].contains?(anna))
  IO.printLine([beowulf, anna].uniq.map(&.name))
end
```

```output filename="OUTPUT"
true
true
["Beowulf"]
```

`uniq` dropped Anna, because she counts as a second Beowulf.

> [!CAUTION]
> **Only return `Equal` for values your program may treat as the same.** That's why `ranking.kex` goes on to compare the names when the levels match. If you only want to sort by level now and then, leave `Comparable` alone and write `heroes.sortBy(&.level)`.

### Monoid

The Records chapter defined `+` for gold coins. Adding things up is such a common pattern that it has a name in mathematics: a [monoid](https://en.wikipedia.org/wiki/Monoid) is a type with an "empty" value (`identity`) and a way to `combine` two values into one:

```kex filename="monoid.kex"
record Gold do
  coins : Integer
end

make Gold, implement: Monoid do
  let identity -> Gold = Gold { coins: 0 }
  let combine(other: This) -> Gold = New { coins: @coins + other.coins }
end

main do
  let reward = Gold { coins: 30 }

  IO.printLine(reward.combine(Gold { coins: 12 }))
  IO.printLine(Gold { coins: 7 }.repeat(3))
  IO.printLine(Gold.identity)

  IO.printLine(5.combine(10))
  IO.printLine("back".combine("pack"))
  IO.printLine([1, 2].combine([3]))
end
```

```output filename="OUTPUT"
Gold { coins: 42 }
Gold { coins: 21 }
Gold { coins: 0 }
15
backpack
[1, 2, 3]
```

`repeat` is a default function of `Monoid`, so `Gold` got it for free. Integers (with `+`), strings (with concatenation) and lists (with appending) are monoids in the standard library too. The same idea, combining many values with nothing more than `identity` and `combine`, works for all of them.

`combine` doesn't replace the `+` operator from the Records chapter. A type can have both, and `+` can simply call `combine`. Implementing `Monoid` is what lets generic code, such as `repeat`, add up values it knows nothing else about.

If you look `Monoid` up with `kex -s Monoid`, you'll only find `identity` in it. `combine` belongs to a smaller trait, `Semigroup`, which `Monoid` [requires](#traits-that-build-on-other-traits).

### Enumerable

Lists, maps, ranges and sets get most of their functions from one trait, `Enumerable`. It asks for two things: `reduce`, which walks through the items while carrying an accumulator, and `items`, which hands them over as a list. Everything else is built on top of those two:

```kex filename="stdlib"
# In the prelude:
trait Enumerable<T> do
  reduce :> A -> (A -> T -> A) -> A
  items :> [T]
  # Defaults: each, eachIndexed, all?, any?, none?, find, count, map,
  # filter, into, reject, partition, sortBy, sum, groupBy, take, zip, ...
end
```

A hero's backpack is a collection, too. If it hands both jobs to its list of items, it can be searched and counted like any list:

```kex filename="backpack.kex"
record Backpack do
  items : [String] = []
end

make Backpack do
  let pack(item: String) -> Backpack = New { items: [item | @items] }
end

make Backpack, implement: Enumerable do
  let reduce(acc, f) = @items.reduce(acc, f)
  let items = @items
end

main do
  let backpack = Backpack {}.pack("rope").pack("lantern").pack("sword")

  IO.printLine(backpack.count { |item| item.length > 4 })
  IO.printLine(backpack.any? { |item| item == "lantern" })
  IO.printLine(backpack.find { |item| item.startsWith?("s") })
  IO.printLine(backpack.map(&.upperCase))
  IO.printLine(backpack.filter { |item| item != "rope" })

  backpack.eachIndexed do |item, i|
    IO.printLine("${i + 1}. ${item}")
  end
end
```

```output filename="OUTPUT"
2
true
sword
["SWORD", "LANTERN", "ROPE"]
["sword", "lantern"]
1. sword
2. lantern
3. rope
```

Two lines of code bought `count`, `any?`, `find`, `map`, `filter`, `eachIndexed` and the rest. Note that `map` and `filter` return lists, not backpacks: the trait's defaults don't know how to build a `Backpack`. A type that wants to keep its own shape can override them, as `Map.filter` does by returning a map.

> [!NOTE]
> Lazy [streams](../streams/) also have `map` and `filter`, but they are not `Enumerable`: folding an infinite stream would never finish. Sharing function names does not mean sharing a trait.

## Traits as constraints

Let's write a function that returns the larger of two values. A generic type parameter seems like the obvious choice, but this example won't compile:

```kex filename="larger_error.kex"
let larger(a: A, b: A) -> A = a > b then a else b
# ERROR: `>` is not defined for every `A`, which stands for any type

main do
  IO.printLine(larger(3, 7))
end
```

The compiler is right: `A` could be a map, or a hero without a `compare` function. The function has to state what it needs from its parameters, and a trait is exactly that statement. Your first idea might be to use the trait as the parameter type:

```kex filename="larger_trait_error.kex"
let larger(a: Comparable, b: Comparable) -> Comparable = a > b then a else b
# ERROR: `>` needs both sides to be one type, but here they are Comparable and
# Comparable, and a value typed only as Comparable can be any type that
# implements it. Give both one type variable instead, as in
# `let f(A is Comparable => a: A, b: A)`
```

Close, but not quite. Both `a` and `b` are comparable, but nothing says they are comparable *with each other*: `a` could be a number and `b` a string. The compiler even tells us the fix. We keep the type variable, and add a bound to it with `is`:

```kex filename="larger.kex"
let larger(A is Comparable => a: A, b: A) -> A = a > b then a else b

main do
  IO.printLine(larger(3, 7))
  IO.printLine(larger("pear", "apple"))
  IO.printLine(larger(2.5, 1))
end
```

```output filename="OUTPUT"
7
pear
2.5
```

Read `A is Comparable =>` as "for any type `A` that is `Comparable`". Both parameters share that one `A`, so `larger(1, "x")` is now a compile error (``expects argument 2 to be Integer, but got String``), and so is passing a map, which isn't comparable at all. The last call works too: as in mixed arithmetic (see the [Values chapter](../values/#floating-point-numbers)), an `Integer` next to a `Float` is turned into a `Float`, so `A` becomes `Float` and the result is `2.5`.

There's a bonus, too: the result is an `A`, not just "something comparable". `larger(3, 7)` is an `Integer`, so you can keep doing math with it.

## Effects in traits

A trait also decides whether its functions may have side effects. A pure requirement must be implemented by a pure function: an `introduce` that prints to the screen is rejected with `cannot call foul function 'IO.printLine' from pure context`, just like in any [pure function](../functions/#side-effects).

When the behavior is effectful by nature, put `foul` in front of the requirement:

```kex filename="heralds.kex"
trait Herald do
  foul announce :> String -> Void
end

record LoudHerald do
  name : String
end

record QuietHerald do
  name : String
end

make LoudHerald, implement: Herald do
  foul announce(news: String) -> Void do
    IO.printLine("${@name.upperCase} SHOUTS: ${news.upperCase}!")
  end
end

make QuietHerald, implement: Herald do
  foul announce(news: String) -> Void do
    IO.printLine("${@name} whispers: ${news}")
  end
end

foul celebrate(herald: Herald) do
  herald.announce("the dragon is gone")
end

main do
  let heralds : [Herald] = [LoudHerald { name: "Odysseus" }, QuietHerald { name: "Mulan" }]
  heralds.each { |herald| celebrate(herald) }
end
```

```output filename="OUTPUT"
ODYSSEUS SHOUTS: THE DRAGON IS GONE!
Mulan whispers: the dragon is gone
```

The `foul` marker is part of the contract in both directions. This example won't compile:

```kex filename="herald_errors.kex"
trait Herald do
  foul announce :> String -> Void
end

record LoudHerald do
  name : String
end

make LoudHerald, implement: Herald do
  # ERROR: make LoudHerald, implement: Herald. Function 'announce' must be declared foul (trait requires it)
  let announce(news: String) -> Void = ()
end

let celebrate(herald: Herald) -> Void = herald.announce("the dragon is gone")
# ERROR: cannot call foul function 'announce' from pure context
```

The implementation has to be `foul` even if this particular one does nothing, and a pure function cannot call a foul requirement, whichever type ends up behind it. Callers of a trait can always tell from the trait alone whether calling it may have side effects.

The standard library's file and console handles work this way: `Readable`, `Writable` and `Closeable` describe what a handle can do, so a function that only writes can accept a `Writable`, whether it is a file or the standard output.

Traits describe what one value can do. To swap an effectful service, such as the clock or the filesystem, for a whole region of code, use [capabilities](../effects/) instead.

## Summary

| Spelling | Meaning |
| --- | --- |
| `trait Introducing do ... end` | Declares a trait |
| `introduce :> String` | A required function, called on the implementing value |
| `foul announce :> String -> Void` | A required function that may have side effects |
| `let bow -> String = ...` (in a trait) | A default function, which implementations may replace |
| `make Hero, implement: Introducing do` | `Hero` implements `Introducing` |
| `implement: Introducing, Fighting` | Implements several traits at once |
| `trait Fighting, require: Introducing do` | Every `Fighting` type must be `Introducing` too |
| `this` / `@introduce` (in a trait) | The receiver, whatever its type |
| `This` (in a trait) | The implementing type |
| `someone: Introducing` | A parameter accepting any implementing type |
| `[Introducing]` | A list of values of any implementing types |

Continue with [Errors](../errors/).
