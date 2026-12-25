---
id: "guide-0-4-0-rc-7-processes"
title: "Processes and tasks"
description: "Spawn lightweight processes, send them typed messages, run tasks, and restart crashed workers with supervisors."
path: "/guide/0.4.0-rc.7/processes/"
draft: false
template: "page"
guide-backend: "beam"
---
Every program so far did one thing at a time. Real programs rarely have that luxury: a web server answers many visitors at once, and a download should not freeze the rest of the application.

Kex takes its answer from [Erlang](https://en.wikipedia.org/wiki/Erlang_(programming_language)) and runs on the same virtual machine, [BEAM](https://en.wikipedia.org/wiki/BEAM_(Erlang_virtual_machine)). Work is split into **processes**: small, isolated workers that share no memory and talk to each other only by sending messages. This is called the [actor model](https://en.wikipedia.org/wiki/Actor_model). A BEAM process is not an operating-system process or thread. It costs a few kilobytes, so a program can easily run hundreds of thousands of them.

> [!NOTE]
> The examples in this chapter run on the BEAM backend, which is what a plain `kex file.kex` uses. The tree-walking interpreter (`kex -R`) runs the basics, such as messages, timeouts and tasks, but [monitors](#when-a-process-fails) and [links](#links) have no effect there, and its [supervisors](#supervisors) are limited.

## Spawning a process

`spawn do ... end` starts a new process that runs the block, and returns right away:

```kex filename="spawn.kex"
main do
  spawn do
    IO.printLine("Hello from another process!")
  end

  IO.printLine("Hello from main!")
  Task.sleep(100.millisecond)
end
```

```output filename="EXAMPLE OUTPUT"
Hello from main!
Hello from another process!
```

The two lines might also come out the other way around. Both processes run at the same time, and nothing says which one reaches `IO.printLine` first. If you run the example a few times, you will probably see both orders.

`Task.sleep` makes `main` wait a little before it finishes. When `main` ends, the whole program ends, including every process it started. Without the sleep, the other process might never get the chance to say hello.

> [!NOTE]
> Sleeping is fine for a first example, but guessing how long something takes is a poor way to wait. The rest of this chapter waits for a message or a result instead.

### Nothing is shared

A spawned block can read the bindings around it, but it gets its own copy of their values. Changing a `var` afterwards does not reach into the other process:

```kex filename="copies.kex"
main do
  var tickets = 100

  spawn do
    Task.sleep(50.millisecond)
    IO.printLine("Inside: ${tickets}")
  end

  tickets = 50
  Task.sleep(500.millisecond)
  IO.printLine("Outside: ${tickets}")
end
```

```output filename="OUTPUT"
Inside: 100
Outside: 50
```

The process saw `100`, the value at the moment it was spawned. Because processes never share memory, two of them can't step on each other's data, and you never need locks. If processes want to work together, they have to send messages.

## Sending messages

`spawn` returns a handle to the new process, often called a *pid* (process identifier), as in Erlang. Calling `send` on it puts a message into the process's **mailbox**, and `receive` takes the next message out:

```kex filename="greeter.kex"
main do
  let greeter = spawn do
    receive do
      name => IO.printLine("Hello, ${name}!")
    end
  end

  greeter.send("Ada")
  Task.sleep(100.millisecond)
end
```

```output filename="OUTPUT"
Hello, Ada!
```

`receive` looks like `match`, with two differences. When no message in the mailbox matches any of its arms, it waits until one that does arrives. And its arms can't have `when` guards, so check a condition inside the arm instead. Here the single arm `name => ...` matches anything, and binds the message to `name`.

`send` never waits and never fails. It drops the message into the mailbox, even when the receiver has already finished. A sent message is not a proof that anyone read it.

### Typed processes

The handle has the type `Process<Message>`, where `Message` is the type of the messages the process accepts. In the previous example the compiler couldn't know what the greeter wants, so it accepted any message at all. Annotate the handle, and the compiler checks every `send`.

This example won't compile:

```kex filename="wrong_message.kex"
main do
  let greeter : Process<String> = spawn do
    receive do
      name => IO.printLine("Hello, ${name}!")
    end
  end

  greeter.send(42) # ERROR: `send` expects argument 2 to be String, but got Integer
end
```

Sending a number to a process that expects names is now caught before the program runs.

Most processes understand more than one kind of message. A [sum type](../types/#sum-types) describes them all, and the arms of `receive` take them apart with [patterns](../patterns/):

```kex filename="printer.kex"
type Job = Print(String) | SwitchOff

main do
  let printer : Process<Job> = spawn do
    loop do
      receive do
        Print(name) => IO.printLine("Printing a ticket for ${name}")
        SwitchOff   => break
      end
    end
    IO.printLine("The printer is off")
  end

  printer.send(Print("Ada"))
  printer.send(Print("Grace"))
  printer.send(SwitchOff)
  printer.send(Print("Zoë"))

  Task.sleep(500.millisecond)
  IO.printLine(printer.alive?)
end
```

```output filename="OUTPUT"
Printing a ticket for Ada
Printing a ticket for Grace
The printer is off
false
```

The printer keeps receiving in a `loop` until `SwitchOff` arrives, then `break`s out and finishes. Messages from one sender arrive in the order they were sent, so both tickets are printed before the printer goes off. Zoë's ticket is sent to a process that no longer exists, and silently goes nowhere. `alive?` confirms that the printer has finished.

### Getting an answer

So far messages went one way only. To get an answer, the receiver needs to know where to send it. `Process.self` returns the handle of the current process, so you can put it into the message as a return address:

```kex filename="reply.kex"
type Greeting = Greet(Process<String>, String)

main do
  let greeter : Process<Greeting> = spawn do
    receive do
      Greet(sender, name) => sender.send("Hello, ${name}!")
    end
  end

  greeter.send(Greet(Process.self, "Ada"))

  receive do
    reply => IO.printLine(reply)
  end
end
```

```output filename="OUTPUT"
Hello, Ada!
```

`Greet(Process<String>, String)` reads as "a greeting carries a process that accepts strings, and a name". The greeter sends its answer to that process, which is `main`, and `main` waits for it with its own `receive`.

Sending yourself along with a message is so common that `sendFrom` does it for you. It wraps the message into a `(sender, message)` tuple, and `receive do |sender|` unwraps it on the other side:

```kex filename="send_from.kex"
main do
  let clerk = spawn do
    receive do |customer|
      "standing" => customer.send("Here you go, enjoy the show!")
      other      => customer.send("Sorry, no ${other} tickets left")
    end
  end

  clerk.sendFrom("standing")

  receive do
    answer => IO.printLine(answer)
  end
end
```

```output filename="OUTPUT"
Here you go, enjoy the show!
```

### Waiting with a timeout

When no message matches, a `receive` waits forever. That's rarely what you want: if the other process crashed or forgot to answer, your program would hang. `after timeout:` sets a limit, in milliseconds or as a `Duration` such as `500.millisecond`:

```kex filename="timeout.kex"
main do
  receive do
    message => IO.printLine(message)
  after timeout: 500
    IO.printLine("Nobody wrote to me :(")
  end
end
```

```output filename="OUTPUT"
Nobody wrote to me :(
```

The `after` branch has no pattern and no arrow. It runs when nothing arrived in time, and its body ends at the `receive`'s own `end`.

The greeter from before answers only once, then it reaches the end of its block and exits. A timeout makes that visible instead of hanging:

```kex filename="one_shot.kex"
type Greeting = Greet(Process<String>, String)

main do
  let greeter : Process<Greeting> = spawn do
    receive do
      Greet(sender, name) => sender.send("Hello, ${name}!")
    end
  end

  greeter.send(Greet(Process.self, "Ada"))
  greeter.send(Greet(Process.self, "Bob"))

  (1..2).each do |_|
    receive do
      reply => IO.printLine(reply)
    after timeout: 500
      IO.printLine("No reply :(")
    end
  end
end
```

```output filename="OUTPUT"
Hello, Ada!
No reply :(
```

Bob's greeting went to a greeter that had already finished, so instead of hanging, `main` took the `after` branch.

> [!TIP]
> **Always put a timeout on a `receive` that waits for an answer.** A missing reply then becomes a branch you handle, not a program that hangs.

A `receive` with only an `after` branch is a plain wait, and `after timeout: 0` checks the mailbox without waiting at all.

## Long-running processes

A process that answers only once is not very useful. To keep one alive, it has to receive again after handling a message. Let's build a ticket office for a concert, with 100 tickets to sell:

```kex filename="office.kex"
type OfficeMessage = SellOne | HowMany(Process<Integer>) | Stop

foul office(tickets: Integer) do
  receive do
    SellOne => office(tickets - 1)
    HowMany(sender) => do
      sender.send(tickets)
      office(tickets)
    end
    Stop => IO.printLine("The office is closed with ${tickets} tickets left")
  end
end

main do
  let theOffice : Process<OfficeMessage> = spawn do
    office(100)
  end

  theOffice.send(SellOne)
  theOffice.send(SellOne)
  theOffice.send(HowMany(Process.self))

  receive do
    n => IO.printLine("${n} tickets left for the concert")
  after timeout: 1000
    IO.printLine("The office is silent")
  end

  theOffice.send(Stop)
  Task.sleep(100.millisecond)
end
```

```output filename="OUTPUT"
98 tickets left for the concert
The office is closed with 98 tickets left
```

`office` is a `foul` function, since receiving and sending are side effects. Each arm calls `office` again with the next state: `SellOne` continues with one ticket less, while `HowMany` answers and continues with the same number. The state lives in the function's parameter, so nothing is ever mutated. `Stop` simply doesn't call `office` again, so the process ends.

> [!NOTE]
> In most languages a function that calls itself forever would eventually run out of stack. A call that is the last thing a function does is a [tail call](https://en.wikipedia.org/wiki/Tail_call), and BEAM runs it without growing the stack, so a process can loop like this for years.

The same process can also be written with a `var` and a `loop`. The `var` belongs to the process, so this is just as safe:

```kex filename="office_loop.kex"
  let theOffice : Process<OfficeMessage> = spawn do
    var tickets = 100
    loop do
      receive do
        SellOne         => tickets -= 1
        HowMany(sender) => sender.send(tickets)
        Stop            => break
      end
    end
    IO.printLine("The office is closed with ${tickets} tickets left")
  end
```

Swap this block into `main`, drop the `office` function, and the program prints exactly the same two lines.

Choosing between them is a matter of taste. The recursive version makes every state change explicit, while the loop reads more like a classic event loop.

> [!TIP]
> **Give every long-running process a way to stop.** A `Stop` message lets its owner shut it down deliberately, instead of leaving it waiting in the background.

### Finding a process by name

Passing a handle to everyone who needs it can be inconvenient. `Process.register` gives a process a name, an atom, and `Process.whereIs` looks it up again. Since a process with that name might not exist, `whereIs` returns an [`Optional`](../types/optional/):

```kex filename="names.kex"
foul clerk do
  receive do |customer|
    kind => do
      customer.send("Here is your ${kind} ticket")
      clerk
    end
  end
end

main do
  let pid = spawn do clerk end
  Process.register(pid, :clerk)

  match Process.whereIs(:clerk) do
    Just(c) => c.sendFrom("standing")
    None    => IO.printLine("Nobody is at the box office")
  end

  receive do
    answer => IO.printLine(answer)
  after timeout: 1000
    IO.printLine("No answer")
  end

  IO.inspect(Process.whereIs(:usher))
end
```

```output filename="OUTPUT"
Here is your standing ticket
None : Optional
```

Names become really useful with supervisors (see below), which may replace a crashed process with a new one. When the new process registers the name again, the name points to it, while an old handle would still point to the dead one.

## When a process fails

Processes crash. A bug, a missing file, or a lost connection can end one at any moment. Erlang's famous motto is "let it crash": instead of guarding every line against every possible error, let the failing process die, and let another process notice and deal with it.

`pid.kill(reason)` ends a process with a reason, so `Process.self.kill(...)` is a handy way to simulate a crash. A process can ask to be told when another one ends by **monitoring** it:

```kex filename="monitor.kex"
main do
  let worker = spawn do
    receive do
      :boom => Process.self.kill(:paper_jam)
    end
  end

  worker.monitor
  worker.send(:boom)

  receive do
    (_, _, :process, _, reason) => IO.printLine("The worker is down: ${reason}")
  after timeout: 1000
    IO.printLine("Nothing happened")
  end
end
```

```output filename="OUTPUT"
The worker is down: :paper_jam
```

When the monitored process ends, the watcher receives a `(:DOWN, reference, :process, pid, reason)` tuple. These are the same messages Erlang uses, so the reference and the pid are Erlang values that differ on every run. The pattern ignores them and keeps only the reason. A process that simply reaches the end of its block exits with the reason `:normal`.

A monitor works in one direction: the watcher is told, and nothing else happens to it. `monitor` returns a reference. Call `demonitor` on it when you no longer want to be told.

### Links

A **link** ties two processes together in both directions. If either one exits abnormally, the other one is taken down as well. This is what you want for processes that make no sense without each other:

```kex filename="link.kex"
main do
  let middle = spawn do
    let worker = spawn do
      receive do
        :boom => Process.self.kill(:paper_jam)
      end
    end

    worker.link
    worker.send(:boom)
    Task.sleep(500.millisecond)
    IO.printLine("middle survived")   # never printed
  end

  middle.monitor

  receive do
    (_, _, :process, _, reason) => IO.printLine("middle is down: ${reason}")
  after timeout: 1000
    IO.printLine("Nothing happened")
  end
end
```

```output filename="OUTPUT"
middle is down: :paper_jam
```

`middle` linked itself to `worker`, so when the worker crashed, `middle` went down with the same reason, before it could print anything.

> [!NOTE]
> `main` itself is treated differently. Instead of being killed, it receives an `(:EXIT, pid, reason)` message when a linked process crashes, so a crash elsewhere doesn't end your whole program without warning.

Here is everything you can do with a process handle so far:

| Spelling | Meaning |
| --- | --- |
| `pid.send(message)` | Put `message` into the process's mailbox |
| `pid.sendFrom(message)` | Send `(Process.self, message)` |
| `pid.alive?` | `true` while the process is running |
| `pid.monitor` | Get a `:DOWN` message when the process ends |
| `pid.link` | Exit together with the process if either crashes |
| `pid.unlink` | Remove the link |
| `Process.self` | The current process |
| `pid.kill(reason)` | End a process with `reason` |
| `Process.register(pid, :name)` | Give a process a name |
| `Process.whereIs(:name)` | Find a named process, as an `Optional` |

## Tasks

Often you don't need a long-running process at all. You just want to compute something in the background and pick up the result later. `Task.start` runs a block in a new process, and `await` waits for its value:

```kex filename="tasks.kex"
main do
  let sum = Task.start { (1..10).sum }
  let shout = Task.start { "Zoë".upperCase }

  IO.inspect(sum.await)
  IO.inspect(shout.await)
end
```

```output filename="OUTPUT"
Ok(55) : Result<Integer, ?>
Ok("ZOË") : Result<String, ?>
```

`await` returns a [`Result`](../types/result/), since the work might fail in the other process. No `spawn`, `send` or `receive` was needed. `Task` is an ordinary library built on top of them.

The real benefit shows when the work is slow. Start every task first, then wait for them:

```kex filename="harvest.kex"
foul harvest(fruit: String) -> String do
  Task.sleep(1.second)  # picking takes a while
  "a crate of ${fruit}s"
end

main do
  let started = DateTime.now

  let plum = Task.start { harvest("plum") }
  let apricot = Task.start { harvest("apricot") }
  let pear = Task.start { harvest("pear") }

  IO.printLine(plum.await)
  IO.printLine(apricot.await)
  IO.printLine(pear.await)

  let seconds = started.until(DateTime.now).wholeSeconds
  IO.printLine("Done in about ${seconds} second(s)")
end
```

```output filename="OUTPUT"
a crate of plums
a crate of apricots
a crate of pears
Done in about 1 second(s)
```

Three crates that each take a second to fill were done in about one second, because they were picked at the same time. If you awaited each task right after starting it, the program would take three seconds.

For a whole list of tasks, `Task.awaitAll` waits for each of them and returns their results in order:

```kex filename="await_all.kex"
main do
  let tasks = (1..5).items.map { |n| Task.start { n * n } }
  IO.printLine(Task.awaitAll(tasks))
end
```

```output filename="OUTPUT"
[Ok(1), Ok(4), Ok(9), Ok(16), Ok(25)]
```

### Failures and timeouts

A task that crashes doesn't take the caller down. Its `await` returns an `Error` instead:

```kex filename="task_failure.kex"
foul harvest(fruit: String) -> String do
  Process.self.kill(:no_such_tree) if fruit == "banana"
  "a crate of ${fruit}s"
end

main do
  let plum = Task.start { harvest("plum") }
  let banana = Task.start { harvest("banana") }

  match banana.await(1000) do
    Ok(crate)     => IO.printLine("We picked ${crate}!")
    Error(reason) => IO.printLine("No luck: ${reason}")
  end

  IO.inspect(plum.await(1000))
end
```

```output filename="OUTPUT"
No luck: (:exit, :no_such_tree)
Ok("a crate of plums") : Result<String, ?>
```

The reason arrives wrapped in an `(:exit, reason)` tuple, which tells a crash apart from other failures such as `:timeout`.

`await(1000)` waits at most a second. A task that takes longer gives `Error(:timeout)`, but it is not cancelled. It keeps running, and you can wait for it again:

```kex filename="task_timeout.kex"
main do
  let slow = Task.start do
    Task.sleep(2.second)
    "finally"
  end

  IO.inspect(slow.await(100))
  IO.inspect(slow.await(5000))
end
```

```output filename="OUTPUT"
Error(:timeout) : Result<?, Atom>
Ok("finally") : Result<String, ?>
```

> [!CAUTION]
> A task delivers its result once. After a successful `await`, awaiting the same task again returns an `Error`, so keep the value instead of awaiting twice.

## Supervisors

Monitors tell you that a process died. A **supervisor** goes one step further: it watches a group of processes and restarts the ones that crash. Supervisors can watch other supervisors, which forms a [supervision tree](https://en.wikipedia.org/wiki/Erlang_(programming_language)#Supervision_trees), the backbone of every larger Erlang system.

`Supervisor.start` takes a restart strategy and a block that lists the children. `Supervisor.worker` describes one child with a block that spawns it and returns its handle. The supervisor runs the same block again whenever it has to restart that child.

Let's put the ticket office under supervision, and cut its power:

```kex filename="supervised_office.kex"
type OfficeMessage = SellOne | HowMany(Process<Integer>) | PowerCut

foul office(tickets: Integer) do
  receive do
    SellOne => office(tickets - 1)
    HowMany(sender) => do
      sender.send(tickets)
      office(tickets)
    end
    PowerCut => Process.self.kill(:power_cut)
  end
end

foul startOffice -> Process<OfficeMessage> do
  IO.printLine("Opening an office with 100 tickets")
  let pid : Process<OfficeMessage> = spawn do office(100) end
  Process.register(pid, :office)
  pid
end

foul tellOffice(message: OfficeMessage) do
  Process.whereIs(:office).map { |pid| pid.send(message) }
end

foul ticketsLeft -> Integer do
  tellOffice(HowMany(Process.self))
  receive do
    n => n
  after timeout: 1000
    -1
  end
end

main do
  BEAM.logger.set_primary_config(:level, :critical)

  let started = Supervisor.start(restart: :only_crashed) do
    Supervisor.worker { startOffice }
  end
  IO.printLine(started.ok?)

  tellOffice(SellOne)
  tellOffice(SellOne)
  IO.printLine("${ticketsLeft} tickets left")

  tellOffice(PowerCut)
  Task.sleep(100.millisecond)
  IO.printLine("${ticketsLeft} tickets left")
end
```

```output filename="OUTPUT"
Opening an office with 100 tickets
true
98 tickets left
Opening an office with 100 tickets
100 tickets left
```

The power cut killed the office process, and the supervisor immediately opened a new one. Because `startOffice` registers each new office as `:office`, `tellOffice` and `ticketsLeft` keep working without knowing that anything happened.

The two tickets we sold are for sale again, though, so two people might end up with the same seat. The state lived in the crashed process and died with it. A restart brings back a known-good state, not the state from the moment of the crash. Anything that must survive a crash has to be stored somewhere else, for example in a file or a database.

> [!NOTE]
> On BEAM, every restart is logged as a multi-line supervisor report. That's what you want in production, but it would bury the output of this example. The first line of `main` raises the log level to keep the example quiet. `BEAM.logger` calls Erlang's `logger` module directly.

### Restart strategies

When one child crashes, the strategy decides which of its siblings restart with it:

| Strategy | Restarts | Erlang/OTP name |
| --- | --- | --- |
| `:only_crashed` | Only the crashed child | `one_for_one` |
| `:crashed_and_newer` | The crashed child, and the children listed after it | `rest_for_one` |
| `:all` | Every child of the supervisor | `one_for_all` |

`Supervisor.supervisor` nests a supervisor with its own strategy, so one tree can mix them. Let's staff a concert venue. The website can fail on its own, but the scanner at the door and the gate it opens only work together:

```kex filename="venue.kex"
foul staff do
  receive do
    :crash => Process.self.kill(:crash)
  end
end

foul hire(name: Atom) -> Process<Atom> do
  IO.printLine("starting ${name}")
  let pid : Process<Atom> = spawn do staff end
  Process.register(pid, name)
  pid
end

foul crash(name: Atom) do
  IO.printLine("-- crashing ${name}")
  Process.whereIs(name).map { |pid| pid.send(:crash) }
  Task.sleep(100.millisecond)
end

foul openVenue do
  using Supervisor, only: [worker, supervisor]

  Supervisor.start(restart: :only_crashed) do
    worker { hire(:website) }
    supervisor(restart: :all) do
      worker { hire(:scanner) }
      worker { hire(:gate) }
    end
  end
end

main do
  BEAM.logger.set_primary_config(:level, :critical)

  openVenue
  crash(:website)
  crash(:gate)
end
```

```output filename="OUTPUT"
starting :website
starting :scanner
starting :gate
-- crashing :website
starting :website
-- crashing :gate
starting :scanner
starting :gate
```

When the website crashed, the top supervisor (`:only_crashed`) restarted only the website. When the gate crashed, its own supervisor (`:all`) restarted both the scanner and the gate.

`using Supervisor, only: [worker, supervisor]` lets the block say `worker` and `supervisor` instead of `Supervisor.worker` and `Supervisor.supervisor`. See [Modules](../modules/) for more on `using`.

> [!CAUTION]
> The interpreter (`kex -R`) supports only a single, flat `:only_crashed` supervisor. Nested supervisors and the other strategies need the BEAM backend.

## Processes on several machines

A named BEAM instance is called a **node**, and nodes that share a secret cookie can connect to each other. Start a program as a node with `--sname` (or `--name` for a fully qualified host name) and `--cookie`:

```sh
kex --sname shop --cookie secret shop.kex
```

The `Node` module tells you about the current node. It is outside the prelude, so write `Node.alive?` in full, or add `using Node`:

```kex filename="node.kex"
main do
  IO.printLine(Node.alive?)
  IO.printLine(Node.self)
end
```

```output filename="OUTPUT"
false
:nonode@nohost
```

Without a name, the program is not a node. Start it with `kex --sname kexguide node.kex`, and it prints `true` and a name such as `:kexguide@yourhost`.

Once two nodes are connected with `Node.connect`, a `Process` handle from one node works on the other: `send`, `link` and `monitor` cross the network unchanged. `Node.send(node, :name, message)` sends to a registered process on another node, and `Node.spawn(node) do ... end` runs a block there.

> [!IMPORTANT]
> **Treat the cookie as a password.** Anyone with it can run code on your nodes. Keep it out of source control, and don't expose a development cluster to untrusted networks.

Plain data such as numbers, strings, lists, tuples and records crosses between nodes as it is. Anything that carries a function, like a lambda, needs the same compiled code on both sides. Remote calls can also fail in new ways, since the network between the nodes can break, so always wait for remote answers with a timeout.

Writing every request and reply by hand gets repetitive once a process has more than a few operations. The next chapter introduces typed servers, which generate this plumbing for you.

Continue with [Typed servers](../servers/).
