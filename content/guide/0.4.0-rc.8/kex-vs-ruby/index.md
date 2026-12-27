---
id: "guide-0-4-0-rc-8-kex-vs-ruby"
title: "Kex vs Ruby"
description: "Kex borrowed Ruby's look; this page shows where the meaning changes: bindings, blocks, mutation, nil, exceptions, classes, and effects."
path: "/guide/0.4.0-rc.8/kex-vs-ruby/"
draft: false
template: "page"
---
If you know [Ruby](https://en.wikipedia.org/wiki/Ruby_(programming_language)), Kex will look friendly from the first line. There are `do ... end` blocks, predicates ending with `?`, a `!` suffix, chained calls like `list.filter { |n| n.even? }.map { |n| n * 10 }` and even `rescue`. That is on purpose: Ruby's syntax is pleasant to read, and Kex wanted to keep that.

Underneath, however, Kex is a statically typed functional language. There are no objects or classes, values never change, there is no `nil`, and functions which print to the screen have to say so. Code that looks the same as it would in Ruby can be semantically completely different, so this page goes through the places where your Ruby instincts will help you and where they will lead you astray. Each section shows the Ruby version first, then the Kex version, then what changed and why.

The comparison targets Kex 0.4.0 and plain Ruby 4.0, without Rails, the Sorbet type checker or RBS signatures (a signature format, checked by tools like Steep).

## At a glance

| Ruby | Kex | Notes |
| --- | --- | --- |
| `name = "Ada"` | `let name = "Ada"` | Immutable; use `var` for a binding you reassign |
| `def shout(text) ... end` | `let shout(text: String) = ...` | `foul` instead of `let` for side effects |
| `puts x` | `IO.printLine(x)` | Parentheses are required for arguments |
| `"#{x}"` | `"${x}"` | Interpolation |
| `select`, `inject`, `include?` | `filter`, `reduce`, `contains?` | Same idea, other names |
| `&:even?` | `&.even?` | Receiver shorthand |
| `method(:shout)` | `~shout` | Pass a named function |
| `elsif`, `unless` | `elif`, `if !` | No `unless` |
| `cond ? a : b` | `cond then a else b` | See [Syntax](../syntax/) |
| `case x when ...` | `match x do ... end` | Arms use `=>` |
| `nil` | `None` inside an `Optional` | See [Optional](../types/optional/) |
| `raise`, `begin`/`rescue` | `Result`, `.try`, `rescue` | Errors are values |
| `class` with `attr_reader` | `record` and `make` | See [Records](../records/) |
| `include Comparable` | `make X, implement: Comparable` | See [Traits](../traits/) |
| `:symbol` | `:atom` | Same idea, inherited from Erlang |

## Functions instead of methods

A Ruby method lives on an object, and parentheses are optional:

```ruby
def shout(text)
  "#{text.upcase}!"
end

def adult?(age)
  age >= 18
end

puts shout("Ada")
puts adult?(36)
```

In Kex a function lives on its own, takes typed parameters, and calls need parentheses:

```kex
let shout(text: String) -> String = "${text.upperCase}!"
let adult?(age: Integer) -> Bool = age >= 18

main do
  let name = "Ada"
  IO.printLine(shout(name))
  IO.printLine(name.shout)
  IO.printLine(adult?(36))
end
```

```output filename="OUTPUT"
ADA!
ADA!
true
```

The second line is the interesting one. `name.shout` looks like calling a method on a string, but in Kex strings have no methods at all: the value before the dot just becomes the first argument, so `name.shout` and `shout(name)` are the same call. This is [UFCS](../functions/), and it is why Kex can have Ruby-style chains without any classes. You can't monkey-patch `String`, but you never need to: any function whose first parameter is a `String` can be called with a dot. `adult?` follows the same predicate convention as Ruby: a function returning `Bool` ends with `?`. The compiler doesn't insist on it, but the whole standard library follows it.

> [!NOTE]
> Functions without parameters are written and called without parentheses, as in `let greeting -> String = "hello"` and `IO.printLine(greeting)`. Functions with parameters always need them, so there is no `puts x` style call.

## Bindings and mutation

This is the major trap. Ruby variables are references to objects, and most objects can change in place:

```ruby
items = [1, 2]
earlier = items
items.push(3)
p items    # => [1, 2, 3]
p earlier  # => [1, 2, 3], the same array
```

Kex code that looks just like it behaves differently:

```kex
main do
  var items = [1, 2]
  let earlier = items
  items.push!(3)
  IO.printLine(items)
  IO.printLine(earlier)
end
```

```output filename="OUTPUT"
[1, 2, 3]
[1, 2]
```

Kex values are immutable, so there is no array that both names could share. `push!` builds a new list and rebinds `items` to it, while `earlier` still holds the old list. That is all the `!` suffix means in Kex: "call this function and assign the result back to the receiver". It only works on a `var`, so `push!` on a `let` binding is an error (`cannot use '!' on immutable binding`), while `push` without the `!` just returns a new list and leaves the binding alone.

In Ruby `!` is a naming convention and every method decides what it means; `sort!` and `save!` have very little in common. In Kex it is a language rule, which means you can read `x.something!(...)` the same way everywhere.

> [!TIP]
> **Prefer `let`.** Reach for `var` only when an algorithm is clearer with a changing binding. Since a `var` is local to its function, it can't cause the "who changed my array?" bugs that shared mutable objects can.

## Blocks

Blocks are probably the part that will feel most at home:

```ruby
words = ["pear", "fig", "apple"]
p words.select { |w| w.length > 3 }
p words.map(&:upcase)
p words.inject(0) { |sum, w| sum + w.length }
words.each_with_index do |w, i|
  puts "#{i}: #{w}"
end
```

The Kex version has the same shape, with a few renamed functions:

```kex
let wordLength(word: String) -> Integer = word.count

main do
  let words = ["pear", "fig", "apple"]
  IO.printLine(words.filter { |w| w.count > 3 })
  IO.printLine(words.map(&.upperCase))
  IO.printLine(words.map(~wordLength))
  IO.printLine(words.reduce(0) { |sum, w| sum + w.count })
  words.mapIndexed { |w, i| "${i}: ${w}" }.each do |line|
    IO.printLine(line)
  end
end
```

```output filename="OUTPUT"
["pear", "apple"]
["PEAR", "FIG", "APPLE"]
[4, 3, 5]
12
0: pear
1: fig
2: apple
```

`{ }` and `do ... end` mean the same thing, and the convention is the same as in Ruby: braces for one-liners, `do ... end` for longer blocks. `&.upperCase` is the equivalent of `&:upcase`. There is no symbol-to-proc conversion: `&.` simply calls `upperCase` on each element. `~wordLength` passes a named function, like `method(:word_length)`.

The big difference is what a block is. In Ruby a block is a special, invisible argument that you `yield` to, unless the method captures it with `&block`. In Kex it is an ordinary function value with a type, so a function that takes a block simply declares a parameter for it, as shown in [Blocks and lambdas](../functions/). There is no `yield` and no `block_given?`, and procs and lambdas are not two different things. One Ruby habit does carry over: `return` inside a block passed to `each` returns from the surrounding function, just like it would from a Ruby method.

## nil and Optional

In Ruby, a missing value is `nil`, and the safe navigation operator helps you get through a chain of them:

```ruby
EMAILS = { "ada" => "ada@example.com" }

def domain_of(user)
  EMAILS[user]&.split("@")&.last || "unknown"
end

puts domain_of("ada")
puts domain_of("bob")
```

Kex has no `nil` at all. A value which might be missing has an [Optional](../types/optional/) type, `String?`, holding either `Just(value)` or `None`:

```kex
let emails = { "ada": "ada@example.com" }

let domainOf(user: String) -> String do
  emails.get(user).into { |email| email.split("@").last }.or("unknown")
end

main do
  IO.printLine(domainOf("ada"))
  IO.printLine(domainOf("bob"))
end
```

```output filename="OUTPUT"
example.com
unknown
```

`emails.get` returns a `String?`, and `split("@").last` returns another one (a list can be empty), so `into` chains the two, much like `&.` does. `.or("unknown")` is the `|| "unknown"` at the end.

The difference is that the compiler knows about it. In Ruby, forgetting a single `&.` gives you a `NoMethodError` on `nil` at runtime. In Kex, `emails.get(user).split("@")` doesn't compile, because `split` doesn't work on a `String?`, so you have to decide what happens to the missing case before the program ever runs. There is also no truthiness: `if user` doesn't compile. Write `if let Just(u) = user`, or check `user.set?`.

## Exceptions and Result

Ruby signals failure by raising an exception, and the caller may or may not rescue it:

```ruby
class Unrealistic < StandardError; end

def parse_age(text)
  age = Integer(text)
  raise Unrealistic, "#{age} is a bit much" if age > 150
  age
end

["36", "many", "200"].each do |text|
  puts "#{parse_age(text)} years"
rescue ArgumentError
  puts "'#{text}' is not a number"
rescue Unrealistic => e
  puts e.message
end
```

Kex has no exceptions to raise. (A bug like dividing by zero still stops the running process, but that is a [fault](../errors/), and you can't `rescue` it.) A function which can fail says so in its return type, `Integer or! AgeProblem`, a [Result](../types/result/) which holds either `Ok(value)` or `Error(reason)`:

```kex
type AgeProblem = NotANumber(String) | Unrealistic(Integer)

let parseAge(text: String) -> Integer or! AgeProblem do
  let age = Integer.parse(text).try
  return Error(Unrealistic(age)) if age > 150
  return Ok(age)
rescue return Error(NotANumber(text))
end

foul reportAge(text: String) -> Void do
  match parseAge(text) do
    Ok(age)               => IO.printLine("${age} years")
    Error(NotANumber(t))  => IO.printLine("'${t}' is not a number")
    Error(Unrealistic(n)) => IO.printLine("${n} is a bit much")
  end
end

main do
  ["36", "many", "200"].each(~reportAge)
end
```

```output filename="OUTPUT"
36 years
'many' is not a number
200 is a bit much
```

`rescue` survived, but it means something smaller. `.try` unwraps the result of `Integer.parse`, and if parsing failed, the function continues in its `rescue` section, which returns a proper `Error`. Unlike in Ruby, that section can only read the function's parameters, not variables like `age`, since the failure may have come before they got a value. There is no `raise`, no `begin` and no exception class hierarchy; the possible errors are an ordinary sum type, and the `match` in `reportAge` has to cover all of them. Forget one, and the compiler tells you.

Why so strict? An exception is an invisible extra return path: nothing in `parse_age`'s signature tells you it can raise, or what. With `Result`, the failure is part of the contract, and the [Errors](../errors/) chapter shows the tools that keep this from becoming verbose.

## Classes and records

A small Ruby class with some state and behavior:

```ruby
class Customer
  attr_reader :name, :visits

  def initialize(name, visits = 0)
    @name = name
    @visits = visits
  end

  def greeting = "Hello, #{@name}!"
  def visit = Customer.new(@name, @visits + 1)
end

customer = Customer.new("Ada")
puts customer.greeting
puts customer.visit.visit.visits
```

Kex separates the data from the functions working on it. A `record` declares the fields, and a `make` block adds functions to it:

```kex
record Customer do
  name : String
  visits : Integer = 0
end

make Customer do
  let greeting -> String = "Hello, ${@name}!"
  let visit -> Customer = New { visits: @visits + 1 }
end

main do
  let customer = Customer { name: "Ada" }
  let returning = customer.visit.visit
  IO.printLine(customer.greeting)
  IO.printLine(customer.visits)
  IO.printLine(returning.visits)
end
```

```output filename="OUTPUT"
Hello, Ada!
0
2
```

Some of this will look very familiar: `@name` reads a field, as it does in Ruby. But a record is not an object. It has no identity and no hidden state, it can't change, and `New { visits: ... }` returns a copy with one field changed. That is why `customer.visits` is still `0` after the two visits. Default values replace most of `initialize`, and there is no inheritance; shared behavior goes into traits instead. The [Records chapter](../records/) also shows how to put named constructors into a module.

## Mixins and traits

Ruby's `Comparable` mixin gives a class `<`, `>`, `clamp` and friends in exchange for a `<=>` method:

```ruby
class Grade
  include Comparable
  attr_reader :level

  def initialize(level) = @level = level
  def <=>(other) = level <=> other.level
end

junior = Grade.new(1)
senior = Grade.new(3)
p junior < senior                             # => true
p senior.clamp(junior, Grade.new(2)).level    # => 2
```

Kex has the same idea with the same name. `Comparable` is a [trait](../traits/), and implementing its `compare` function gives you the rest:

```kex
record Grade do
  level : Integer
end

make Grade, implement: Comparable do
  let compare(other: Grade) -> Ordering = @level.compare(other.level)
end

main do
  let junior = Grade { level: 1 }
  let senior = Grade { level: 3 }
  IO.printLine(junior < senior)
  IO.printLine(senior.clamp(junior, Grade { level: 2 }))
  IO.printLine([senior, junior].sort)
end
```

```output filename="OUTPUT"
true
Grade { level: 2 }
[Grade { level: 1 }, Grade { level: 3 }]
```

Instead of `-1`, `0` and `1`, `compare` returns an `Ordering`: `Less`, `Equal` or `Greater`. As in Ruby, `==` comes from it too: two grades are equal when they compare `Equal`. The main difference from a mixin is that the compiler checks the contract. If `Grade` forgot to define `compare`, or defined it with the wrong types, the program wouldn't compile, whereas Ruby would only find out when `<` is first called.

## Side effects

Ruby doesn't care where you print:

```ruby
LineItem = Struct.new(:label, :price)

def print_receipt(items)
  items.each { |item| puts "#{item.label}: #{item.price}" }
  puts "Total: #{items.sum(&:price)}"
end

print_receipt([LineItem.new("tea", 3), LineItem.new("cake", 5)])
```

Kex does. A function which prints, reads a file or talks to the network is defined with `foul` instead of `let`, and pure functions can't call it:

```kex
record LineItem do
  label : String
  price : Integer
end

let receiptTotal(items: [LineItem]) = items.map(&.price).sum

foul printReceipt(items: [LineItem]) -> Void do
  items.each { |item| IO.printLine("${item.label}: ${item.price}") }
  IO.printLine("Total: ${receiptTotal(items)}")
end

main do
  printReceipt([LineItem { label: "tea", price: 3 }, LineItem { label: "cake", price: 5 }])
end
```

```output filename="OUTPUT"
tea: 3
cake: 5
Total: 8
```

The calculation went into the pure `receiptTotal`, and only the printing stayed in the `foul` function. When you read a `let` function in Kex, you know that it doesn't call anything marked `foul`, no matter how deep its calls go: no log lines, no emails, no database. Two things are not covered: `IO.inspect`, a debugging aid that is allowed everywhere, and direct calls to Erlang through the `BEAM.` namespace, which the compiler can't check. The [Side effects section](../functions/#side-effects) explains the rules, and the [Effects and local state](../effects/) chapter shows how to swap out effectful services in tests without mocking libraries.

## Types

Ruby is dynamically typed, and duck typing is the norm: if it has the method, it works. Kex is statically typed, so every program is checked before it runs, but inference keeps most of the annotations away:

```kex
main do
  let words = ["pear", "fig"]
  let lengths = words.map(&.count)
  IO.printLine(lengths.sum)
end
```

```output filename="OUTPUT"
7
```

None of the bindings above need a type: `words` is a `[String]`, `lengths` is an `[Integer]`. Function parameters are where you usually write types, because those are the contract that callers rely on. The [Types chapter](../types/) shows sum types, generics and distinct types, which replace a lot of the runtime checks a careful Ruby program would do by hand.

## Concurrency

Ruby has threads (with a global lock in CRuby), fibers and Ractors. Kex runs on the BEAM, the virtual machine of Erlang and Elixir, so its concurrency model is theirs: lightweight processes, up to about a million at once with the default settings, which share no memory and communicate through messages. State that would live in a mutable object shared between threads lives in a process instead. Read [Processes and tasks](../processes/) and [Typed servers](../servers/) when you get there.

## Where Ruby is stronger

To be fair about it:

- **Metaprogramming.** `method_missing`, `define_method`, open classes and DSLs that bend the language. Kex has [compile-time programming](../compiled/) and [block-based builders](../blocks/), but nothing as dynamic, on purpose.
- **The ecosystem.** Rails, decades of gems, and a huge community. Kex is pre-1.0, and a Ruby gem is not a Kex package.
- **Getting started quickly.** A Ruby script needs no types, no `main` and no decisions about effects. For a quick one-off script, that freedom is hard to beat.

In exchange, Kex catches `nil` errors, missing cases and accidental mutation before the program runs, and it gives you the BEAM's concurrency for free.

Continue with [Syntax and control flow](../syntax/), [Functions and blocks](../functions/), [Records](../records/) or [Errors](../errors/).
