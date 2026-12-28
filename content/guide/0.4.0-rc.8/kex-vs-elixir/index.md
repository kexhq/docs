---
id: "guide-0-4-0-rc-8-kex-vs-elixir"
title: "Kex vs Elixir"
description: "Two languages on the same VM: what carries over from Elixir, and how Kex differs in bindings, pipelines, types, effects, and servers."
path: "/guide/0.4.0-rc.8/kex-vs-elixir/"
draft: false
template: "page"
---
[Elixir](https://en.wikipedia.org/wiki/Elixir_(programming_language)) and Kex are close relatives. Both run on the BEAM, both have immutable data, pattern matching, atoms and lightweight processes, and both took a good look at Ruby's syntax before deciding how code should read. If you know Elixir, you already know the hard part of Kex: thinking in processes and messages.

Where the two differ is mostly in what you tell the compiler. Elixir infers types from ordinary code, while in Kex you declare them, so a message, a result or a struct field has a declared shape that is checked before the program runs. Kex also separates pure functions from effectful ones, and a GenServer's protocol is declared instead of being a convention between `handle_call` clauses and wrapper functions. This page goes topic by topic: the Elixir version first, then the Kex version, then what changed and why.

The comparison targets Kex 0.4.0 and Elixir 1.20.

## At a glance

| Elixir | Kex | Notes |
| --- | --- | --- |
| `x = 1` (rebinding allowed) | `let x = 1` (no rebinding) | `var` for a binding you reassign |
| `def name(args)` in a module | `let name(args)` or `foul name(args)` | `foul` marks side effects |
| `def f(n) when n < 0` | `match` arm `n when n < 0 => ...` | Guards live only in `match` arms, not in clauses or `receive` |
| The pipe operator | `value.f(arg)` | The first-argument rule is the same |
| `fn x -> x * 2 end` | A block with one parameter `x` | See [Blocks](../functions/) |
| `&String.upcase/1` | `~upperCase` or `&.upperCase` | Kex's `&` means something else |
| `f.(x)` | `f(x)` | No dot to call a lambda |
| `case`, `with` | `match`, `.try` | See [Pattern matching](../patterns/) |
| `{:ok, v}`, `{:error, r}` | `Ok(v)`, `Error(r)` | A typed `Result` |
| `nil` | `None` inside an `Optional` | No truthiness |
| `%User{name: "Ada"}` | `User { name: "Ada" }` | Records |
| `defprotocol` / `defimpl` | `trait` / `make ..., implement:` | See [Traits](../traits/) |
| `spawn`, `send`, `receive` | `spawn`, `.send`, `receive` | Typed with `Process<Message>` |
| `GenServer` | `serving` | See [Typed servers](../servers/) |
| Macros | `compiled do ... end` | See [Compile-time programming](../compiled/) |
| `:atom` | `:atom` | The same atoms |

## Bindings

Elixir values are immutable, but a name can be rebound:

```elixir
count = 1
count = count + 1
IO.puts(count)
```

In Kex, a `let` binding can't be rebound at all. `let count = count + 1` fails with `cannot redeclare immutable binding: count`. If you really want a changing binding, you say so with `var`:

```kex
main do
  var count = 1
  count = count + 1
  IO.printLine(count)
end
```

```output filename="OUTPUT"
2
```

The value `1` didn't change in either language; only the name points somewhere else. Kex just wants you to decide upfront which names may do that, so a reader knows that a `let` binding means the same thing in every line below it. There is no pin operator `^` either. A `let` pattern can't rebind an existing name, and a lowercase name in a `match` pattern always binds a new name that matches anything. To compare with a value you already have, use a guard: `x when x == expected =>`. Only a constant, whose name is capitalized, is compared directly: `LIMIT =>` matches the value of `LIMIT`.

## Functions and clauses

Elixir functions live in modules and are often written as several clauses with guards:

```elixir
defmodule Sizes do
  def size_of(0), do: "zero"
  def size_of(n) when n < 0, do: "negative"
  def size_of(_), do: "positive"
end

IO.inspect(Enum.map([-2, 0, 5], &Sizes.size_of/1))
```

Kex functions can be defined at the top level of a file (or in a [module](../modules/)), and clauses work the same way. Guards, however, are not allowed on clauses, so they move into a `match`:

```kex
sizeOf : Integer -> String
let sizeOf(0) = "zero"
let sizeOf(n) do
  match n do
    x when x < 0 => "negative"
    _            => "positive"
  end
end

main do
  IO.printLine([-2, 0, 5].map(~sizeOf))
end
```

```output filename="OUTPUT"
["negative", "zero", "positive"]
```

The `sizeOf(0)` clause looks just like Elixir's, only with `let` and parentheses. When several clauses share one type, the type goes into a separate declaration above them, as shown in [Functions and blocks](../functions/). There is no `defp`; a `private do ... end` section in a [module](../modules/) does that job.

## Pipelines and UFCS

The pipe operator is one of Elixir's best features:

```elixir
[1, 2, 3, 4]
|> Enum.filter(&(rem(&1, 2) == 0))
|> Enum.map(&(&1 * 3))
|> Enum.sum()
|> IO.puts()
```

Kex has no `|>`, but it has the same rule: the value before a dot becomes the first argument of the function after it.

```kex
let triple(n: Integer) -> Integer = n * 3

main do
  let result = [1, 2, 3, 4]
    .filter(&.even?)
    .map(~triple)
    .sum
  IO.printLine(result)
end
```

```output filename="OUTPUT"
18
```

If you have ever designed an Elixir function so that its "subject" comes first to make it pipe-friendly, you already know how to design Kex functions. This is called [UFCS](../functions/), and it works for every function, not only the ones from a particular module. The nice consequence is that you don't need to name the module: `list.map` finds `map` for lists, `optional.map` finds the one for optionals.

## Anonymous functions and captures

This is where the punctuation gets confusing, because both languages use `&`, but for different things:

```elixir
double = fn x -> x * 2 end
IO.puts(double.(21))
IO.inspect(Enum.map(["a", "b"], &String.upcase/1))
IO.inspect(Enum.map([1, 2], &(&1 * 10)))
```

```kex
main do
  let double = { |x| x * 2 }
  IO.printLine(double(21))
  IO.printLine(["a", "b"].map(&.upperCase))
  IO.printLine([1, 2].map(~(*)(10)))
end
```

```output filename="OUTPUT"
42
["A", "B"]
[10, 20]
```

- A block, `{ |x| ... }` or `do |x| ... end`, is Elixir's `fn x -> ... end`. It is called like any function, without the extra dot.
- `&.upperCase` is a short block that calls `upperCase` on its argument, like `&String.upcase(&1)`.
- `~name` captures a named function, like `&name/1`. There is no arity to write, the compiler knows it.
- `~(*)(10)` partially applies an operator, like `&(&1 * 10)`. Use `_` to leave another position open: `~(-)(_, 1)` is `&(&1 - 1)`.

## Results and with

Elixir uses tagged tuples for results, and `with` to chain the steps that can fail:

```elixir
defmodule Signup do
  def register(params) do
    with {:ok, name} <- fetch(params, "name"),
         {:ok, text} <- fetch(params, "age"),
         {:ok, age} <- parse_age(text) do
      {:ok, "#{name} (#{age})"}
    end
  end

  defp fetch(params, key) do
    case Map.fetch(params, key) do
      {:ok, value} -> {:ok, value}
      :error -> {:error, {:missing_field, key}}
    end
  end

  defp parse_age(text) do
    case Integer.parse(text) do
      {age, ""} -> {:ok, age}
      _ -> {:error, {:bad_age, text}}
    end
  end
end

IO.inspect(Signup.register(%{"name" => "Ada", "age" => "36"}))
IO.inspect(Signup.register(%{"name" => "Ada", "age" => "old"}))
IO.inspect(Signup.register(%{"age" => "36"}))
```

In Kex, the tuples become the [Result](../types/result/) type, `Ok(value)` or `Error(reason)`, and the possible reasons become a sum type. Each `<-` in the `with` becomes a `.try`:

```kex
type SignupError = MissingField(String) | BadAge(String)

let fieldOf(params: Map<String, String>, key: String) -> String or! SignupError do
  match params.get(key) do
    Just(value) => Ok(value)
    None        => Error(MissingField(key))
  end
end

let ageOf(text: String) -> Integer or! SignupError do
  match Integer.parse(text) do
    Ok(age)  => Ok(age)
    Error(_) => Error(BadAge(text))
  end
end

let register(params: Map<String, String>) -> String or! SignupError do
  let name = fieldOf(params, "name").try
  let age = ageOf(fieldOf(params, "age").try).try
  Ok("${name} (${age})")
end

main do
  IO.printLine(register({ "name": "Ada", "age": "36" }))
  IO.printLine(register({ "name": "Ada", "age": "old" }))
  IO.printLine(register({ "age": "36" }))
end
```

```output filename="OUTPUT"
Ada (36)
Error(BadAge("old"))
Error(MissingField("name"))
```

`printLine` doesn't show the `Ok` wrapper, only an `Error`. `.try` unwraps an `Ok`, and on an `Error` it leaves the function with that error, just like a non-matching `with` clause falls through.

The difference is in the type `String or! SignupError`. In Elixir, `parse_age` has no signature that the compiler would hold it to, so nothing stops it from returning `{:error, "bad"}` one day and `{:error, :bad_age}` the next, or `register` from returning a bare string by accident. In Kex, every caller knows exactly which errors can come back, and a `match` over them has to cover all of them. The [Errors](../errors/) chapter shows `trying` and `rescue` for handling them.

## nil and Optional

Elixir has `nil` and truthiness, so `Map.get(map, key) || "default"` is a common idiom. Kex has neither. A missing value is `None`, wrapped in an [Optional](../types/optional/) type, and `if` only accepts a `Bool`. The idiom becomes `map.get(key).or("default")`, and `map.get(key)` on a `Map<String, String>` has the type `String?`, which you can't use as a `String` until you say what happens when it is missing. That is the whole point: the `nil` that sneaks through three function calls before something crashes can't exist.

## Structs and records

An Elixir struct with an update:

```elixir
defmodule User do
  defstruct name: nil, admin?: false

  def promote(user), do: %{user | admin?: true}
end

defmodule Demo do
  def run do
    ada = %User{name: "Ada"}
    IO.inspect(User.promote(ada))
    %User{name: name} = ada
    IO.puts(name)
  end
end

Demo.run()
```

Kex records are very similar, except that their fields have types, and functions working on them go into a `make` block:

```kex
record User do
  name : String
  admin? : Bool = false
end

make User do
  let promote -> User = New { admin?: true }
end

main do
  let ada = User { name: "Ada" }
  let grace = User { ...ada, name: "Grace" }
  IO.printLine(ada.promote)
  IO.printLine(grace)
  let User { name } = ada
  IO.printLine(name)
end
```

```output filename="OUTPUT"
User { name: "Ada", admin?: true }
User { name: "Grace", admin?: false }
Ada
```

Inside `make`, `New { admin?: true }` copies the current value with one field changed, like `%{user | admin?: true}`. Outside `make`, `User { ...ada, name: "Grace" }` does the same. The field `name` has no default, so `User {}` without a name doesn't compile, while in Elixir it would quietly be `nil`, unless the struct lists it in `@enforce_keys`. Read [Records](../records/) for the rest.

## Protocols and traits

Elixir protocols dispatch on the data type:

```elixir
defprotocol Labeled do
  def label(value)
end

defmodule Planet do
  defstruct [:name]
end

defimpl Labeled, for: Planet do
  def label(planet), do: "planet #{planet.name}"
end

defimpl Labeled, for: Integer do
  def label(n), do: "number #{n}"
end

defmodule Demo do
  def run do
    IO.puts("<#{Labeled.label(%Planet{name: "Mars"})}>")
    IO.puts("<#{Labeled.label(42)}>")
  end
end

Demo.run()
```

Kex traits do the same, and they can also have default implementations:

```kex
trait Labeled do
  label :> String
  let tagged -> String = "<${this.label}>"
end

record Planet do
  name : String
end

make Planet, implement: Labeled do
  let label -> String = "planet ${@name}"
end

make Integer, implement: Labeled do
  let label -> String = "number ${this}"
end

main do
  IO.printLine(Planet { name: "Mars" }.tagged)
  IO.printLine(42.tagged)
end
```

```output filename="OUTPUT"
<planet Mars>
<number 42>
```

Like `defimpl ... for: Integer`, a trait can be implemented for a type you didn't write. The difference is what happens when an implementation is missing. Elixir has warned about it since 1.19 when the compiler can infer the type, and otherwise you get a `Protocol.UndefinedError` at runtime. In Kex it is always a compile error.

## Side effects

Elixir doesn't distinguish a function which computes a value from one that writes to a socket. Kex does: functions with side effects are defined with `foul`, and a pure `let` function can't call them. In practice this means you split your Elixir habits in two: the pure transformation goes into a `let` function, and the `IO.puts` or `Logger.info` goes into a thin `foul` function around it (or into `main`). [Functions and blocks](../functions/) explains the rules, and [Effects and local state](../effects/) shows capabilities, which replace a lot of what Mox does in Elixir tests.

## Processes

Here both languages are at home. The classic spawn, send and receive:

```elixir
parent = self()

worker =
  spawn(fn ->
    receive do
      {:greet, name} -> send(parent, "Hello, #{name}!")
    end
  end)

send(worker, {:greet, "Ada"})

receive do
  message -> IO.puts(message)
after
  5000 -> IO.puts("no reply")
end
```

The Kex version is almost line for line the same, except for the message type:

```kex
type GreetingMessage = Greet(Process<String>, String)

main do
  let worker: Process<GreetingMessage> = spawn do
    receive do
      Greet(sender, name) => sender.send("Hello, ${name}!")
    end
  end

  worker.send(Greet(Process.self, "Ada"))

  receive do
    message => IO.printLine(message)
  after timeout: 5000
    IO.printLine("no reply")
  end
end
```

```output filename="OUTPUT"
Hello, Ada!
```

`Process<GreetingMessage>` says which messages the worker accepts, so `worker.send(42)` doesn't compile. The tuple `{:greet, name}` became the constructor `Greet(sender, name)`, and the reply address is part of the message's type too. These are real BEAM processes, with the same mailboxes, links and monitors. The [Processes chapter](../processes/) also covers tasks, Kex's version of `Task.async` and `Task.await`.

## GenServer and serving

A GenServer needs callbacks, and usually a set of client functions wrapping `GenServer.call` and `GenServer.cast`:

```elixir
defmodule Counter do
  use GenServer

  def start_link(count \\ 0), do: GenServer.start_link(__MODULE__, count)
  def add(pid, amount), do: GenServer.call(pid, {:add, amount})
  def current(pid), do: GenServer.call(pid, :current)
  def reset(pid), do: GenServer.cast(pid, :reset)

  @impl true
  def init(count), do: {:ok, count}

  @impl true
  def handle_call({:add, amount}, _from, count), do: {:reply, count + amount, count + amount}
  def handle_call(:current, _from, count), do: {:reply, count, count}

  @impl true
  def handle_cast(:reset, _count), do: {:noreply, 0}
end

{:ok, counter} = Counter.start_link()
IO.puts(Counter.add(counter, 2))
IO.puts(Counter.add(counter, 3))
Counter.reset(counter)
IO.puts(Counter.current(counter))
```

In Kex, each `slot` is both the callback and the client function. A `slot` is a call, and an `async slot` is a cast:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count

  slot add(amount: Integer) -> Integer do
    new.count = @count + amount
    new.count
  end

  async slot reset do
    new = New { count: 0 }
  end
end

main do
  let counter = Process.spawn(Counter {})
  IO.printLine(counter.add(2).or(0))
  IO.printLine(counter.add(3, within: 1000).or(0))
  counter.reset
  IO.printLine(counter.current.or(0))
end
```

```output filename="OUTPUT"
2
5
0
```

On the BEAM this compiles to an OTP `gen_server`, so the semantics are the ones you know: calls are synchronous and casts aren't. The difference is that there is no message tuple to keep in sync between the client function and `handle_call`.

The reply tuples are gone too. The value of a slot is its reply, like the second element of `{:reply, count, count}`. The state lives in `new`, a copy of the current state that the slot may update like a local `var`, which is why `new.count = ...` is allowed. Whatever `new` holds when the slot ends becomes the next state, so `current`, which doesn't touch it, needs no equivalent of the repeated `count`.

A call returns `Integer or! MessageError` instead of exiting the caller when the server is dead or slow, which is why the example ends each call with `.or(0)`. `within:` sets the timeout. The [Typed servers](../servers/) chapter covers the rest: stopping the server from a slot, replying later, and the `init` and `terminate` callbacks, which are called `starting` and `stopping` in Kex.

## Macros and compile-time code

Elixir macros receive and return quoted code, which is how `use`, `defstruct` and most DSLs work. Kex has no macros. Instead, a `compiled do ... end` block runs while the program is built and can compute constants or generate declarations, which are then type-checked like any other code. It covers the "generate repetitive functions" use case, but not the "invent new syntax" one. See [Compile-time programming](../compiled/).

## Types

Since version 1.20, Elixir is a [gradually typed language](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released/). The compiler infers [set-theoretic types](https://hexdocs.pm/elixir/gradual-set-theoretic-types.html) for every program without annotations, and warns about code that is certain to fail when it runs. So "Elixir has no types" is no longer true.

The two compilers make different promises, though. Elixir reports what it can prove wrong and lets the rest through, so existing code keeps compiling. Kex rejects a program unless its types fit together. You also can't write your own signatures for the Elixir compiler yet: they are planned, and until then `@spec` is documentation that a separate tool, Dialyzer, can check. In Kex, function signatures, sum types, record fields and messages are all declared and checked, while inference keeps most annotations away from local bindings.

## Where Elixir is stronger

To be fair about it:

- **OTP and its maturity.** Supervisors, applications, releases, `Registry`, `DynamicSupervisor` and decades of production experience. Kex uses the same VM, but its supervision APIs are much younger.
- **The ecosystem.** Phoenix, LiveView, Ecto, Nx and everything on Hex. Kex can call BEAM modules through the `BEAM.` namespace, but a Hex package is not a Kex package.
- **Macros.** If you need a real DSL with its own syntax, Elixir can do it and Kex deliberately can't.
- **Dynamic flexibility.** Sending any term to any process is sometimes exactly what you want, for example in a quick prototype.

In exchange, Kex catches wrong messages, missing struct fields, forgotten error cases and accidental side effects before the code ever reaches the BEAM.

Continue with [Processes and tasks](../processes/), [Typed servers](../servers/), [Effects and local state](../effects/) or [Compile-time programming](../compiled/).
