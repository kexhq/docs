---
id: "guide-0-4-0-rc-5-modules"
title: "Modules"
description: "Group declarations into modules, hide helpers with private, import names with using, and split a program into files."
path: "/guide/0.4.0-rc.5/modules/"
draft: false
template: "page"
---
Small programs fit into one file with a handful of functions. As a program grows, names start to collide, helpers pile up next to the functions people should actually call, and it gets hard to tell what belongs together. Modules solve all three: they group related declarations under one name, hide what is internal, and let you split the program into files.

## Declaring a module

A module is declared with `module Name do ... end`. Everything inside belongs to it, and is reached from the outside by writing the module's name in front:

```kex filename="shop.kex"
module Shop do
  let catalog -> [String] = ["notebook", "pencil", "eraser"]

  let order(item: String) -> String do
    return "Sorry, we don't sell ${item}" if !catalog.contains?(item)
    "One ${item}, added to your cart."
  end
end

main do
  IO.printLine(Shop.order("notebook"))
  IO.printLine(Shop.order("umbrella"))
  IO.printLine(Shop.catalog)
end
```

```output filename="OUTPUT"
One notebook, added to your cart.
Sorry, we don't sell umbrella
["notebook", "pencil", "eraser"]
```

Outside the module we call `Shop.order`, a qualified name, which tells the reader exactly where the function comes from. Inside the module, `order` simply calls `catalog` by its bare name: a module's functions see each other without any prefix.

Module names start with a capital letter, just like type names. Modules can hold anything you can write at the top level: functions, constants, types, records, `make` blocks and traits.

> [!NOTE]
> You have been using modules since the first chapter: `IO`, `List`, `Integer` and `Math` are all modules of the standard library. `IO.printLine` is a qualified call like `Shop.order`.

### Nested modules

Modules can contain other modules. The inner module's full name is built from the outer one with a dot:

```kex filename="delivery.kex"
module Shop do
  let order(item: String) -> String = "One ${item}, added to your cart."

  module Delivery do
    let deliveryTime -> String = "two working days"
  end
end

main do
  IO.printLine(Shop.order("pencil"))
  IO.printLine("Delivery takes ${Shop.Delivery.deliveryTime}")
end
```

```output filename="OUTPUT"
One pencil, added to your cart.
Delivery takes two working days
```

The standard library is organized the same way: `FS.File`, `FS.Path` and `Net.HTTP` are nested modules.

## Visibility

Everything in a module is public by default. Helpers which are only there to support the public functions go into a `private do ... end` section:

```kex filename="private.kex"
module Shop do
  let catalog -> [String] = ["notebook", "pencil", "eraser"]

  let order(item: String) -> String do
    return "Sorry, we don't sell ${item}" if !catalog.contains?(item)
    "One ${item}, that's ${priceOf(item)} euros."
  end

  private do
    let priceOf(item: String) -> Integer = item.count
  end
end

main do
  IO.printLine(Shop.order("pencil"))
  IO.printLine(Shop.order("notebook"))
end
```

```output filename="OUTPUT"
One pencil, that's 6 euros.
One notebook, that's 8 euros.
```

The prices are a stand-in until the real price list arrives (a euro per letter), so we'd rather nobody relied on them. `order` can call `priceOf`, because it is in the same module, but nobody outside can:

```kex filename="private_error.kex"
main do
  IO.printLine(Shop.priceOf("pencil"))  # ERROR: cannot access private name `priceOf` from Shop
end
```

Private functions are free to change: rename them, split them, delete them. No code outside of the module can depend on them, so the public functions are the module's whole contract. When the real price list arrives, only `priceOf` has to change.

> [!TIP]
> **Keep the public part of a module small, and put the `private do` section after the public functions.** Readers open a module to find out what they can call. Let them see that first.

A `private` section can hold functions, type declarations, records, `make` blocks and `using` lines. Nested modules and traits can't go into it.

## Importing names with `using`

Writing `Shop.` in front of every call gets tiresome when you use a module a lot. `using` brings a module's public names into scope, so you can call them by their bare names:

```kex filename="using.kex"
module Shop do
  let catalog -> [String] = ["notebook", "pencil", "eraser"]
  let order(item: String) -> String = "One ${item}, added to your cart."
  let bill(prices: [Integer]) -> String = "Total: ${prices.sum} euros"
end

using Shop

main do
  IO.printLine(catalog)
  IO.printLine(order("eraser"))
  IO.printLine(bill([8, 6, 1]))
end
```

```output filename="OUTPUT"
["notebook", "pencil", "eraser"]
One eraser, added to your cart.
Total: 15 euros
```

A bare `using` imports every public name, including the ones the module gets later. That is convenient, but readers can no longer tell where a name came from, and two modules can easily export the same one. Usually it is better to say exactly what you borrow:

| Spelling | Meaning |
| --- | --- |
| `Shop.order(...)` | Qualified call, nothing imported |
| `using Shop, as: Store` | Nothing imported, but `Store.order(...)` is short for `Shop.order(...)` |
| `using Shop, only: [order, bill]` | Only `order` and `bill` are imported |
| `using Shop, except: [bill]` | Every public name except `bill` is imported |
| `using Shop` | Every public name is imported |

The list is roughly ordered from the most explicit to the least. `only:` and `as:` can be combined; `only:` and `except:` can't.

```kex filename="selective.kex"
module Shop do
  let catalog -> [String] = ["notebook", "pencil", "eraser"]
  let order(item: String) -> String = "One ${item}, added to your cart."
  let bill(prices: [Integer]) -> String = "Total: ${prices.sum} euros"
end

using Shop, only: [order]
using Shop, as: Store

main do
  IO.printLine(order("eraser"))
  IO.printLine(Store.bill([8, 6, 1]))
end
```

```output filename="OUTPUT"
One eraser, added to your cart.
Total: 15 euros
```

Only `order` was imported, so a bare `bill` would be an error. The compiler even tells you how to reach it:

```kex filename="not_imported.kex"
using Shop, only: [order]

main do
  IO.printLine(bill([8, 6]))  # ERROR: undefined function: `bill`. `Shop.bill` is not imported here
end
```

An alias made with `as:` must be longer than one letter, since single capital letters are type parameters (see [Generic types](../types/#generic-types)):

```kex filename="bad_imports.kex"
using Shop, only: [order], except: [bill]  # ERROR: 'only' and 'except' using options are mutually exclusive
using Shop, as: S                        # ERROR: `S` is a type parameter, so it cannot name a module. Give it a longer name
```

> [!TIP]
> **For two or three uses, write the qualified name and import nothing.** When a module is used all over a file, prefer a short `only:` list to a bare `using`: it documents what the file borrows, and a name added to the module later can't silently appear in your code.

### Name collisions

Two bare imports which export the same name are refused, instead of letting the order of the `using` lines decide which function runs. Here our shop and the bakery next door both have a daily special:

```kex filename="collision.kex"
module Shop do
  let special -> String = "notebook"
end

module Bakery do
  let special -> String = "kürtőskalács"
end

using Shop
using Bakery  # ERROR: ambiguous name `special`, imported from both `Shop` and `Bakery`
```

Aliases fix this without giving up the short names:

```kex filename="aliases.kex"
module Shop do
  let special -> String = "notebook"
end

module Bakery do
  let special -> String = "kürtőskalács"
end

using Shop, as: Store
using Bakery, as: Bread

main do
  IO.printLine(Store.special)
  IO.printLine(Bread.special)
end
```

```output filename="OUTPUT"
notebook
kürtőskalács
```

### Where `using` applies

A `using` line covers the rest of the place it is written in. There are three places, from the widest to the narrowest:

- At the top of a file it covers the rest of **that file**.
- At the start of a function body (or anywhere in it) it covers the rest of **that function**.
- `using ... do ... end` covers **just that block**.

```kex filename="scopes.kex"
module Shop do
  let order(item: String) -> String = "One ${item}, added to your cart."
  let bill(prices: [Integer]) -> String = "Total: ${prices.sum} euros"
end

let checkout(prices: [Integer]) -> String do
  using Shop, only: [bill]
  "Thank you! ${bill(prices)}"
end

main do
  IO.printLine(checkout([8, 6]))

  using Shop, only: [order] do
    IO.printLine(order("eraser"))
  end
end
```

```output filename="OUTPUT"
Thank you! Total: 14 euros
One eraser, added to your cart.
```

Outside of `checkout`, `bill` is unknown again, and after the `using ... do` block so is `order`. Put each `using` in the narrowest place that needs it.

A module can have its own `using` lines too. What a module imports is for its own use only: it is not re-exported, so `Newsletter.special` below would be an error.

```kex filename="module_using.kex"
module Shop do
  let special -> String = "notebook"
end

module Newsletter do
  using Shop, only: [special]

  let headline -> String = "This week: ${special} at half price"
end

main do
  IO.printLine(Newsletter.headline)
end
```

```output filename="OUTPUT"
This week: notebook at half price
```

### Types and constructors

Types declared in a module are qualified the same way as functions, and so are their constructors. After importing the type, its constructors can be used bare as well:

```kex filename="shipping.kex"
module Shop do
  type Shipping = Pickup | Standard | Express(Integer)

  let shippingCost(shipping: Shipping) -> Integer do
    match shipping do
      Pickup     => 0
      Standard   => 5
      Express(c) => c
    end
  end
end

main do
  IO.printLine(Shop.shippingCost(Shop.Standard))
  IO.printLine(Shop.shippingCost(Shop.Express(12)))

  let label = match Shop.Pickup do
    Shop.Pickup => "free pickup"
    _           => "delivered"
  end
  IO.printLine(label)

  using Shop, only: [Shipping, shippingCost]
  IO.printLine(shippingCost(Express(20)))
end
```

```output filename="OUTPUT"
5
12
free pickup
20
```

Qualified constructors work in patterns too, as `Shop.Pickup` shows. `using Shop, only: [Shipping]` brings `Pickup`, `Standard` and `Express` along with the type.

## A type and its module

A record, a module and a `make` block can share a name. Each has its own job: the record defines the data, the module holds functions and constants which don't need a value of the type (like constructors), and `make` holds the functions called on a value (see [Records](../records/)):

```kex filename="cart.kex"
record Cart do
  customer : String
  prices   : [Integer] = []
end

module Cart do
  let SHIPPING = 5
  let openFor(customer: String) -> Cart = Cart { customer: customer }
end

make Cart do
  let addItem(price: Integer) -> This = New { prices: [...@prices, price] }
  let total -> Integer = @prices.sum + Cart.SHIPPING
end

main do
  let cart = Cart.openFor("Ada").addItem(8).addItem(6)
  IO.printLine("${cart.customer} pays ${cart.total} euros")
end
```

```output filename="OUTPUT"
Ada pays 19 euros
```

`Cart.openFor` and `Cart.SHIPPING` come from the module, while `addItem` and `total` are called on a `Cart` value. The standard library uses the same pattern: `Integer.parse` lives in the `Integer` module, while `4.even?` is called on an integer.

> [!CAUTION]
> Function names are global in one sense: a function named like a field or another function shadows it in the whole program. Avoid naming your functions after common standard-library functions or modules (`count`, `name`, `File`), even inside a module of your own.

## Modules in files

So far every module lived in the same file as `main`. In a real program each module gets its own file. A file which starts with a `module Name` line, without `do` and `end`, is that module: everything after the line belongs to it.

```kex filename="shop.kex"
module Shop

let catalog -> [String] = ["notebook", "pencil", "eraser"]

let order(item: String) -> String do
  return "Sorry, we don't sell ${item}" if !catalog.contains?(item)
  "One ${item}, that's ${priceOf(item)} euros."
end

private do
  let priceOf(item: String) -> Integer = item.count
end
```

A nested module goes into a directory named after its parent:

```kex filename="shop/delivery.kex"
module Shop.Delivery

let deliveryTime -> String = "two working days"
```

The program next to them finds both by their names:

```kex filename="main.kex"
using Shop
using Shop.Delivery

main do
  IO.printLine(order("pencil"))
  IO.printLine(Shop.order("umbrella"))
  IO.printLine(deliveryTime)
end
```

```output filename="OUTPUT"
One pencil, that's 6 euros.
Sorry, we don't sell umbrella
two working days
```

Run it as usual with `kex main.kex`. The compiler sees `using Shop`, looks for `shop.kex` and loads it; there is no separate list of files to maintain. The file layout of the example is:

```text filename="Layout"
main.kex
shop.kex
shop/
  delivery.kex
```

File names are the module names in [snake case](https://en.wikipedia.org/wiki/Snake_case), and every dot becomes a directory:

| Module | File |
| --- | --- |
| `Shop` | `shop.kex` |
| `OpeningHours` | `opening_hours.kex` |
| `Shop.Delivery` | `shop/delivery.kex` |
| `Net.HTTP.WebSocket` | `net/http/web_socket.kex` |

If no file matches, the `using` line itself is the error:

```kex filename="main.kex"
using Warehouse  # ERROR: module not found in source roots: Warehouse
```

A file without a `module` line, like `main.kex`, can't be imported by other files.

### Source roots

The compiler looks for modules in source roots. By default these are the `lib/` and `src/` directories next to the file you run, if they exist. Only when neither exists does it search the file's own directory, which is how `shop.kex` was found above. `--source-root` adds a directory in front of those, and it can be repeated:

```bash
kex --source-root ../shared main.kex
```

As soon as there is any other root, the file's own directory is no longer searched. If you create a `lib/` folder next to `main.kex`, `shop.kex` and `shop/` have to move into it.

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

Continue with [Strings and binary data](../strings/).
