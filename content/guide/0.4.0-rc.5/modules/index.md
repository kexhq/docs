---
id: "guide-0-4-0-beta-4-modules"
title: "Modules"
description: "Group declarations into modules, hide helpers with private, import names with using, and split a program into files."
path: "/guide/0.4.0-rc.5/modules/"
draft: false
template: "page"
---
Small programs fit into one file with a handful of functions. As a program grows, names start to collide, helpers pile up next to the functions people should actually call, and it gets hard to tell what belongs together. Modules solve all three: they group related declarations under one name, hide what is internal, and let you split the program into files.

## Declaring a module

A module is declared with `module Name do ... end`. Everything inside belongs to it, and is reached from the outside by writing the module's name in front:

```kex filename="tavern.kex"
module Tavern do
  let menu -> [String] = ["pálinka", "beer", "lemonade"]

  let order(drink: String) -> String do
    return "Sorry, no ${drink} here" if !menu.contains?(drink)
    "One ${drink}, coming right up!"
  end
end

main do
  IO.printLine(Tavern.order("pálinka"))
  IO.printLine(Tavern.order("coffee"))
  IO.printLine(Tavern.menu)
end
```

```output filename="OUTPUT"
One pálinka, coming right up!
Sorry, no coffee here
["pálinka", "beer", "lemonade"]
```

Outside the module we call `Tavern.order`, a qualified name, which tells the reader exactly where the function comes from. Inside the module, `order` simply calls `menu` by its bare name: a module's functions see each other without any prefix.

Module names start with a capital letter, just like type names. Modules can hold anything you can write at the top level: functions, constants, types, records, `make` blocks and traits.

> [!NOTE]
> You have been using modules since the first chapter: `IO`, `List`, `Integer` and `Math` are all modules of the standard library. `IO.printLine` is a qualified call like `Tavern.order`.

### Nested modules

Modules can contain other modules. The inner module's full name is built from the outer one with a dot:

```kex filename="kitchen.kex"
module Tavern do
  let order(drink: String) -> String = "One ${drink}, coming right up!"

  module Kitchen do
    let soupOfTheDay -> String = "goulash"
  end
end

main do
  IO.printLine(Tavern.order("beer"))
  IO.printLine("Today's soup: ${Tavern.Kitchen.soupOfTheDay}")
end
```

```output filename="OUTPUT"
One beer, coming right up!
Today's soup: goulash
```

The standard library is organized the same way: `FS.File`, `FS.Path` and `Net.HTTP` are nested modules.

## Visibility

Everything in a module is public by default. Helpers which are only there to support the public functions go into a `private do ... end` section:

```kex filename="private.kex"
module Tavern do
  let menu -> [String] = ["pálinka", "beer", "lemonade"]

  let order(drink: String) -> String do
    return "Sorry, no ${drink} here" if !menu.contains?(drink)
    "One ${drink}, that's ${priceOf(drink)} coins."
  end

  private do
    let priceOf(drink: String) -> Integer = drink.count
  end
end

main do
  IO.printLine(Tavern.order("beer"))
  IO.printLine(Tavern.order("pálinka"))
end
```

```output filename="OUTPUT"
One beer, that's 4 coins.
One pálinka, that's 7 coins.
```

Our pricing strategy is a little unusual (a coin per letter), and we would rather keep it a secret. `order` can call `priceOf`, because it is in the same module, but nobody outside can:

```kex filename="private_error.kex"
main do
  IO.printLine(Tavern.priceOf("beer"))  # ERROR: cannot access private name `priceOf` from Tavern
end
```

Private functions are free to change: rename them, split them, delete them. No code outside of the module can depend on them, so the public functions are the module's whole contract.

> [!TIP]
> **Keep the public part of a module small, and put the `private do` section after the public functions.** Readers open a module to find out what they can call. Let them see that first.

A `private` section can hold functions, type declarations, records, `make` blocks and `using` lines. Nested modules and traits can't go into it.

## Importing names with `using`

Writing `Tavern.` in front of every call gets tiresome when you use a module a lot. `using` brings a module's public names into scope, so you can call them by their bare names:

```kex filename="using.kex"
module Tavern do
  let menu -> [String] = ["pálinka", "beer", "lemonade"]
  let order(drink: String) -> String = "One ${drink}, coming right up!"
  let bill(drinks: Integer) -> String = "That's ${drinks * 3} coins."
end

using Tavern

main do
  IO.printLine(menu)
  IO.printLine(order("beer"))
  IO.printLine(bill(2))
end
```

```output filename="OUTPUT"
["pálinka", "beer", "lemonade"]
One beer, coming right up!
That's 6 coins.
```

A bare `using` imports every public name, including the ones the module gets later. That is convenient, but readers can no longer tell where a name came from, and two modules can easily export the same one. Usually it is better to say exactly what you borrow:

| Spelling | Meaning |
| --- | --- |
| `Tavern.order(...)` | Qualified call, nothing imported |
| `using Tavern, as: Pub` | Nothing imported, but `Pub.order(...)` is short for `Tavern.order(...)` |
| `using Tavern, only: [order, bill]` | Only `order` and `bill` are imported |
| `using Tavern, except: [bill]` | Every public name except `bill` is imported |
| `using Tavern` | Every public name is imported |

The list is roughly ordered from the most explicit to the least. `only:` and `as:` can be combined; `only:` and `except:` can't.

```kex filename="selective.kex"
module Tavern do
  let menu -> [String] = ["pálinka", "beer", "lemonade"]
  let order(drink: String) -> String = "One ${drink}, coming right up!"
  let bill(drinks: Integer) -> String = "That's ${drinks * 3} coins."
end

using Tavern, only: [order]
using Tavern, as: Pub

main do
  IO.printLine(order("beer"))
  IO.printLine(Pub.bill(2))
end
```

```output filename="OUTPUT"
One beer, coming right up!
That's 6 coins.
```

Only `order` was imported, so a bare `bill` would be an error. The compiler even tells you how to reach it:

```kex filename="not_imported.kex"
using Tavern, only: [order]

main do
  IO.printLine(bill(2))  # ERROR: undefined function: `bill`. `Tavern.bill` is not imported here
end
```

An alias made with `as:` must be longer than one letter, since single capital letters are type parameters (see [Generic types](../types/#generic-types)):

```kex filename="bad_imports.kex"
using Tavern, only: [order], except: [bill]  # ERROR: 'only' and 'except' using options are mutually exclusive
using Tavern, as: T                          # ERROR: `T` is a type parameter, so it cannot name a module. Give it a longer name
```

> [!TIP]
> **For two or three uses, write the qualified name and import nothing.** When a module is used all over a file, prefer a short `only:` list to a bare `using`: it documents what the file borrows, and a name added to the module later can't silently appear in your code.

### Name collisions

Two bare imports which export the same name are refused, instead of letting the order of the `using` lines decide which function runs. Here a tavern and a bakery both have a daily special:

```kex filename="collision.kex"
module Tavern do
  let special -> String = "pálinka"
end

module Bakery do
  let special -> String = "kürtőskalács"
end

using Tavern
using Bakery  # ERROR: ambiguous name `special`, imported from both `Tavern` and `Bakery`
```

Aliases fix this without giving up the short names:

```kex filename="aliases.kex"
module Tavern do
  let special -> String = "pálinka"
end

module Bakery do
  let special -> String = "kürtőskalács"
end

using Tavern, as: Pub
using Bakery, as: Shop

main do
  IO.printLine(Pub.special)
  IO.printLine(Shop.special)
end
```

```output filename="OUTPUT"
pálinka
kürtőskalács
```

### Where `using` applies

A `using` line covers the rest of the place it is written in. There are three places, from the widest to the narrowest:

- At the top of a file it covers the rest of **that file**.
- At the start of a function body (or anywhere in it) it covers the rest of **that function**.
- `using ... do ... end` covers **just that block**.

```kex filename="scopes.kex"
module Tavern do
  let order(drink: String) -> String = "One ${drink}, coming right up!"
  let bill(drinks: Integer) -> String = "That's ${drinks * 3} coins."
end

let closingTime(drinks: Integer) -> String do
  using Tavern, only: [bill]
  "Last call! ${bill(drinks)}"
end

main do
  IO.printLine(closingTime(4))

  using Tavern, only: [order] do
    IO.printLine(order("lemonade"))
  end
end
```

```output filename="OUTPUT"
Last call! That's 12 coins.
One lemonade, coming right up!
```

Outside of `closingTime`, `bill` is unknown again, and after the `using ... do` block so is `order`. Put each `using` in the narrowest place that needs it.

A module can have its own `using` lines too. What a module imports is for its own use only: it is not re-exported, so `Menu.special` below would be an error.

```kex filename="module_using.kex"
module Tavern do
  let special -> String = "pálinka"
end

module Menu do
  using Tavern, only: [special]

  let board -> String = "Today: ${special}"
end

main do
  IO.printLine(Menu.board)
end
```

```output filename="OUTPUT"
Today: pálinka
```

### Types and constructors

Types declared in a module are qualified the same way as functions, and so are their constructors. After importing the type, its constructors can be used bare as well:

```kex filename="drinks.kex"
module Tavern do
  type Drink = Beer | Wine | Pálinka(Integer)

  let strength(drink: Drink) -> Integer do
    match drink do
      Beer       => 5
      Wine       => 12
      Pálinka(p) => p
    end
  end
end

main do
  IO.printLine(Tavern.strength(Tavern.Beer))
  IO.printLine(Tavern.strength(Tavern.Pálinka(52)))

  let label = match Tavern.Wine do
    Tavern.Wine => "wine"
    _           => "something stronger"
  end
  IO.printLine(label)

  using Tavern, only: [Drink, strength]
  IO.printLine(strength(Pálinka(40)))
end
```

```output filename="OUTPUT"
5
52
wine
40
```

Qualified constructors work in patterns too, as `Tavern.Wine` shows. `using Tavern, only: [Drink]` brings `Beer`, `Wine` and `Pálinka` along with the type.

## A type and its module

A record, a module and a `make` block can share a name. Each has its own job: the record defines the data, the module holds functions and constants which don't need a value of the type (like constructors), and `make` holds the functions called on a value (see [Records](../records/)):

```kex filename="tab.kex"
record Tab do
  guest  : String
  drinks : Integer = 0
end

module Tab do
  let PRICE = 3
  let openFor(guest: String) -> Tab = Tab { guest: guest }
end

make Tab do
  let addDrink -> This = New { drinks: @drinks + 1 }
  let total -> Integer = @drinks * Tab.PRICE
end

main do
  let tab = Tab.openFor("Ada").addDrink.addDrink
  IO.printLine("${tab.guest} owes ${tab.total} coins")
end
```

```output filename="OUTPUT"
Ada owes 6 coins
```

`Tab.openFor` and `Tab.PRICE` come from the module, while `addDrink` and `total` are called on a `Tab` value. The standard library uses the same pattern: `Integer.parse` lives in the `Integer` module, while `4.even?` is called on an integer.

> [!CAUTION]
> Function names are global in one sense: a function named like a field or another function shadows it in the whole program. Avoid naming your functions after common standard-library functions or modules (`count`, `name`, `File`), even inside a module of your own.

## Modules in files

So far every module lived in the same file as `main`. In a real program each module gets its own file. A file which starts with a `module Name` line, without `do` and `end`, is that module: everything after the line belongs to it.

```kex filename="tavern.kex"
module Tavern

let menu -> [String] = ["pálinka", "beer", "lemonade"]

let order(drink: String) -> String do
  return "Sorry, no ${drink} here" if !menu.contains?(drink)
  "One ${drink}, that's ${priceOf(drink)} coins."
end

private do
  let priceOf(drink: String) -> Integer = drink.count
end
```

A nested module goes into a directory named after its parent:

```kex filename="tavern/kitchen.kex"
module Tavern.Kitchen

let soupOfTheDay -> String = "goulash"
```

The program next to them finds both by their names:

```kex filename="main.kex"
using Tavern
using Tavern.Kitchen

main do
  IO.printLine(order("beer"))
  IO.printLine(Tavern.order("coffee"))
  IO.printLine(soupOfTheDay)
end
```

```output filename="OUTPUT"
One beer, that's 4 coins.
Sorry, no coffee here
goulash
```

Run it as usual with `kex main.kex`. The compiler sees `using Tavern`, looks for `tavern.kex` and loads it; there is no separate list of files to maintain. The file layout of the example is:

```text filename="Layout"
main.kex
tavern.kex
tavern/
  kitchen.kex
```

File names are the module names in [snake case](https://en.wikipedia.org/wiki/Snake_case), and every dot becomes a directory:

| Module | File |
| --- | --- |
| `Tavern` | `tavern.kex` |
| `OpeningHours` | `opening_hours.kex` |
| `Tavern.Kitchen` | `tavern/kitchen.kex` |
| `Net.HTTP.WebSocket` | `net/http/web_socket.kex` |

If no file matches, the `using` line itself is the error:

```kex filename="main.kex"
using Brewery  # ERROR: module not found in source roots: Brewery
```

A file without a `module` line, like `main.kex`, can't be imported by other files.

### Source roots

The compiler looks for modules in source roots: by default the directory of the file you run. `--source-root` adds another directory, and it can be repeated:

```bash
kex --source-root lib main.kex
```

A file can also declare a module with `module Name do ... end` and still have declarations outside it. Those belong to the file, not to the module, so importing the module doesn't bring them along:

```kex filename="lib/pantry.kex"
module Pantry do
  let stocked -> Integer = shelves * 2
end

let shelves -> Integer = 3
```

```kex filename="main.kex"
using Pantry

main do
  IO.printLine(stocked)
  IO.printLine(shelves)  # ERROR: undefined name: `shelves`
end
```

The `module Name` header form avoids this confusion, since there everything in the file is the module.

> [!NOTE]
> Larger programs should be [Tey](../packages/) packages. A package keeps its sources under `src/`, and `tey run` and `tey test` pass the right source roots to the compiler, including those of the package's dependencies.

Continue with [Blocks and small DSLs](../blocks/).
