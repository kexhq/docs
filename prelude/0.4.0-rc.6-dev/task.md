---
package: prelude
version: "0.4.0-rc.6-dev"
source: task.kex
title: Task
entities:
  - { kind: type, name: "Task" }
  - { kind: module, name: "Task" }
  - { kind: make, name: "Task<X>" }
---

# Task

Running one piece of work in another process and awaiting its result.

`Task.start` starts the work at once and returns a handle; `await` collects the answer:

```kex
let a = Task.start do expensiveThing(1) end
let b = Task.start do expensiveThing(2) end
(a.await, b.await)
```

## type `Task<A>`

A handle on work running in another process, whose result you can await.

Created by `Task.start`.

### Functions

#### `await`

```kex
await -> Result<X, Any>
```

Waits for the task's result, with no time limit.

**Returns**: the result or failure reason

**Examples**

```kex
Task.start do 1 + 1 end.await   # => Ok(2)
```

```kex
await(timeout: Duration | Integer) -> Result<X, Any>
```

Waits for the task's result, giving up after `timeout`: a Duration, or Integer milliseconds.

Returns `Error(:timeout)` if the task has not finished in time. The task keeps running.

**Parameters**

  - `timeout` — how long to wait: a Duration, or Integer milliseconds

**Returns**: the result or failure reason

**Examples**

```kex
let t = Task.start do Task.sleep(2.second) end
t.await(100)               # => Error(:timeout)
t.await(100.millisecond)   # the same, as a Duration
```

## module `Task`

Running work in another process and collecting the answer.

### `sleep` (foul)

```kex
sleep(duration: Duration | Integer) -> Void
```

Suspends the calling process for `duration`, a Duration, or Integer milliseconds. A negative duration counts as zero.

**Parameters**

  - `duration` — how long to sleep: a Duration, or Integer milliseconds

**Examples**

```kex
Task.sleep(500)   # or Task.sleep(500.millisecond)
```

### `start` (foul)

```kex
start(f: Block<X>) -> Task<X>
```

Runs `f` in a new process and returns a handle on its result.

The block starts at once. To run several pieces of work at the same time, start all the tasks first and await them afterwards.

**Parameters**

  - `f` — the work to run

**Returns**: a handle on the result

**Examples**

```kex
let t = Task.start do 1 + 1 end
t.await   # => Ok(2)
```

_Two pieces of work at once_

```kex
let a = Task.start do slowThing("a") end
let b = Task.start do slowThing("b") end
(a.await, b.await)
```

### `awaitAll` (foul)

```kex
awaitAll(tasks: [Task<X>]) -> [Result<X, Any>]
```

Waits for every task in `tasks` and returns their results in the same order.

Each result is a `Result`, as from `await`, so one failed task does not lose the others' results.

**Parameters**

  - `tasks` — the tasks to wait for

**Returns**: their results, in order

**Examples**

```kex
let tasks = [Task.start do 1 end, Task.start do 2 end]
Task.awaitAll(tasks)   # => [Ok(1), Ok(2)]
```

_Fanning work out over a list_

```kex
let results = Task.awaitAll(paths.map { |p| Task.start do process(p) end })
```
