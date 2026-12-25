---
id: "guide-0-4-0-rc-7-blocks"
title: "Blocks and small DSLs"
description: "Write your own block-taking functions, closures, builders, and resource blocks."
path: "/guide/0.4.0-rc.7/blocks/"
draft: false
template: "page"
---
The [Functions chapter](../functions/) showed you how to hand a block to `map`, `filter` and `each`. This chapter switches sides: you will write the functions that receive blocks. That is how small, readable APIs are built in Kex, from a `twice do ... end` helper to a builder that describes a whole dinner menu. Most examples borrow from planning a dinner party.

## Writing a function that takes a block

A block is just a function value that you write after a call. To accept one, declare a parameter for it and call it like any other function:

```kex filename="twice.kex"
let twice(action: Block<Void>) -> Void do
  action()
  action()
end

main do
  twice do
    IO.printLine("Hip hip, hooray!")
  end
end
```

```output filename="OUTPUT"
Hip hip, hooray!
Hip hip, hooray!
```

`Block<Void>` reads as "a block that takes nothing and returns nothing useful". Inside `twice` the block is an ordinary binding called `action`, and `action()` runs it. Each call runs the code between `do` and `end` once more.

You may have noticed that `twice` is a pure function (`let`), yet the block prints to the screen. The block was written in `main`, and `main` is allowed to have side effects, so the effect belongs to `main`. `twice` only decides *when* the block runs. A pure function that writes an effectful block itself is still refused:

```kex filename="pure_welcome.kex"
let welcomeAll(names: [String]) -> Void do
  names.each { |name| IO.printLine("Welcome, ${name}!") }
  # ERROR: cannot call foul function 'IO.printLine' from pure context
end
```

Making `welcomeAll` a `foul` function fixes it, just like in the [Functions chapter](../functions/).

> [!NOTE]
> Ruby programmers might look for `yield` and `block_given?`. Kex has neither. The block is a normal, named parameter, so you call it by its name, store it, or pass it on to another function, exactly as you would with any other value.

### Handing values to the block

Most blocks want some input. The types the block receives come first in `Block<...>` and the result comes last:

```kex filename="courses.kex"
let courses(count: Integer, action: Block<Integer, Void>) -> Void do
  (1..count).each { |course| action(course) }
end

main do
  courses(3) do |course|
    IO.printLine("Serving course ${course}")
  end
end
```

```output filename="OUTPUT"
Serving course 1
Serving course 2
Serving course 3
```

`courses` calls the block with the number of the current course, and the block receives it as `|course|`.

### Getting a value back

The block's last expression is its result, so the function that calls the block can keep working with it:

```kex filename="shout.kex"
let shout(text: String, decorate: String -> String) -> String do
  decorate(text.upperCase)
end

main do
  IO.printLine(shout("dinner is ready") { |t| "*** ${t} ***" })
  IO.printLine(shout("sit down", { |t| "${t}!" }))

  let framed: String -> String = { |t| "<${t}>" }
  IO.printLine(shout("dessert", framed))
end
```

```output filename="OUTPUT"
*** DINNER IS READY ***
SIT DOWN!
<DESSERT>
```

This time the parameter's type is written as a plain function type, `String -> String`. A block with one parameter fits there just as well, as the section on block types below shows.

The example shows the three ways to pass the same thing: a trailing block after the call, a block inside the parentheses, and a block stored in a binding first.

Block parameters can't carry type annotations: `{ |t: String| ... }` is a syntax error. To pin the type of a stored block, annotate the binding instead, as `framed` does.

### More than one block

Only the last block can trail the call. The others are passed inside the parentheses, and named arguments make it clear which one is which.

```kex filename="choose.kex"
foul choose(ready?: Bool, yes: Block<Void>, no: Block<Void>) -> Void do
  if ready?
    yes()
  else
    no()
  end
end

main do
  choose(true, yes: { IO.printLine("Dinner is served!") }, no: { IO.printLine("Wait a bit") })

  choose(false, { IO.printLine("Dinner is served!") }) do
    IO.printLine("The soup needs ten more minutes")
  end
end
```

```output filename="OUTPUT"
Dinner is served!
The soup needs ten more minutes
```

A block parameter can also have a default, such as `style: String -> String = { |t| t }`, so callers may leave it out.

> [!CAUTION]
> Some short words are keywords and cannot name a parameter. `then`, `next`, `with` and `match` all look like nice block names, but `then: Block<Void>` gives you `expected parameter`. Pick `yes`, `onReady` or a similar name instead.

## Block types

There are several ways to spell the type of a block parameter:

| Spelling | Meaning |
| --- | --- |
| `Block<A>` | A block that takes nothing and returns an `A` |
| `Block<P, A>` | A block handed a `P`, returning an `A` |
| `Block<P, Q, A>` | A block handed a `P` and a `Q`, returning an `A` |
| `P -> A` | A function from `P` to `A`. A one-parameter block fits here, too |
| `Block<[A]>` | A *collecting* block: every line of its body becomes an element of an `[A]` |
| `Block<P, [A]>` | A collecting block that is also handed a `P` |

`Block<P, A>` and `P -> A` accept the same things. You can pass a block, a block stored in a binding, or a named function captured with `~`:

```kex filename="block_types.kex"
let double(n: Integer) -> Integer = n * 2

let applyBlock(n: Integer, step: Block<Integer, Integer>) -> Integer = step(n)
let applyFunction(n: Integer, step: Integer -> Integer) -> Integer = step(n)

main do
  IO.printLine(applyBlock(3, ~double))
  IO.printLine(applyFunction(3, ~double))
  IO.printLine(applyBlock(3) { |n| n + 1 })
  IO.printLine(applyFunction(3) { |n| n + 1 })
end
```

```output filename="OUTPUT"
6
6
4
4
```

The two spellings are different only for collecting blocks, which get their own section later in this chapter. Otherwise pick whichever reads better: `Block<...>` says "this is meant to be written as a block", while `P -> A` says "any function will do".

The compiler checks the shape of the block against the parameter. This example won't compile:

```kex filename="wrong_arity.kex"
let combine(a: Integer, b: Integer, step: Block<Integer, Integer, Integer>) -> Integer = step(a, b)

main do
  IO.printLine(combine(2, 3) { |a, b| a * b })  # fine, prints 6
  IO.printLine(combine(2, 3) do |a|              # ERROR: `combine` expects argument 3 to be
    a                                            # Block<Integer, Integer, Integer>,
  end)                                           # but got Integer -> Integer
end
```

`combine` hands two values to its block, so a block that only takes `|a|` does not fit.

> [!NOTE]
> `() -> A` is the function-type spelling of `Block<A>`, a function that takes no parameters. Use whichever reads better.

## `do ... end` versus `{ }`

Both delimiters create the same kind of block. The convention is braces for one-liners and `do ... end` for anything longer, as shown in the [Functions chapter](../functions/). There is one difference that matters, though: how they attach to a call written without parentheses.

A function call can leave out its parentheses only when a `do` block follows it:

```kex filename="no_parens.kex"
let runTwiceFor(n: Integer, step: Integer -> Integer) -> Integer = step(step(n))

main do
  let quadrupled = runTwiceFor 5 do |x|
    x * 2
  end
  IO.printLine(quadrupled)

  let plusTwo = runTwiceFor(5) { |x| x + 1 }
  IO.printLine(plusTwo)
end
```

```output filename="OUTPUT"
20
7
```

With braces you always need the parentheses. Leave them out, and Kex doesn't read it as a call at all:

```kex filename="surprise.kex"
let runTwiceFor(n: Integer, step: Integer -> Integer) -> Integer = step(step(n))

main do
  let quadrupled = runTwiceFor 5 { |x| x * 2 }  # ERROR: a call's arguments go in parentheses, `runTwiceFor(...)`
  IO.printLine(quadrupled)
end
```

Without a `do` block, the compiler reads `runTwiceFor` as a call with no arguments, and the `5` that follows as the start of something else. A value can't follow a call like that, so it stops and points you at the parentheses. Add them, `runTwiceFor(5) { |x| x * 2 }`, and it works.

The same rule catches `IO.printLine "hello"`: the compiler asks for `printLine(...)` instead of quietly printing an empty line and dropping the text.

When calls are nested, a `do` block belongs to the **outermost** call written without parentheses, just like in Ruby:

```kex filename="outermost.kex"
let label(text: String) -> String = "[${text}]"
let decorate(text: String, style: String -> String) -> String = style(text)

main do
  let shouted = decorate label("dessert") do |t|
    t.upperCase
  end
  IO.printLine(shouted)
end
```

```output filename="OUTPUT"
[DESSERT]
```

Here the block went to `decorate`, so the call is `decorate(label("dessert"), block)`. That was the intention. When it is not, the compiler complains about argument counts. This example won't compile, because the block was meant for `label`:

```kex filename="outermost_wrong.kex"
let label(text: String, style: String -> String) -> String = "[${style(text)}]"
let decorate(text: String) -> String = "~${text}~"

main do
  let shouted = decorate label("dessert") do |t|  # ERROR: `label` expects 2 argument(s), got 1
    t.upperCase                                # ERROR: `decorate` expects 1 argument(s), got 2
  end
  IO.printLine(shouted)
end
```

Adding parentheses around the inner call settles it: `decorate(label("dessert") { |t| t.upperCase })` gives `label` its block and prints `~[DESSERT]~`.

> [!TIP]
> **Use parentheses unless the call reads like a sentence.** Paren-less calls are great for DSL-style code such as `menu "Ada" do ... end`. For everything else, `f(x) { ... }` is never ambiguous.

## Closures

A block can use the bindings that were visible where it was written. We call such a function a [closure](https://en.wikipedia.org/wiki/Closure_(computer_programming)). A function can even build closures and return them:

```kex filename="greeters.kex"
let makeGreeter(greeting: String) -> (String -> String) do
  return { |name| "${greeting}, ${name}!" }
end

main do
  let hello = makeGreeter("Hello")
  let hola = makeGreeter("Hola")

  IO.printLine(hello("Ada"))
  IO.printLine(hola("José"))
end
```

```output filename="OUTPUT"
Hello, Ada!
Hola, José!
```

`makeGreeter` returned long ago, but each block still remembers the `greeting` it was created with.

### Closures capture values

What a closure captures is the *value* of a binding at the moment the closure was created, not the binding itself. This matters for `var`s:

```kex filename="snapshot.kex"
main do
  var guests = 10
  let headcount = { guests }
  guests = 20

  IO.printLine(headcount())
  IO.printLine(guests)
end
```

```output filename="OUTPUT"
10
20
```

`headcount` was created when there were 10 guests, and that is the number it keeps returning.

### Updating variables from a block

There is one exception, and it makes ordinary loops pleasant to write. A block written *directly* as the argument of a call may reassign the variables of the code around it, and the changes are visible after the call returns:

```kex filename="tally.kex"
let twice(action: Block<Void>) -> Void do
  action()
  action()
end

main do
  var total = 0
  [1, 2, 3].each { |n| total += n }
  IO.printLine(total)

  var plates = 0
  twice do
    plates += 1
  end
  IO.printLine(plates)
end
```

```output filename="OUTPUT"
6
2
```

This works with the standard library's functions and with your own (`twice`) alike. A block stored in a binding first is a different story: it works on copies, so its reassignments would be lost. Rather than let that happen quietly, the compiler refuses it:

```kex filename="lost_update.kex"
main do
  var plates = 0
  let addPlate = { plates += 1 }  # ERROR: this assigns `plates`, a `var` from outside the block, and the change would be lost
  addPlate()
  addPlate()
  IO.printLine(plates)
end
```

The full message also says what to do: have the block return the new value, and assign it where the `var` lives.

```kex filename="plates.kex"
main do
  var plates = 0
  let addPlate = { |n| n + 1 }
  plates = addPlate(plates)
  plates = addPlate(plates)
  IO.printLine(plates)
end
```

```output filename="OUTPUT"
2
```

For the same reason, a counter in the style of JavaScript doesn't compile:

```kex filename="counter.kex"
let makeCounter -> Block<Integer> do
  var n = 0
  return do
    n += 1  # ERROR: this assigns `n`, a `var` from outside the block
    n
  end
end

main do
  let tick = makeCounter
  IO.printLine(tick())
  IO.printLine(tick())
end
```

Each call would start again from the captured `n = 0` and return `1` forever, so Kex stops you before you rely on it.

> [!TIP]
> **Keep state where it is visible.** Accumulate with an inline block or, better, with `reduce`: `[1, 2, 3].reduce(0) { |sum, n| sum + n }`. When state really has to live between calls, give it its own process (see [Processes](../processes/)).

## Returning from a block

`return` inside a block leaves the *function the block was written in*, not just the block. This makes early exits from loops very natural:

```kex filename="first_over.kex"
firstOver : [Integer] -> Integer -> Integer?
let firstOver(items, limit) do
  items.each do |item|
    return Just(item) if item > limit
  end
  None
end

main do
  IO.inspect(firstOver([1, 20, 3, 40], 10))
  IO.inspect(firstOver([1, 2], 10))
end
```

```output filename="OUTPUT"
Just(20) : Optional<Integer>
None : Optional
```

As soon as `20` turns up, `return` leaves `firstOver` with `Just(20)`, and `each` never looks at `3` or `40`. Ruby works the same way; in JavaScript, a `return` inside `forEach` would only leave the callback.

A block that is returned and called later has no function left to leave. In that case `return` simply gives the block's value:

```kex filename="classifier.kex"
let classifier(limit: Integer) -> (Integer -> String) do
  let classify = do |n|
    return "over" if n > limit
    "under"
  end
  return classify
end

main do
  IO.printLine([1, 7].map(classifier(3)))
end
```

```output filename="OUTPUT"
["under", "over"]
```

The other exception is a block's own `rescue return value`, which you saw in the [Errors](../errors/#failing-inside-a-block) chapter: it is the fallback value of that one block call, and the function around it carries on.

### Failing inside a block

A block is a function boundary for `.try`, too. As the [Errors](../errors/#failing-inside-a-block) chapter showed, a failing `.try` inside a block makes the failure *the block's* result instead of leaving the function around it, and a block can have a `rescue` of its own. That is why `map` with a `.try` inside gives you a list of results, one for each element.

`each`, and any function that takes a `Block<Void>` or another block returning `Void`, throws the block's result away. The failure would vanish with it, so the compiler refuses a `.try` that can fail there:

```kex filename="lost_failure.kex"
main do
  ["1", "x"].each do |text|
    IO.printLine(Integer.parse(text).try)  # ERROR: `.try` can fail, and the result of this block is thrown away
  end
end
```

Handle the failure inside the block, here with a `rescue`:

```kex filename="kept_failure.kex"
main do
  ["1", "x"].each do |text|
    IO.printLine(Integer.parse(text).try)
  rescue
    _ => IO.printLine("skipped ${text}")
  end
end
```

```output filename="OUTPUT"
1
skipped x
```

### No `break` or `next` in blocks

`break` and `next` belong to `while` and `loop` (see [Syntax and control flow](../syntax/)). A block is a function, so they are not allowed inside one. This example won't compile:

```kex filename="break_in_block.kex"
main do
  [1, 2, 3].each do |n|
    break if n == 2  # ERROR: 'break' cannot be used inside a closure
    next if n == 1   # ERROR: 'next' cannot be used inside a closure
    IO.printLine(n)
  end
end
```

Usually there is a collection function that says what you mean better anyway:

```kex filename="instead_of_break.kex"
main do
  let rsvps = [5, 4, 3, 0, 2]

  rsvps.takeWhile { |n| n > 0 }.each { |n| IO.printLine(n) }  # instead of break
  IO.printLine(rsvps.filter { |n| n.even? })                  # instead of next
end
```

```output filename="OUTPUT"
5
4
3
[4, 0, 2]
```

## Shorthands: `&.` and `~`

When a block does nothing but call one function, Kex has two shorter spellings. `&.name` calls `name` on the block's argument, while `~name` passes the argument to a named function:

```kex filename="shorthands.kex"
record Guest do
  name : String
  age  : Integer
end

let greet(guest: Guest, greeting: String) -> String = "${greeting}, ${guest.name}!"

main do
  let guests = [
    Guest { name: "Ada", age: 36 },
    Guest { name: "José", age: 17 },
    Guest { name: "Chloé", age: 52 }
  ]

  IO.printLine(guests.map(&.name))                  # { |g| g.name }
  IO.printLine(guests.sortBy(&.age).map(&.name))
  IO.printLine(guests.map(&.name.upperCase))        # chains work, too
  IO.printLine(guests.map(&.greet("Hello")))        # and arguments
  IO.printLine(guests.map(&.age).map(~(+)(1)))      # { |age| age + 1 }
  guests.map(&.name).each(~IO.printLine)            # { |name| IO.printLine(name) }
end
```

```output filename="OUTPUT"
["Ada", "José", "Chloé"]
["José", "Ada", "Chloé"]
["ADA", "JOSÉ", "CHLOÉ"]
["Hello, Ada!", "Hello, José!", "Hello, Chloé!"]
[37, 18, 53]
Ada
José
Chloé
```

Thanks to UFCS, `&.greet("Hello")` works for your own functions exactly as `&.upperCase` does for the standard library's.

If you come from Ruby, your fingers will type some spellings that Kex rejects. The compiler tells you what to write instead:

| You wrote | Compiler says | Write instead |
| --- | --- | --- |
| `map(&double)` | `` `&double` is no longer valid: write `~double` to capture a named function ('&' is receiver shorthand only, as in `&.size`) `` | `map(~double)` |
| `reduce(0, &.+)` | `` `&.+` is not valid: write `~(+)` to capture an operator `` | `reduce(0, ~(+))` |
| `map(&:to_s)` | `` expected '.' after '&': '&' is receiver shorthand, as in `&.size` `` | `map(&.to(String).or(""))` |
| `map(~Just)` | `expected function name or operator after '~'` | a full block (see below) |

`~` captures functions and operators, but not constructors such as `Just`. For those, write the block out in full: `map { |n| Just(n) }`.

## Collecting blocks

So far a block returned its last expression. When a parameter's type is `Block<[A]>`, the block works differently: **every line of its body becomes an element of the result list**. This is what makes builder-style APIs possible:

```kex filename="shopping.kex"
shoppingList : Block<[String]> -> [String]
let shoppingList(items) = items()

lastItem : Block<String> -> String
let lastItem(items) = items()

main do
  let list = shoppingList do
    "yogurt"
    "bread"
    "scones"
  end
  IO.printLine(list)

  let single = lastItem do
    "yogurt"
    "bread"
  end
  IO.printLine(single)
end
```

```output filename="OUTPUT"
["yogurt", "bread", "scones"]
bread
```

The two blocks look the same, but `shoppingList` collected every line, while `lastItem` kept only the last one. The parameter's declared type decides. If you write a function like this for others, say so in its documentation, since readers can't tell it from the call site.

### Guards and spreads

A collecting block can leave out a line with a trailing `if`, and it can insert a whole list with the spread operator `...`:

```kex filename="shopping_guards.kex"
let shoppingList(items: Block<[String]>) -> [String] = items()

main do
  let guestsComing = true
  let snacks = ["chips", "scones"]

  let list = shoppingList do
    "yogurt"
    "bread"
    ...snacks
    "extra yogurt" if guestsComing
    "salad" if false
  end
  IO.printLine(list)

  let nothing = shoppingList do
  end
  IO.printLine(nothing)
end
```

```output filename="OUTPUT"
["yogurt", "bread", "chips", "scones", "extra yogurt"]
[]
```

`...snacks` inserted `"chips"` and `"scones"` one by one. The guard on `"extra yogurt"` held, so it made the list, while the salad stayed at the shop (sorry). An empty block gives an empty list.

Since every line is an element, a `let` inside a collecting block is an element too, and a useless one. This example won't compile:

```kex filename="let_in_collecting.kex"
let shoppingList(items: Block<[String]>) -> [String] = items()

main do
  let list = shoppingList do
    "bread"
    let guests = 6  # ERROR: type mismatch: expected String, got Void
    "${guests} eggs"
  end
  IO.printLine(list)
end
```

Compute the values before the block instead:

```kex filename="let_before_collecting.kex"
let shoppingList(items: Block<[String]>) -> [String] = items()

main do
  let guests = 6
  let list = shoppingList do
    "bread"
    "${guests} eggs"
    "${guests * 100} g flour"
  end
  IO.printLine(list)
end
```

```output filename="OUTPUT"
["bread", "6 eggs", "600 g flour"]
```

### Builder blocks

A collecting block can also receive a value, with `Block<P, [A]>`. The function hands the block a *builder*, whose functions produce the elements. This keeps the builder's vocabulary out of the global namespace: `starter` and `dessert` only make sense on a `MenuBuilder`.

```kex filename="menu.kex"
record Dish do
  name   : String
  course : String
end

record MenuBuilder do
  host : String
end

make MenuBuilder do
  let starter(name: String) -> Dish = Dish { name: name, course: "starter" }
  let mainCourse(name: String) -> Dish = Dish { name: name, course: "main course" }
  let dessert(name: String) -> Dish = Dish { name: name, course: "dessert" }
end

let menu(host: String, dishes: Block<MenuBuilder, [Dish]>) -> [Dish] do
  dishes(MenuBuilder { host: host })
end

main do
  let vegetarian = false

  let dinner = menu "Ada" do |m|
    m.starter("bruschetta")
    m.mainCourse("lasagne") if !vegetarian
    m.mainCourse("risotto") if vegetarian
    m.dessert("tiramisu")
  end

  dinner.each do |dish|
    IO.printLine("${dish.course}: ${dish.name}")
  end
end
```

```output filename="OUTPUT"
starter: bruschetta
main course: lasagne
dessert: tiramisu
```

Guards and spreads work exactly as before. Notice also that `menu "Ada" do |m| ... end` left out the parentheses, which is where paren-less calls shine.

> [!TIP]
> **Keep builders pure.** `menu` only *describes* the dinner as a list of `Dish` records. Printing it, saving it or sending it to the kitchen is a separate, `foul` step. Plain data is easy to test, inspect and render in more than one way.

## Resource blocks

Some resources must be released when you are done with them: an open file has to be closed. A function that takes a block can do the opening and the closing for you, so the call site can't forget either. `FS.File.open` has such a form:

```kex filename="stdlib"
# Under FS.File:
open : FilePath -> FileMode.Write -> (FileHandle<CannotRead, CanWrite> -> A) -> Result<A, FileError>
open : FilePath -> FileMode.Read -> (FileHandle<CanRead, CannotWrite> -> A) -> Result<A, FileError>
```

Ignore the handle's type parameters for now (the [IO chapter](../io/) explains them); what matters is the last parameter, a function from the handle to any `A`, and the `Result<A, FileError>` it returns.

It opens the file, runs the block with the handle, closes the handle and returns the block's value wrapped in `Ok`:

```kex filename="guests.kex"
main do
  let written = FS.File.open("guests.txt", FS.Write) do |file|
    file.printLine("Ada")
    file.printLine("José")
    "two guests written"
  end
  IO.printLine(written)

  let count = FS.File.open("guests.txt", FS.Read) do |file|
    file.read.or("").lines.count
  end
  IO.printLine(count)

  let missing = FS.File.open("nobody.txt", FS.Read) do |file|
    file.read.or("")
  end
  IO.printLine(missing)

  FS.File.delete("guests.txt")
end
```

```output filename="OUTPUT"
two guests written
2
Error(OpenFailed("nobody.txt", NotFound))
```

When the file cannot be opened, the block never runs and you get the `Error` instead. The [IO chapter](../io/) covers files in more detail.

> [!NOTE]
> `FS.File.open` closes the handle only when the block returns normally. Since a failing `.try` inside the block makes the failure the block's *value*, that covers ordinary errors as well. A `return` inside the block leaves the function around it and skips the closing, so let the block end with its value instead. A fault inside the block (a `die`, a failed pattern binding) stops the program before the handle is closed.

### Writing your own

The same "before, the block, after" shape is easy to write yourself. A generic `A` lets the wrapper return whatever the block returns:

```kex filename="announced.kex"
foul announced(title: String, body: Block<A>) -> A do
  IO.printLine("--- ${title} begins ---")
  let result = body()
  IO.printLine("--- ${title} ends ---")
  result
end

main do
  let guests = announced("Guest count") do
    IO.printLine("counting heads...")
    12
  end
  IO.printLine("We have ${guests} guests")

  let parsed = announced("Parsing") do
    Integer.parse("twelve").try
  end
  IO.printLine(parsed.ok?)
end
```

```output filename="OUTPUT"
--- Guest count begins ---
counting heads...
--- Guest count ends ---
We have 12 guests
--- Parsing begins ---
--- Parsing ends ---
false
```

The second call shows why this works well in Kex: there are no exceptions, so a failure inside the block comes back as a value, and the "ends" line still runs. (Only a `return` in the block would skip it, since that leaves the function around the call.) `announced` is `foul` because it prints. A wrapper that only reshapes values can stay pure.

Blocks get you a long way towards a small DSL with nothing but ordinary functions. One more block helps keep a DSL's names tidy: `using Module do ... end` brings a module's names into scope for that block only, as the [Modules](../modules/#where-using-applies) chapter will show. When parts of such a DSL are known before the program runs, Kex can even compute them while compiling; [Compile-time programming](../compiled/) shows how.

Continue with [Effects and local state](../effects/).
