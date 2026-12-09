---
id: "guide-0-4-0-beta-4-servers"
title: "Typed servers"
description: "Keep state in a long-running process behind typed calls and casts, and serve it over HTTP with a router."
path: "/guide/0.4.0-rc.5/servers/"
draft: false
template: "page"
guide-backend: "beam"
---
The [previous chapter](../processes/) built a long-running process by hand: a sum type for the messages, a `receive` for each request, a `Process.self` return address in every message that wants an answer, and a timeout on every wait. It works, but it is a lot of ceremony for "keep a number and let others change it".

A **typed server** does the same with far less code. You describe the state as a [record](../records/), list the operations in a `serving` block, and Kex generates the messages, the replies and the waiting for you. The compiler checks every call. In the second half of the chapter you will put such a server behind an HTTP endpoint.

## A first server

Let's rebuild the wall of bottles from the previous chapter:

```kex filename="wall.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    new.bottles
  end

  async slot restock do
    new = New { bottles: 99 }
  end
end

main do
  let wall = Process.spawn(Wall {})

  IO.inspect(wall.remaining)
  IO.inspect(wall.takeDown(2))
  wall.restock
  IO.inspect(wall.remaining)
end
```

```output filename="OUTPUT"
Ok(99) : Result<Integer, ?>
Ok(97) : Result<Integer, ?>
Ok(99) : Result<Integer, ?>
```

Let's take it apart:

- `record Wall` is the state of the server. It is an ordinary record, so the field gets a default of `99`.
- `serving Wall do ... end` lists what a process holding a `Wall` can do. Each operation is a `slot`.
- Inside a slot, `@bottles` reads a field of the current state, just like in a `make` block.
- The value of a slot is its answer, exactly like the result of a function. `remaining` answers `@bottles`, and `takeDown` answers its last line.
- `new` is the next state. More on it [below](#changing-the-state).
- `Process.spawn(Wall {})` starts a new process with `Wall {}` as its initial state and returns a handle of the type `Server<Wall>`.
- Every slot becomes a function on that handle, so `wall.takeDown(2)` sends a request to the server process and waits for its answer.

No message types, no `receive`, no return addresses. The process, the loop that receives requests, and the code that passes the new state to the next round are all generated.

> [!NOTE]
> If you know Erlang or Elixir: a `serving` block is a [GenServer](https://hexdocs.pm/elixir/GenServer.html). On BEAM it compiles to an OTP `gen_server`, so Erlang and Elixir code can call it like any other. Kex declares the protocol in one place and checks it, so there are no message tuples to keep in sync with the callbacks.

### Calls and casts

Look at the three slots again. `remaining` and `takeDown` declare what they answer with `->`, while `restock` starts with `async` and answers nothing. That one word decides whether the sender waits:

| Slot | Kind | The sender... |
| --- | --- | --- |
| `slot name -> T` | Call | waits for the answer, and gets a `T or! MessageError` |
| `async slot name` | Cast | drops the request off and moves on immediately |

The names come from Erlang: a **call** is like a phone call, you wait on the line until the other side answers. A **cast** is like posting a letter: it's on its way, and you go on with your day.

`remaining` and `takeDown` are calls. Their answers come back wrapped in `Ok`, because talking to another process can always fail: it might have crashed, or it might be too slow. `MessageError` tells you what happened:

```kex filename="stdlib"
# In the prelude:
type MessageError = Timeout | NoProcess | ServerCrashed
```

A call always declares what it answers. If there is nothing to say, but the sender still wants to know that the request was handled, declare it `-> Void`.

### Async slots

The difference is easier to see when the server has real work to do. Let's open a kitchen where cooking takes a while. `Task.sleep` stands in for the cooking, and since waiting is a side-effect, both slots are `foul`, just like a [`foul` function](../functions/#side-effects):

```kex filename="kitchen.kex"
record Kitchen do
  served : Integer = 0
end

serving Kitchen do
  foul slot cook(dish: String) -> String do
    Task.sleep(200.millisecond)
    new.served = @served + 1
    "${dish} is ready"
  end

  foul async slot cookLater(dish: String) do
    Task.sleep(200.millisecond)
    new.served = @served + 1
    IO.printLine("(the kitchen finished the ${dish})")
  end

  slot served -> Integer = @served
end

main do
  let kitchen = Process.spawn(Kitchen {})

  IO.printLine("Ordering goulash and waiting for it...")
  IO.inspect(kitchen.cook("goulash"))

  IO.printLine("Ordering soup and going back to the guests...")
  kitchen.cookLater("soup")
  IO.printLine("Pouring a fröccs in the meantime")

  IO.inspect(kitchen.served)
end
```

```output filename="OUTPUT"
Ordering goulash and waiting for it...
Ok("goulash is ready") : Result<String, ?>
Ordering soup and going back to the guests...
Pouring a fröccs in the meantime
(the kitchen finished the soup)
Ok(2) : Result<Integer, ?>
```

`cook` is a call, so `main` stands at the counter for the whole 200 milliseconds, and gets the dish in its hands. `cookLater` is a cast: `main` drops off the order and immediately pours a fröccs, while the soup is still cooking in the other process. That's the whole point of `async`: the sender doesn't wait for work it doesn't need the result of.

Then the last line asks how many dishes were served, and the answer is `2`, not `1`. The soup was still cooking when `main` asked, and yet the answer counts it. Requests from one sender are handled in the order they were sent, and the kitchen only gets to `served` after it finished `cookLater`. So a call always sees the effect of the casts the same sender sent before it. (Requests from *other* processes can still slip in between.)

What you give up is the answer, and with it any news about failure. A cast returns as soon as the request is sent, so it can't tell you whether the server is even alive:

```kex filename="dead_letter.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  async slot restock do
    new = New { bottles: 99 }
  end

  slot close -> Reply<Integer> = Conclude(@bottles)
end

main do
  let wall = Process.spawn(Wall {})
  wall.close

  wall.restock
  IO.printLine("restock sent, no complaints")
  IO.inspect(wall.remaining)
end
```

```output filename="OUTPUT"
restock sent, no complaints
Error(NoProcess) : Result<?, MessageError>
```

`close` stopped the wall, so the `restock` went nowhere, and nobody told us. Only the next call found out, with `NoProcess`. A letter to an address where nobody lives anymore doesn't come back either.

So which one should you use? A few rules of thumb:

- If the sender needs a value back, it's a call. There's no other way to get one.
- If the sender needs to *know* that something happened (money moved, a file was saved), make it a call too, even one that answers `-> Void`.
- If the request is a "by the way", like a log line, a counter going up, or a cache to refresh, a cast keeps the sender fast.
- When unsure, start with a call. It's easy to turn into a cast later, once you know nobody cares about the answer.

An `async slot` has no `->` and no answer. There is one exception, and that's an async slot that might stop the server, which declares `-> Async`. We'll get to it in [Stopping](#stopping). Async slots are also what [timers](#timers) send, since a timer has nobody waiting for an answer either.

### Checked calls

Since every slot is a function on `Server<Wall>`, the compiler checks every call. This example won't compile:

```kex filename="wrong_calls.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    new.bottles
  end
end

let peek(wall: Server<Wall>) = wall.remaining  # ERROR: cannot call foul function 'remaining'
                                               # from pure context

main do
  let wall = Process.spawn(Wall {})
  wall.takeDown("two")  # ERROR: `takeDown` expects argument 2 to be Integer, but got String
  wall.drink            # ERROR: undefined function `drink` for `Server<Wall>`
end
```

Calling a slot sends a message to another process, which is a side-effect. So, just like `IO.printLine`, slots can only be called from `main` and `foul` functions (see [Side-effects](../functions/#side-effects)).

## Changing the state

A slot never modifies the state in place. Instead, every slot gets `new`, the state the server will continue with. It starts as a copy of the current state, and whatever it holds when the slot ends becomes the next state. You can assign its fields one by one, like `takeDown` does with `new.bottles = ...`, or replace the whole thing, like `restock` does with `new = New { bottles: 99 }`. A slot that never touches `new`, like `remaining`, leaves the state as it was.

The answer and the next state are separate things: the answer is the slot's value, and the next state is `new`. That's why `takeDown` can answer `new.bottles`, the number after the change.

`@bottles` keeps reading the state that the request arrived with, even after `new.bottles` was assigned:

```kex filename="before_after.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot takeDown(n: Integer) -> String do
    new.bottles = @bottles - n
    "${@bottles} became ${new.bottles}"
  end
end

main do
  let wall = Process.spawn(Wall {})
  IO.printLine(wall.takeDown(2).or("?"))
  IO.printLine(wall.takeDown(2).or("?"))
end
```

```output filename="OUTPUT"
99 became 97
97 became 95
```

`new` and `New { ... }` work exactly as in [Records](../records/), and the original state is never mutated.

### Refusing a request

So far, `takeDown` happily takes more bottles than there are. A slot can refuse by answering a [Result](../types/result/) of its own. Keep the decision in a plain function in a `make` block, and let the slot act on it:

```kex filename="refuse.kex"
type WallError = NotEnough(Integer)

record Wall do
  bottles : Integer = 99
end

make Wall do
  let without(n: Integer) -> Wall or! WallError do
    return Error(NotEnough(@bottles)) if n > @bottles
    Ok(New { bottles: @bottles - n })
  end
end

serving Wall do
  slot remaining -> Integer = @bottles

  slot takeDown(n: Integer) -> Integer or! WallError do
    match this.without(n) do
      Ok(wall) => do
        new = wall
        Ok(wall.bottles)
      end
      Error(error) => Error(error)
    end
  end
end

foul tryTaking(wall: Server<Wall>, n: Integer) do
  match wall.takeDown(n) do
    Ok(left)                                 => IO.printLine("Took ${n}, ${left} left")
    Error(SlotError.Refused(NotEnough(has))) => IO.printLine("Can't take ${n}, only ${has} left")
    Error(SlotError.Failed(_))               => IO.printLine("The wall is gone")
  end
end

main do
  let wall = Process.spawn(Wall { bottles: 5 })
  tryTaking(wall, 3)
  tryTaking(wall, 3)

  # `without` is a plain function, it works without any process:
  IO.printLine(Wall { bottles: 2 }.without(1))
end
```

```output filename="OUTPUT"
Took 3, 2 left
Can't take 3, only 2 left
Wall { bottles: 1 }
```

`new = wall` replaces the whole next state with the wall that `without` built. When `without` refuses, the slot doesn't touch `new`, so nothing changes.

Two different things can go wrong for the sender now: the server can refuse, or the message can get lost on the way. Kex doesn't make you unwrap two layers of `Result` for that. A slot that answers `Integer or! WallError` reaches the sender as `Integer or! SlotError<WallError>`, and `SlotError` has one constructor for each case:

- `SlotError.Refused(reason)`: the server said no, and `reason` is the slot's own error.
- `SlotError.Failed(error)`: no answer arrived, and `error` is the usual `MessageError`.

These two are always written with `SlotError.` in front. A bare `Refused` won't compile.

> [!TIP]
> **Keep the logic in `make`, and keep `serving` thin.** `without` is a pure function, so you can test it like any other value, as the last line of `main` does, without starting a process.

### Several clauses

A slot can be written as several pattern-matching clauses, just like a [function](../functions/#multiple-clauses). Its type is then declared separately above the clauses, with `::>`:

```kex filename="bar.kex"
type Order = Shot | Glasses(Integer) | Bottle

record Bar do
  poured : Integer = 0
end

serving Bar do
  order ::> Order -> Integer
  slot order(Shot) do
    new.poured = @poured + 1
    new.poured
  end
  slot order(Glasses(n)) do
    new.poured = @poured + n
    new.poured
  end
  slot order(Bottle) = -1  # we don't sell whole bottles
end

main do
  let bar = Process.spawn(Bar {})
  IO.printLine(bar.order(Shot).or(0))
  IO.printLine(bar.order(Glasses(3)).or(0))
  IO.printLine(bar.order(Bottle).or(0))
end
```

```output filename="OUTPUT"
1
4
-1
```

`::>` has an extra colon compared to the `:>` of a `make` block, because besides the receiver it also brings `new` and the other names of a slot into scope. The declaration of a cast has no arrow, since nothing is answered: `close ::> Tab` declares an `async slot close` that takes a `Tab`. Whether the clauses are `slot` or `async slot` is written on the clauses, and they all have to agree.

### Stopping

A plain `slot name -> T` always answers right away and keeps the server running. A slot that may do something else says so with `-> Reply<T>`, and then answers on every path with one of these:

| Answer | Meaning |
| --- | --- |
| `Answer(value)` | Answer `value`, keep running |
| `Conclude(value)` | Answer `value`, then stop the server |
| `Deferred` | Answer later (see [Answering later](#answering-later)) |

`close` answers with `Conclude`, so the server ends after the answer is sent. Any later call finds nobody home:

```kex filename="stop.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    new.bottles
  end

  slot close -> Reply<Integer> = Conclude(@bottles)
end

main do
  let wall = Process.spawn(Wall {})
  wall.takeDown(3)

  IO.inspect(wall.close)
  IO.inspect(wall.remaining)
  IO.inspect(wall.alive?)
end
```

```output filename="OUTPUT"
Ok(96) : Result<Integer, ?>
Error(NoProcess) : Result<?, MessageError>
false : Bool
```

The sender doesn't see any of this: `close` still answers `Integer or! MessageError`.

A cast can stop the server too. Since nobody waits for its answer, it doesn't get a `Reply`. Instead it declares `-> Async` and ends with `Doing` to keep going, or `Done` to stop. Here the wall closes itself when the last bottle is gone:

```kex filename="drink.kex"
record Wall do
  bottles : Integer = 3
end

serving Wall do
  slot remaining -> Integer = @bottles

  foul async slot drink -> Async do
    new.bottles = @bottles - 1
    IO.printLine("Gulp! ${new.bottles} left")
    new.bottles > 0 then Doing else Done
  end
end

main do
  let wall = Process.spawn(Wall {})
  wall.drink
  wall.drink
  IO.inspect(wall.remaining)
  wall.drink
  Task.sleep(50.millisecond)
  IO.inspect(wall.alive?)
end
```

```output filename="OUTPUT"
Gulp! 2 left
Gulp! 1 left
Ok(1) : Result<Integer, ?>
Gulp! 0 left
false : Bool
```

`drink` prints, so it's a `foul async slot`, just like the kitchen's `cookLater`. The `Task.sleep` gives the server a moment to finish the last `drink`: `main` doesn't wait for a cast, so without it `alive?` could still see the server running.

### Starting and stopping hooks

Sometimes a server has to do something when it starts or ends, like opening a file or writing a log line. `starting` runs once in the new process before the first request, and `Process.spawn` returns only after it has finished. `stopping` runs once when the server stops, and can take a `StopCause` that tells why:

```kex filename="hooks.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  foul starting do
    IO.printLine("Building the wall")
  end

  slot takeDown(n: Integer) -> Reply<Integer> do
    return Conclude(0) if n >= @bottles

    new.bottles = @bottles - n
    Answer(new.bottles)
  end

  foul stopping(cause: StopCause) do
    match cause do
      Concluded      => IO.printLine("The wall is empty")
      Shutdown       => IO.printLine("The wall was taken down")
      Crashed(crash) => IO.printLine("The wall fell: ${crash}")
    end
  end
end

main do
  let wall = Process.spawn(Wall { bottles: 5 })
  IO.inspect(wall.takeDown(3))

  let last = wall.takeDown(3)
  Task.sleep(50.millisecond)  # give the hook time to print
  IO.inspect(last)
  IO.inspect(wall.takeDown(3))
end
```

```output filename="OUTPUT"
Building the wall
Ok(2) : Result<Integer, ?>
The wall is empty
Ok(0) : Result<Integer, ?>
Error(NoProcess) : Result<?, MessageError>
```

Both hooks print, so both are `foul`. `starting` can also set up the initial state through `new`. Neither has a result type.

`Concluded` means a slot stopped the server itself, `Shutdown` that its [supervisor](../processes/#supervisors) shut it down, and `Crashed` that a slot failed.

> [!CAUTION]
> **Don't save important data in `stopping`.** It doesn't run when the process is killed or its machine goes down. Use it for tidying up, like closing files or logging.

## Timeouts

A call waits five seconds for its answer by default. `within:` changes that for a single call, while `.within(milliseconds)` returns a handle on the same server with a different default:

```kex filename="barrel.kex"
record Barrel do
  liters : Integer = 50
end

serving Barrel do
  foul slot pour(glasses: Integer) -> Integer do
    Task.sleep(500.millisecond)  # careful, don't spill it
    new.liters = @liters - glasses
    new.liters
  end
end

foul report(poured: Integer or! MessageError) do
  match poured do
    Ok(left)     => IO.printLine("${left} liters left")
    Error(error) => IO.printLine("No answer: ${error}")
  end
end

main do
  let barrel = Process.spawn(Barrel {})

  report(barrel.pour(1, within: 100))
  report(barrel.pour(1))
  report(barrel.within(2000).pour(1))
end
```

```output filename="OUTPUT"
No answer: Timeout
48 liters left
47 liters left
```

`pour` is declared as a `foul slot`, since sleeping is a side-effect. Slots are pure by default, just like functions. `within:` also takes a `Duration`, so `within: 1.second` works too.

Look closely at the numbers. The first call gave up after 100 milliseconds, but the barrel still poured that glass: the second call answered `48`, not `49`. A timeout only means that the answer didn't arrive in time. It doesn't mean the request was ignored.

> [!CAUTION]
> **Don't retry a timed-out call blindly.** Retrying `pour(1)` could pour two glasses. Make the operation safe to repeat, for example by sending a request id that the server remembers, before you add retries.

Keep slots short. A server handles one request at a time, so a slow slot makes every other sender wait in line.

### Answering later

Sometimes a slot has to do something slow before it can answer. Instead of blocking the server, a slot declared `-> Reply<T>` can answer `Deferred`, and hand the work to a [task](../processes/#tasks). Such a slot has `sender`, the sender waiting for this call, and the task answers it later with `sender.reply`:

```kex filename="deferred.kex"
record Barrel do
  liters : Integer = 50
end

foul distill(liters: Integer) -> Integer do
  Task.sleep(300.millisecond)
  liters
end

serving Barrel do
  slot level -> Integer = @liters

  foul slot refill(liters: Integer) -> Reply<Integer> do
    new.liters = @liters + liters
    let total = new.liters
    Task.start { sender.reply(distill(total)) }
    Deferred
  end
end

main do
  let barrel = Process.spawn(Barrel {})

  let refilling = Task.start { barrel.refill(10) }
  Task.sleep(50.millisecond)

  IO.inspect(barrel.level)
  IO.inspect(refilling.await)
end
```

```output filename="OUTPUT"
Ok(60) : Result<Integer, ?>
Ok(Ok(60)) : Result<Result<Integer, ?>, ?>
```

`refill` answers `Deferred`, so the caller keeps waiting while the server goes on with other requests. That's why `level` could answer while the refill was still distilling. Each `sender` belongs to one call, so several callers waiting at the same time each get their own answer.

`sender` is an ordinary value. A slot can also keep it in the state, and a later request can answer it, for example to make customers wait in line until the barrel is refilled. Answering is a side-effect, so the slot that calls `reply` has to be `foul`, but storing a `sender` isn't.

The refill ran in a task here only so that `main` could ask for the level in the meantime. The outer `Ok` comes from the task, the inner one from the call.

### Timers

A server can send itself a message later. `self` is the server's own handle, and `self.after(duration)` gives you one whose casts arrive after the wait. This wall restocks itself a moment after the last bottle is gone:

```kex filename="timer.kex"
record Wall do
  bottles : Integer = 3
end

serving Wall do
  slot remaining -> Integer = @bottles

  foul slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    self.after(100.millisecond).restock if new.bottles <= 0
    new.bottles
  end

  async slot restock do
    new.bottles = 99
  end
end

main do
  let wall = Process.spawn(Wall {})
  IO.printLine(wall.takeDown(3).or(-1))
  IO.printLine(wall.remaining.or(-1))
  Task.sleep(200.millisecond)
  IO.printLine(wall.remaining.or(-1))
end
```

```output filename="OUTPUT"
0
0
99
```

`self.after` returns a `Timer`, which you can `cancel` if the message isn't needed anymore. Setting up a timer is a side-effect, which is why `takeDown` became `foul`. Only casts can be sent this way: a server can never wait for an answer from itself.

## Private slots

Not every slot is meant for the outside world. Slots in a `private` block can only be sent by the code of `Wall` itself: its `serving` and `make` blocks. A `make Server<Wall>` block adds plain functions to the handle. They run in the sender's process, like any function, and can send the private slots:

```kex filename="private.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  private do
    slot takeDown(n: Integer) -> Integer do
      new.bottles = @bottles - n
      new.bottles
    end
  end
end

make Server<Wall> do
  foul drinkUp(guests: Integer) -> Integer do
    (1..guests).each { |_| this.takeDown(1) }
    this.remaining.or(0)
  end
end

main do
  let wall = Process.spawn(Wall {})
  IO.printLine(wall.drinkUp(4))
end
```

```output filename="OUTPUT"
95
```

`wall.drinkUp(4)` is an ordinary function call, not a message. It sends five messages of its own: four `takeDown`s and a `remaining`. Calling `wall.takeDown(1)` from `main` directly doesn't compile:

```kex filename="private_error.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  private do
    slot takeDown(n: Integer) -> Integer do
      new.bottles = @bottles - n
      new.bottles
    end
  end
end

main do
  let wall = Process.spawn(Wall {})
  wall.takeDown(1)  # ERROR: `takeDown` is a private slot of `serving Wall`. Only the code of `Wall`
                    # itself can send it: its `serving` block, its `make` blocks, and the module that
                    # declares it
end
```

## Named servers

A handle from `Process.spawn` points to one process. If a [supervisor](../processes/#supervisors) restarts the server, the old handle points to a dead process. `Supervisor.register(Wall)` starts a `Wall` under a supervisor, built from the record's defaults, and registers it under its type, again after every restart. `Server.of(Wall)` then reaches whichever process holds that name:

```kex filename="named.kex"
record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    new.bottles
  end
end

foul takeOne -> Integer = Server.of(Wall).takeDown(1).or(0)

main do
  Supervisor.start(restart: :only_crashed) do
    Supervisor.register(Wall)
    Supervisor.register(Wall, as: :spare)
  end

  IO.printLine(takeOne)
  IO.printLine(takeOne)
  IO.printLine(Server.of(Wall, as: :spare).takeDown(1).or(0))
  IO.inspect(Server.of(Wall, as: :garage).takeDown(1))
end
```

```output filename="OUTPUT"
98
97
98
Error(NoProcess) : Result<?, MessageError>
```

`takeOne` doesn't need a handle passed around: it finds the wall by its type. `as:` registers a second server of the same type under another name. Nothing is registered as `:garage`, so that call gets `NoProcess`. Every field of the record needs a default here, since nobody passes an initial state.

## Hot code reload

BEAM can replace the code of a running program without stopping it, and servers take part in that. After a reload, the next request runs the new version of the slot, and new slots can be called on servers that were started before they existed. If the state record gained a field, the live state is rebuilt field by field, and the new field gets its default value. A field without a default can't be filled in, so give new fields a default, or declare an `upgrade` function in the `serving` block to convert the old state.

> [!TIP]
> **Test a state upgrade before you rely on it.** Code that compiles against the new record is not automatically compatible with the state of a server that is already running.

## Serving HTTP

A typed server keeps state for other processes. One of the most common places where many processes want the same state at once is a web server, so let's build one. The HTTP server lives in `Net.HTTP`, and the address it listens on in `Net.Socket`. Neither is part of the prelude, so a program has to ask for them with `using` (see [Modules](../modules/)):

```kex filename="hello_web.kex"
using Net.HTTP
using Net.Socket

foul hello(request: Request<Binary>, context: Context) -> Response<Binary> do
  Response.text(200, "Hello from Kex!")
end

main do
  let router = Router.build.get("/", ~hello)
  let endpoint = TCP.Endpoint.loopback(Net.Port.from(48213).try)

  IO.printLine("Listening on http://127.0.0.1:48213/")
  Server.serve(endpoint, router)
end
```

Run it, and the program keeps running until you stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd>:

```output filename="EXAMPLE OUTPUT"
Listening on http://127.0.0.1:48213/
```

From another terminal you can talk to it with `curl` (or just open the address in a browser):

```sh filename="Terminal"
curl -i http://127.0.0.1:48213/
```

```output filename="OUTPUT"
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 15
Connection: keep-alive

Hello from Kex!
```

Step by step:

- A **handler** is a `foul` function that takes a `Request<Binary>` and a `Context`, and returns a `Response<Binary>`. It is `foul`, so it may read files, query a database, or call a server.
- `Router.build` starts an empty router, and `.get("/", ~hello)` adds a route. The `~` passes `hello` itself as a value instead of calling it.
- `TCP.Endpoint.loopback(port)` is the address `127.0.0.1`, so only programs on the same machine can connect. `Net.Port.from` checks that the number is a valid port, which is why it returns a `Result`.
- `Server.serve` starts the server and blocks until it stops.

> [!NOTE]
> HTTP servers need the BEAM backend. On the interpreter (`kex -R`), networking returns an `UnsupportedBackend` error instead.

The router takes care of the rest of HTTP for you. An unknown path answers `404 Not Found`, a known path with the wrong method answers `405 Method Not Allowed`, and every `GET` route answers `HEAD` requests too:

```sh filename="Terminal"
curl -i -X POST http://127.0.0.1:48213/
```

```output filename="OUTPUT"
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD, OPTIONS
Content-Length: 19
Connection: keep-alive

Method Not Allowed
```

### Routes and parameters

A route can capture parts of the path. `:name` captures one segment, and `*name` at the end captures the rest of the path. The handler reads them from its `Context`:

```kex filename="routes.kex"
using Net.HTTP
using Net.Socket

foul greet(request: Request<Binary>, context: Context) -> Response<Binary> do
  let name = context.route.parameter("name").or("stranger")
  Response.text(200, "Hello, ${name}!")
end

foul file(request: Request<Binary>, context: Context) -> Response<Binary> do
  Response.text(200, "You asked for ${context.route.parameter("path").or("nothing")}")
end

foul echo(request: Request<Binary>, context: Context) -> Response<Binary> do
  let text = request.body.to(String).or("")
  Response.text(200, "${request.method} ${request.target}: ${text}")
end

main do
  let router = Router.build
    .get("/hello/:name", ~greet)
    .get("/files/*path", ~file)
    .post("/echo", ~echo)

  Server.serve(TCP.Endpoint.loopback(Net.Port.from(48213).try), router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/hello/J%C3%B3zsef
curl http://127.0.0.1:48213/files/recipes/plum.txt
curl -d 'Egészségedre!' 'http://127.0.0.1:48213/echo?glass=2'
```

```output filename="OUTPUT"
Hello, József!
You asked for recipes/plum.txt
POST /echo?glass=2: Egészségedre!
```

Captured parameters arrive already decoded, so `J%C3%B3zsef` became `József`. `parameter` returns a `Result`, because a handler can ask for a name that its route doesn't have.

The request body is `Binary`, raw bytes, since a client can send anything: text, an image, or garbage. `to(String)` decodes it as UTF-8 and returns an Optional, which is `None` if the bytes aren't valid text.

| Route path | Matches | Captures |
| --- | --- | --- |
| `/health` | Exactly `/health` | Nothing |
| `/hello/:name` | `/hello/Ada`, `/hello/Bob` | `name` |
| `/files/*path` | `/files/a`, `/files/a/b/c.txt` | `path`, the rest of the path |

The router tries routes in the order you declared them, and the first match wins. Besides `get` and `post`, there are `put`, `patch`, `delete`, `head` and `options`, and `route(method, path, handler)` for anything else.

### Building responses

`Response.text(status, text)` sends UTF-8 text, and `Response.empty(204)` sends no body at all. For anything else, `Response.binary` takes the bytes and the headers. This handler answers with JSON. Note that it won't compile yet:

```kex filename="json_try.kex"
using Net.HTTP
using Net.Socket

foul status(request: Request<Binary>, context: Context) -> Response<Binary> do
  let body = JSON.stringify({ bottles: 97, drink: "pálinka" })
  let headers = Headers.empty.add("Content-Type", "application/json").try
  # ERROR: `.try` can fail, and `status` returns Net.HTTP.Response<Binary>, which cannot hold
  # the failure: return a Result or an Optional, or handle it with `trying` or a `rescue`
  Response.binary(200, body.to(Binary).try, headers)
  # ERROR: (the same error for this `.try`)
end

main do
  Server.serve(TCP.Endpoint.loopback(Net.Port.from(48213).try), Router.build.get("/status", ~status))
end
```

`Headers.add` returns a `Result`, since a header name or value can be invalid, and `to(Binary)` returns an Optional. A handler must always return a response, so it has no way to pass a failure up with `.try`. Give a fallback with `or` instead:

```kex filename="json.kex"
using Net.HTTP
using Net.Socket

foul status(request: Request<Binary>, context: Context) -> Response<Binary> do
  let body = JSON.stringify({ bottles: 97, drink: "pálinka" })
  let headers = Headers.empty.add("Content-Type", "application/json").or(Headers.empty)
  Response.binary(200, body.to(Binary).or(Binary.empty), headers)
end

main do
  Server.serve(TCP.Endpoint.loopback(Net.Port.from(48213).try), Router.build.get("/status", ~status))
end
```

```sh filename="Terminal"
curl -i http://127.0.0.1:48213/status
```

```output filename="OUTPUT"
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 33
Connection: keep-alive

{"bottles":97,"drink":"pálinka"}
```

`main` can use `.try` freely, so `Net.Port.from(48213).try` is fine there. If the port were invalid, the program would stop with an error before it starts serving.

## A wall on the web

Time to put the two halves of this chapter together. The server handles every request in a process of its own, so many visitors can be served at the same time. That also means that handlers can't share a `var`. This compiles, but every request fails:

```kex filename="shared_var.kex"
using Net.HTTP
using Net.Socket

main do
  var visits = 0

  let router = Router.build.get("/", do |request, context|
    visits += 1  # runs in another process: every request answers 500
    Response.text(200, "Visit number ${visits}")
  end)

  Server.serve(TCP.Endpoint.loopback(Net.Port.from(48213).try), router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/
```

```output filename="OUTPUT"
Internal Server Error
```

The handler block tries to change a `var` that belongs to `main`, but it runs in a different process, which can't reach it. The compiler doesn't catch this mistake yet.

State that several requests share belongs in a typed server. A handler doesn't have to be a named function: a block with `|request, context|` works too, and it can use the bindings around it, like the `wall` server handle:

```kex filename="wall_web.kex"
using Net.HTTP
using Net.Socket

record Wall do
  bottles : Integer = 99
end

serving Wall do
  slot remaining -> Integer = @bottles

  slot takeDown(n: Integer) -> Integer do
    new.bottles = @bottles - n
    new.bottles
  end
end

main do
  let wall = Process.spawn(Wall {})

  let router = Router.build
    .get("/bottles", do |request, context|
      Response.text(200, "${wall.remaining.or(0)} bottles of pálinka on the wall")
    end)
    .post("/bottles/take", do |request, context|
      let left = wall.takeDown(1).or(0)
      Response.text(200, "Took one down, ${left} left")
    end)

  IO.printLine("Listening on http://127.0.0.1:48213/")
  Server.serve(TCP.Endpoint.loopback(Net.Port.from(48213).try), router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/bottles
curl -X POST http://127.0.0.1:48213/bottles/take
curl -X POST http://127.0.0.1:48213/bottles/take
curl http://127.0.0.1:48213/bottles
```

```output filename="OUTPUT"
99 bottles of pálinka on the wall
Took one down, 98 left
Took one down, 97 left
97 bottles of pálinka on the wall
```

Every request runs in its own process, but they all talk to the same `Wall` server. The server handles one request at a time, so two visitors taking a bottle at the same moment can never both see `98`.

### Starting and stopping from code

`Server.serve` is the right choice when serving HTTP is all your program does. `Server.start` starts the server in the background and returns a handle instead, which is useful in tests or when the program has other work to do. Port `0` asks the operating system for any free port:

```kex filename="start_stop.kex"
using Net.HTTP
using Net.Socket

main do
  let router = Router.build.get("/", do |request, context|
    Response.text(200, "Hello!")
  end)

  let server = Server.start(TCP.Endpoint.loopback(Net.Port.from(0).try), router).try

  IO.printLine(server.running?)
  IO.printLine(server.localAddress.port.value > 0)

  let report = server.stop.try
  IO.printLine("Completed ${report.completed}, forced ${report.forced}")
  IO.printLine(server.running?)
end
```

```output filename="OUTPUT"
true
true
Completed 0, forced 0
false
```

`localAddress` tells you which port the system picked. `stop` shuts down gracefully: it stops accepting new connections and gives running handlers a grace period (ten seconds by default) to finish. The report says how many requests completed and how many had to be cut off.

The server is bounded by default: it reads at most 10 MiB of request body and runs at most 1024 handlers at once. `Server.start` and `Server.serve` accept a `ServerOptions` record as a third argument to change these limits. The [Networking chapter](../networking/) shows how to call this server from Kex with an HTTP client.

Continue with [Networking](../networking/).
