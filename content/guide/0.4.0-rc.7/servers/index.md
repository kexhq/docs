---
id: "guide-0-4-0-rc-7-servers"
title: "Typed servers"
description: "Keep state in a long-running process behind typed calls and casts, and serve it over HTTP with a router."
path: "/guide/0.4.0-rc.7/servers/"
draft: false
template: "page"
guide-backend: "beam"
---
The [previous chapter](../processes/) built a long-running process by hand: a sum type for the messages, a `receive` for each request, a `Process.self` return address in every message that wants an answer, and a timeout on every wait. It works, but it is a lot of ceremony for "keep a number and let others change it".

A **typed server** does the same with far less code. You describe the state as a [record](../records/), list the operations in a `serving` block, and Kex generates the messages, the replies and the waiting for you. The compiler checks every call. In the second half of the chapter you will put such a server behind an HTTP endpoint.

## A first server

Let's rebuild the ticket office from the previous chapter:

```kex filename="office.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end

  async slot giveBack(n: Integer) do
    new = New { tickets: @tickets + n }
  end
end

main do
  let office = Process.spawn(BoxOffice {})

  IO.inspect(office.remaining)
  IO.inspect(office.sell(2))
  office.giveBack(2)
  IO.inspect(office.remaining)
end
```

```output filename="OUTPUT"
Ok(100) : Result<Integer, ?>
Ok(98) : Result<Integer, ?>
Ok(100) : Result<Integer, ?>
```

Let's take it apart:

- `record BoxOffice` is the state of the server. It is an ordinary record, and its one field defaults to `100`.
- `serving BoxOffice do ... end` lists what a process holding a `BoxOffice` can do. Each operation is a `slot`.
- Inside a slot, `@tickets` reads a field of the current state, just like in a `make` block.
- The value of a slot is its answer, exactly like the result of a function. `remaining` answers `@tickets`, and `sell` answers its last line.
- `new` is the next state. More on it [below](#changing-the-state).
- `Process.spawn(BoxOffice {})` starts a new process with `BoxOffice {}` as its initial state and returns a handle of the type `Server<BoxOffice>`.
- Every slot becomes a function on that handle, so `office.sell(2)` sends a request to the server process and waits for its answer.

No message types, no `receive`, no return addresses. The process, the loop that receives requests, and the code that passes the new state to the next round are all generated.

> [!NOTE]
> If you know Erlang or Elixir: a `serving` block is a [GenServer](https://hexdocs.pm/elixir/GenServer.html). On BEAM it compiles to an OTP `gen_server`, so Erlang and Elixir code can call it like any other. Kex declares the protocol in one place and checks it, so there are no message tuples to keep in sync with the callbacks.

### Calls and casts

Look at the three slots again. `remaining` and `sell` declare what they answer with `->`, while `giveBack` starts with `async` and answers nothing. That one word decides whether the sender waits:

| Slot | Kind | The sender... |
| --- | --- | --- |
| `slot name -> T` | Call | waits for the answer, and gets a `T or! MessageError` |
| `async slot name` | Cast | drops the request off and moves on immediately |

The names come from Erlang: a **call** is like a phone call, you wait on the line until the other side answers. A **cast** is like posting a letter: it's on its way, and you go on with your day.

`remaining` and `sell` are calls. Their answers come back wrapped in `Ok`, because talking to another process can always fail: it might have crashed, or it might be too slow. `MessageError` tells you what happened:

```kex filename="stdlib"
# In the prelude:
module MessageError do
  type MessageError = Timeout | NoProcess | ServerCrashed
end
```

The constructors live in the module `MessageError`, so you always write them with it: `MessageError.Timeout`, never a bare `Timeout`. They print bare, though, as you'll see in the outputs below.

A call always declares what it answers. If there is nothing to say, but the sender still wants to know that the request was handled, declare it `-> Void`.

### Async slots

The difference is easier to see when the server has real work to do. Let's open a kitchen where cooking takes a while. `Task.sleep` stands in for the cooking, and since waiting is a side effect, both slots are `foul`, just like a [`foul` function](../functions/#side-effects):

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
  IO.printLine("Setting the tables in the meantime")

  IO.inspect(kitchen.served)
end
```

```output filename="OUTPUT"
Ordering goulash and waiting for it...
Ok("goulash is ready") : Result<String, ?>
Ordering soup and going back to the guests...
Setting the tables in the meantime
(the kitchen finished the soup)
Ok(2) : Result<Integer, ?>
```

`cook` is a call, so `main` stands at the counter for the whole 200 milliseconds, and gets the dish in its hands. `cookLater` is a cast: `main` drops off the order and immediately sets the tables, while the soup is still cooking in the other process. That's the whole point of `async`: the sender doesn't wait for work it doesn't need the result of.

Then the last line asks how many dishes were served, and the answer is `2`, not `1`. The soup was still cooking when `main` asked, and yet the answer counts it. Requests from one sender are handled in the order they were sent, and the kitchen only gets to `served` after it finished `cookLater`. So a call always sees the effect of the casts the same sender sent before it. (Requests from *other* processes can still slip in between.)

What you give up is the answer, and with it any news about failure. A cast returns as soon as the request is sent, so it can't tell you whether the server is even alive:

```kex filename="dead_letter.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  async slot giveBack(n: Integer) do
    new = New { tickets: @tickets + n }
  end

  slot close -> Reply<Integer> = Conclude(@tickets)
end

main do
  let office = Process.spawn(BoxOffice {})
  office.close

  office.giveBack(2)
  IO.printLine("giveBack sent, no complaints")
  IO.inspect(office.remaining)
end
```

```output filename="OUTPUT"
giveBack sent, no complaints
Error(NoProcess) : Result<?, MessageError>
```

`close` stopped the office, so the `giveBack` went nowhere, and nobody told us. Only the next call found out, with `NoProcess`. A letter to an address where nobody lives anymore doesn't come back either.

So which one should you use? A few rules of thumb:

- If the sender needs a value back, it's a call. There's no other way to get one.
- If the sender needs to *know* that something happened (money moved, a file was saved), make it a call too, even one that answers `-> Void`.
- If the request is a "by the way", like a log line, a counter going up, or a cache to refresh, a cast keeps the sender fast.
- When unsure, start with a call. It's easy to turn into a cast later, once you know nobody cares about the answer.

An `async slot` has no `->` and no answer. There is one exception, and that's an async slot that might stop the server, which declares `-> Async`. We'll get to it in [Stopping](#stopping). Async slots are also what [timers](#timers) send, since a timer has nobody waiting for an answer either.

### Checked calls

Since every slot is a function on `Server<BoxOffice>`, the compiler checks every call. This example won't compile:

```kex filename="wrong_calls.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end
end

let peek(office: Server<BoxOffice>) = office.remaining  # ERROR: cannot call foul function 'remaining'
                                                        # from pure context

main do
  let office = Process.spawn(BoxOffice {})
  office.sell("two")  # ERROR: `sell` expects argument 2 to be Integer, but got String
  office.refund       # ERROR: undefined function `refund` for `Server<BoxOffice>`
end
```

Calling a slot sends a message to another process, which is a side effect. So, just like `IO.printLine`, slots can only be called from `main` and `foul` functions (see [Side effects](../functions/#side-effects)). The other two are the same checks you get on any function: `sell` wants an `Integer`, and `BoxOffice` has no `refund` slot.

## Changing the state

A slot never modifies the state in place. Instead, every slot gets `new`, the state the server will continue with. It starts as a copy of the current state, and whatever it holds when the slot ends becomes the next state. You can assign its fields one by one, like `sell` does with `new.tickets = ...`, or replace the whole thing, like `giveBack` does with `new = New { tickets: @tickets + n }`. A slot that never touches `new`, like `remaining`, leaves the state as it was.

The answer and the next state are separate things: the answer is the slot's value, and the next state is `new`. That's why `sell` can answer `new.tickets`, the number after the change.

`@tickets` keeps reading the state that the request arrived with, even after `new.tickets` was assigned:

```kex filename="before_after.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot sell(n: Integer) -> String do
    new.tickets = @tickets - n
    "${@tickets} became ${new.tickets}"
  end
end

main do
  let office = Process.spawn(BoxOffice {})
  IO.printLine(office.sell(2).or("?"))
  IO.printLine(office.sell(2).or("?"))
end
```

```output filename="OUTPUT"
100 became 98
98 became 96
```

`new` and `New { ... }` work exactly as in [Records](../records/), and the original state is never mutated.

### Refusing a request

So far, `sell` happily sells more tickets than there are. A slot can refuse by returning a [`Result`](../types/result/) of its own. Keep the decision in a plain function in a `make` block, and let the slot act on it:

```kex filename="refuse.kex"
type SaleError = NotEnough(Integer)

record BoxOffice do
  tickets : Integer = 100
end

make BoxOffice do
  let selling(n: Integer) -> BoxOffice or! SaleError do
    return Error(NotEnough(@tickets)) if n > @tickets
    Ok(New { tickets: @tickets - n })
  end
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer or! SaleError do
    match this.selling(n) do
      Ok(office) => do
        new = office
        Ok(office.tickets)
      end
      Error(error) => Error(error)
    end
  end
end

foul trySelling(office: Server<BoxOffice>, n: Integer) do
  match office.sell(n) do
    Ok(left)                                 => IO.printLine("Sold ${n}, ${left} left")
    Error(SlotError.Refused(NotEnough(has))) => IO.printLine("Can't sell ${n}, only ${has} left")
    Error(SlotError.Failed(_))               => IO.printLine("The box office is gone")
  end
end

main do
  let office = Process.spawn(BoxOffice { tickets: 5 })
  trySelling(office, 3)
  trySelling(office, 3)

  # `selling` is a plain function, it works without any process:
  IO.printLine(BoxOffice { tickets: 2 }.selling(1))
end
```

```output filename="OUTPUT"
Sold 3, 2 left
Can't sell 3, only 2 left
BoxOffice { tickets: 1 }
```

`new = office` replaces the whole next state with the office that `selling` built. When `selling` refuses, the slot doesn't touch `new`, so nothing changes.

Two different things can go wrong for the sender now: the server can refuse, or the message can get lost on the way. Kex doesn't make you unwrap two layers of `Result` for that. A slot that answers `Integer or! SaleError` reaches the sender as `Integer or! SlotError<SaleError>`, and `SlotError` has one constructor for each case:

- `SlotError.Refused(reason)`: the server said no, and `reason` is the slot's own error.
- `SlotError.Failed(error)`: no answer arrived, and `error` is the usual `MessageError`.

These two are always written with `SlotError.` in front. A bare `Refused` won't compile.

> [!TIP]
> **Keep the logic in `make`, and keep `serving` thin.** `selling` is a pure function, so you can test it like any other value, as the last line of `main` does, without starting a process.

### Several clauses

A slot can be written as several pattern-matching clauses, just like a [function](../functions/#multiple-clauses). Its type is then declared separately above the clauses, with `::>`:

```kex filename="orders.kex"
type Order = Single | Group(Integer) | Backstage

record Sales do
  sold : Integer = 0
end

serving Sales do
  order ::> Order -> Integer
  slot order(Single) do
    new.sold = @sold + 1
    new.sold
  end
  slot order(Group(n)) do
    new.sold = @sold + n
    new.sold
  end
  slot order(Backstage) = -1  # backstage passes are not for sale
end

main do
  let sales = Process.spawn(Sales {})
  IO.printLine(sales.order(Single).or(0))
  IO.printLine(sales.order(Group(3)).or(0))
  IO.printLine(sales.order(Backstage).or(0))
end
```

```output filename="OUTPUT"
1
4
-1
```

`::>` has one more colon than the `:>` of a `make` block, because it declares a slot, not a function: besides the receiver, it also brings `new` and the other names of a slot into scope.

A cast has no answer, so its declaration has no arrow: `giveBack ::> Integer` declares a slot that takes an `Integer`, like the office's `giveBack`. Whether the clauses are `slot` or `async slot` is written on each clause, and they all have to agree.

### Stopping

A plain `slot name -> T` always answers right away and keeps the server running. A slot that may do something else says so with `-> Reply<T>`, and then answers on every path with one of these:

| Answer | Meaning |
| --- | --- |
| `Answer(value)` | Answer `value`, keep running |
| `Conclude(value)` | Answer `value`, then stop the server |
| `Deferred` | Answer later (see [Answering later](#answering-later)) |

`close` answers with `Conclude`, so the server ends after the answer is sent. Any later call finds nobody home:

```kex filename="stop.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end

  slot close -> Reply<Integer> = Conclude(@tickets)
end

main do
  let office = Process.spawn(BoxOffice {})
  office.sell(3)

  IO.inspect(office.close)
  IO.inspect(office.remaining)
  IO.inspect(office.alive?)
end
```

```output filename="OUTPUT"
Ok(97) : Result<Integer, ?>
Error(NoProcess) : Result<?, MessageError>
false : Bool
```

`Reply<Integer>` is only the slot's side of the story. To the caller, `close` looks like any other call and returns `Integer or! MessageError`.

A cast can stop the server too. Since nobody waits for its answer, it doesn't get a `Reply`. Instead it declares `-> Async` and ends with `Doing` to keep going, or `Done` to stop. Here the office closes itself when the last ticket is sold:

```kex filename="sold_out.kex"
record BoxOffice do
  tickets : Integer = 3
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  foul async slot sellOne -> Async do
    new.tickets = @tickets - 1
    IO.printLine("Sold one, ${new.tickets} left")
    new.tickets > 0 then Doing else Done
  end
end

main do
  let office = Process.spawn(BoxOffice {})
  office.sellOne
  office.sellOne
  IO.inspect(office.remaining)
  office.sellOne
  Task.sleep(50.millisecond)
  IO.inspect(office.alive?)
end
```

```output filename="OUTPUT"
Sold one, 2 left
Sold one, 1 left
Ok(1) : Result<Integer, ?>
Sold one, 0 left
false : Bool
```

`sellOne` prints, so it's a `foul async slot`, just like the kitchen's `cookLater`. The `Task.sleep` gives the server a moment to finish the last `sellOne`: `main` doesn't wait for a cast, so without it `alive?` could still see the server running.

### Starting and stopping hooks

Sometimes a server has to do something when it starts or ends, like opening a file or writing a log line. `starting` runs once in the new process before the first request, and `Process.spawn` returns only after it has finished. `stopping` runs once when the server stops, and can take a `StopCause` that tells why:

```kex filename="hooks.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  foul starting do
    IO.printLine("Opening the box office")
  end

  slot sell(n: Integer) -> Reply<Integer> do
    return Conclude(0) if n >= @tickets

    new.tickets = @tickets - n
    Answer(new.tickets)
  end

  foul stopping(cause: StopCause) do
    match cause do
      Concluded      => IO.printLine("Sold out!")
      Shutdown       => IO.printLine("The box office was closed")
      Crashed(crash) => IO.printLine("The box office crashed: ${crash}")
    end
  end
end

main do
  let office = Process.spawn(BoxOffice { tickets: 5 })
  IO.inspect(office.sell(3))

  let last = office.sell(3)
  Task.sleep(50.millisecond)  # give the hook time to print
  IO.inspect(last)
  IO.inspect(office.sell(3))
end
```

```output filename="OUTPUT"
Opening the box office
Ok(2) : Result<Integer, ?>
Sold out!
Ok(0) : Result<Integer, ?>
Error(NoProcess) : Result<?, MessageError>
```

Both hooks print, so both are `foul`. `starting` can also set up the initial state through `new`. Neither has a result type.

`Concluded` means a slot stopped the server itself, `Shutdown` that its [supervisor](../processes/#supervisors) shut it down, and `Crashed` that a slot failed.

> [!CAUTION]
> **Don't save important data in `stopping`.** It doesn't run when the process is killed or its machine goes down. Use it for tidying up, like closing files or logging.

## Time and waiting

### Timeouts

A call waits five seconds for its answer by default. `within:` changes that for a single call, while `.within(milliseconds)` returns a handle on the same server with a different default:

```kex filename="slow_sale.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  foul slot sell(n: Integer) -> Integer do
    Task.sleep(500.millisecond)  # the card reader is slow today
    new.tickets = @tickets - n
    new.tickets
  end
end

foul report(sold: Integer or! MessageError) do
  match sold do
    Ok(left)     => IO.printLine("${left} tickets left")
    Error(error) => IO.printLine("No answer: ${error}")
  end
end

main do
  let office = Process.spawn(BoxOffice {})

  report(office.sell(1, within: 100))
  report(office.sell(1))
  report(office.within(2000).sell(1))
end
```

```output filename="OUTPUT"
No answer: Timeout
98 tickets left
97 tickets left
```

Both also take a `Duration`, so `within: 1.second` and `.within(2.second)` work too.

Look closely at the numbers. The first call gave up after 100 milliseconds, but the office still sold that ticket: the second call answered `98`, not `99`. A timeout only means that the answer didn't arrive in time. It doesn't mean the request was ignored.

> [!CAUTION]
> **Don't retry a timed-out call blindly.** Retrying `sell(1)` could sell the same customer two tickets. Make the operation safe to repeat, for example by sending a request id that the server remembers, before you add retries.

### Answering later

Keep slots short. A server handles one request at a time, so a slow slot makes every other sender wait in line.

Sometimes a slot has to do something slow before it can answer. Instead of blocking the server, a slot declared `-> Reply<T>` can answer `Deferred`, and hand the work to a [task](../processes/#tasks). Such a slot can use `sender`, a handle to the caller waiting for this call, and the task answers it later with `sender.reply`:

```kex filename="deferred.kex"
record BoxOffice do
  tickets : Integer = 100
end

foul printSeatingPlan(tickets: Integer) -> Integer do
  Task.sleep(300.millisecond)
  tickets
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  foul slot addSeats(n: Integer) -> Reply<Integer> do
    new.tickets = @tickets + n
    let total = new.tickets
    Task.start { sender.reply(printSeatingPlan(total)) }
    Deferred
  end
end

main do
  let office = Process.spawn(BoxOffice {})

  let adding = Task.start { office.addSeats(10) }
  Task.sleep(50.millisecond)

  IO.inspect(office.remaining)
  IO.inspect(adding.await)
end
```

```output filename="OUTPUT"
Ok(110) : Result<Integer, ?>
Ok(Ok(110)) : Result<Result<Integer, ?>, ?>
```

`addSeats` ran in a task only so that `main` could ask for the remaining tickets in the meantime. That's also why its result is wrapped twice: the outer `Ok` comes from the task, the inner one from the call.

`addSeats` answers `Deferred`, so the caller keeps waiting while the server goes on with other requests. That's why `remaining` could answer while the new seating plan was still printing. Each `sender` belongs to one call, so several callers waiting at the same time each get their own answer.

`sender` is an ordinary value. A slot can also keep it in the state, and a later request can answer it, for example to make customers wait in line until more tickets go on sale. Answering is a side effect, so the slot that calls `reply` has to be `foul`, but storing a `sender` isn't.

### Timers

A server can send itself a message later. `self` is the server's own handle, and `self.after(duration)` gives you one whose casts arrive after the wait. This office puts a second batch of tickets on sale a moment after the first one sells out:

```kex filename="timer.kex"
record BoxOffice do
  tickets : Integer = 3
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  foul slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    self.after(100.millisecond).nextBatch if new.tickets <= 0
    new.tickets
  end

  async slot nextBatch do
    new.tickets = 100
  end
end

main do
  let office = Process.spawn(BoxOffice {})
  IO.printLine(office.sell(3).or(-1))
  IO.printLine(office.remaining.or(-1))
  Task.sleep(200.millisecond)
  IO.printLine(office.remaining.or(-1))
end
```

```output filename="OUTPUT"
0
0
100
```

A cast sent through `self.after` returns a `Timer`, which you can `cancel` if the message isn't needed anymore. Setting up a timer is a side effect, which is why `sell` became `foul`. Only casts can be sent this way: a server can never wait for an answer from itself.

## Private slots

Not every slot is meant for the outside world. Slots in a `private` block can only be called by the code of `BoxOffice` itself: its `serving` and `make` blocks. A `make Server<BoxOffice>` block adds plain functions to the handle. They run in the caller's process, like any function, and can call the private slots:

```kex filename="private.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  private do
    slot sell(n: Integer) -> Integer do
      new.tickets = @tickets - n
      new.tickets
    end
  end
end

make Server<BoxOffice> do
  foul sellToGroup(size: Integer) -> Integer do
    (1..size).each { |_| this.sell(1) }
    this.remaining.or(0)
  end
end

main do
  let office = Process.spawn(BoxOffice {})
  IO.printLine(office.sellToGroup(4))
end
```

```output filename="OUTPUT"
96
```

`office.sellToGroup(4)` is an ordinary function call, not a message. It sends five messages of its own: four `sell`s and a `remaining`. Calling `office.sell(1)` from `main` directly doesn't compile:

```kex filename="private_error.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  private do
    slot sell(n: Integer) -> Integer do
      new.tickets = @tickets - n
      new.tickets
    end
  end
end

main do
  let office = Process.spawn(BoxOffice {})
  office.sell(1)  # ERROR: `sell` is a private slot of `serving BoxOffice`. Only the code of
                  # `BoxOffice` itself can send it: its `serving` block, its `make` blocks, and the
                  # module that declares it
end
```

## Named servers

A handle from `Process.spawn` points to one process. If a [supervisor](../processes/#supervisors) restarts the server, the old handle points to a dead process. `Supervisor.register(BoxOffice)` starts a `BoxOffice` under a supervisor, built from the record's defaults (so every field needs one), and registers it under its type, again after every restart. `Server.of(BoxOffice)` then reaches whichever process holds that name:

```kex filename="named.kex"
record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end
end

foul buyOne -> Integer = Server.of(BoxOffice).sell(1).or(0)

main do
  Supervisor.start(restart: :only_crashed) do
    Supervisor.register(BoxOffice)
    Supervisor.register(BoxOffice, as: :matinee)
  end

  IO.printLine(buyOne)
  IO.printLine(buyOne)
  IO.printLine(Server.of(BoxOffice, as: :matinee).sell(1).or(0))
  IO.inspect(Server.of(BoxOffice, as: :encore).sell(1))
end
```

```output filename="OUTPUT"
99
98
99
Error(NoProcess) : Result<?, MessageError>
```

`buyOne` doesn't need a handle passed around: it finds the office by its type. `as:` registers a second server of the same type under another name, here for the afternoon show. Nothing is registered as `:encore`, so that call gets `NoProcess`.

## Hot code reload

BEAM can replace the code of a running program without stopping it, and servers take part in that. After a reload, the next request runs the new version of the slot, and new slots can be called on servers that were started before they existed. If the state record gained a field, the live state is rebuilt field by field, and the new field gets its default value. A field without a default can't be filled in, so give new fields a default.

When a default isn't the right value, declare an `upgrade` function in the `serving` block. It runs once on the live state, after that rebuild, and returns the state the server goes on with. Say the office starts counting the tickets it has sold. The new field can't just start at `0` on a server that has been selling all day:

```kex filename="upgrade.kex"
record BoxOffice do
  tickets : Integer = 100
  sold : Integer = 0
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  let upgrade -> BoxOffice = BoxOffice { tickets: @tickets, sold: 100 - @tickets }
end
```

This file only shows the declaration, so it has no `main`. `upgrade` runs when a server started from the old code receives its first request after the reload.

> [!TIP]
> **Test a state upgrade before you rely on it.** Code that compiles against the new record is not automatically compatible with the state of a server that is already running.

## Serving HTTP

A typed server keeps state for other processes. One of the most common places where many processes want the same state at once is a web server, so let's build one. The HTTP server lives in `Net.HTTP`, which is not part of the prelude. You could write every name in full, like `Net.HTTP.Router`, but `using Net.HTTP` brings its names in, so you can write just `Router` (see [Modules](../modules/)):

```kex filename="hello_web.kex"
using Net.HTTP

foul hello(request: Request<Binary>, context: Context) -> Response<Binary> do
  Response.text(200, "Hello from Kex!")
end

main do
  let router = Router.build.get("/", ~hello)
  let url = "http://127.0.0.1:48213"

  IO.printLine("Listening on ${url}")
  HTTP.serve(url, router)
end
```

Run it, and the program keeps running until you stop it with **Ctrl+C**:

```output filename="EXAMPLE OUTPUT"
Listening on http://127.0.0.1:48213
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
- `HTTP.serve` listens on the URL you give it and blocks until the server stops. `127.0.0.1` is this machine, so only programs on the same machine can connect. The URL is checked before anything listens: a typo, `https`, or a path like `/api` gives back an `Error` instead of a server.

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

  HTTP.serve("http://127.0.0.1:48213", router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/hello/Zo%C3%AB
curl http://127.0.0.1:48213/files/posters/summer.pdf
curl -d 'Enjoy the show!' 'http://127.0.0.1:48213/echo?seats=2'
```

```output filename="OUTPUT"
Hello, Zoë!
You asked for posters/summer.pdf
POST /echo?seats=2: Enjoy the show!
```

Captured parameters arrive already decoded, so `Zo%C3%AB` became `Zoë`. `parameter` returns a `Result`, because a handler can ask for a name that its route doesn't have.

The request body is `Binary`, raw bytes, since a client can send anything: text, an image, or garbage. `to(String)` decodes it as UTF-8 and returns an `Optional`, which is `None` if the bytes aren't valid text.

| Route path | Matches | Captures |
| --- | --- | --- |
| `/health` | Exactly `/health` | Nothing |
| `/hello/:name` | `/hello/Ada`, `/hello/Bob` | `name` |
| `/files/*path` | `/files/a`, `/files/a/b/c.txt` | `path`, the rest of the path |

The router tries routes in the order you declared them, and the first match wins. Besides `get` and `post`, there are `put`, `patch`, `delete`, `head` and `options`, and `route(method, path, handler)` for anything else.

### Building responses

`Response.text(status, text)` sends UTF-8 text, and `Response.empty(204)` sends no body at all. For anything else, `Response.binary` takes the bytes and the headers. This handler answers with JSON, but it won't compile yet:

```kex filename="json_try.kex"
using Net.HTTP

foul status(request: Request<Binary>, context: Context) -> Response<Binary> do
  let body = JSON.stringify({ show: "Tavaszi koncert", tickets: 97 })
  let headers = Headers.empty.add("Content-Type", "application/json").try
  # ERROR: `.try` can fail, and `status` returns Net.HTTP.Response<Binary>, which cannot hold
  # the failure: return a Result or an Optional, or handle it with `trying` or a `rescue`
  Response.binary(200, body.to(Binary).try, headers)
  # ERROR: (the same error for this `.try`)
end

main do
  HTTP.serve("http://127.0.0.1:48213", Router.build.get("/status", ~status))
end
```

`Headers.add` returns a `Result`, since a header name or value can be invalid, and `to(Binary)` returns an `Optional`. A handler must always return a response, so it has no way to pass a failure up with `.try`. Give a fallback with `or` instead:

```kex filename="json.kex"
using Net.HTTP

foul status(request: Request<Binary>, context: Context) -> Response<Binary> do
  let body = JSON.stringify({ show: "Tavaszi koncert", tickets: 97 })
  let headers = Headers.empty.add("Content-Type", "application/json").or(Headers.empty)
  Response.binary(200, body.to(Binary).or(Binary.empty), headers)
end

main do
  HTTP.serve("http://127.0.0.1:48213", Router.build.get("/status", ~status))
end
```

```sh filename="Terminal"
curl -i http://127.0.0.1:48213/status
```

```output filename="OUTPUT"
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 39
Connection: keep-alive

{"show":"Tavaszi koncert","tickets":97}
```

## A ticket office on the web

Time to put the two halves of this chapter together. The server handles every request in a process of its own, so many visitors can be served at the same time. That also means that handlers can't share a `var`. This compiles, but every request fails:

```kex filename="shared_var.kex"
using Net.HTTP

main do
  var visits = 0

  let router = Router.build.get("/", do |request, context|
    visits += 1  # runs in another process: every request answers 500
    Response.text(200, "Visit number ${visits}")
  end)

  HTTP.serve("http://127.0.0.1:48213", router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/
```

```output filename="OUTPUT"
Internal Server Error
```

The handler block tries to change a `var` that belongs to `main`, but it runs in a different process, which can't reach it. The compiler doesn't catch this mistake yet.

State that several requests share belongs in a typed server. A handler doesn't have to be a named function: a block with `|request, context|` works too, and it can use the bindings around it, like the `office` server handle:

```kex filename="office_web.kex"
using Net.HTTP

record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end
end

main do
  let office = Process.spawn(BoxOffice {})

  let router = Router.build
    .get("/tickets", do |request, context|
      Response.text(200, "${office.remaining.or(0)} tickets left for the concert")
    end)
    .post("/tickets/buy", do |request, context|
      let left = office.sell(1).or(0)
      Response.text(200, "Here is your ticket, ${left} left")
    end)

  IO.printLine("Listening on http://127.0.0.1:48213/")
  HTTP.serve("http://127.0.0.1:48213", router)
end
```

```sh filename="Terminal"
curl http://127.0.0.1:48213/tickets
curl -X POST http://127.0.0.1:48213/tickets/buy
curl -X POST http://127.0.0.1:48213/tickets/buy
curl http://127.0.0.1:48213/tickets
```

```output filename="OUTPUT"
100 tickets left for the concert
Here is your ticket, 99 left
Here is your ticket, 98 left
98 tickets left for the concert
```

Every request runs in its own process, but they all talk to the same `BoxOffice` server. The server handles one request at a time, so two visitors buying a ticket at the same moment can never both see `99`.

### Starting and stopping from code

`HTTP.serve` is the right choice when serving HTTP is all your program does. `HTTP.start` starts the server in the background and returns a handle instead, which is useful in tests or when the program has other work to do. Port `0` asks the operating system for any free port, and `url` tells you which one it picked:

```kex filename="start_stop.kex"
using Net.HTTP

main do
  let router = Router.build.get("/", do |request, context|
    Response.text(200, "Hello!")
  end)

  let server = HTTP.start("http://127.0.0.1:0", router).try

  IO.printLine("Listening on ${server.url}")
  IO.printLine(server.running?)

  let report = server.stop.try
  IO.printLine("Completed ${report.completed}, forced ${report.forced}")
  IO.printLine(server.running?)
end
```

```output filename="EXAMPLE OUTPUT"
Listening on http://127.0.0.1:58761
true
Completed 0, forced 0
false
```

The port changes from run to run. The handle has the type `Server.Running`. This `Server` is `Net.HTTP.Server`, brought in by `using Net.HTTP`, a different module from the typed `Server<BoxOffice>` of the first half.

`stop` shuts down gracefully: it stops accepting new connections and gives running handlers a grace period (ten seconds by default) to finish. The report says how many requests completed and how many had to be cut off.

The server is bounded by default: it reads at most 10 MiB of request body and runs at most 1024 handlers at once. `HTTP.start` and `HTTP.serve` accept a `ServerOptions` record as a third argument to change these limits. A route that expects large uploads can also read the body piece by piece instead of all at once: add it with `streaming: true` (`kex -s Router.route` shows an example). The [Networking](../networking/) chapter shows how to call this server from Kex with an HTTP client.

Continue with [Networking](../networking/).
