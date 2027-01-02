---
package: prelude
version: "0.5.0-alpha.1-dev"
source: supervisor.kex
title: Supervisor
entities:
  - { kind: module, name: "Supervisor" }
---

# Supervisor

## module `Supervisor`

Supervision trees: processes that restart the processes under them when they crash.

### `start` (foul)

```kex
start(restart: Atom, children: Block<[(Atom, Block<Process<A>>)]>) -> Result<Process<A>, Any>
start(restart: Atom, children: [(Atom, Block<Process<A>>)]) -> Result<Process<A>, Any>
```

Starts a supervisor over the children its block lists, one per line: +Supervisor.worker+s and nested +Supervisor.supervisor+s. When a child crashes, `restart` decides which children restart:

- `:only_crashed`: the crashed child
- `:crashed_and_newer`: it and the children listed after it
- `:all`: every child

The interpreter (`kex -R`) supports only `:only_crashed`, and no nested supervisors.

**Parameters**

  - `restart` — the restart strategy
  - `children` — the block listing the children

**Returns**: the supervisor, or why it failed to start

**Examples**

```kex
using Supervisor
start(restart: :only_crashed) do
  worker { startCache() }
  supervisor(restart: :all) do
    worker { startPool() }
    worker { startListener() }
  end
end
```

### `worker`

```kex
worker(start: Block<Process<A>>) -> (Atom, Block<Process<A>>)
```

Returns a child spec whose block is run to start the child and again to restart it. The block must spawn the worker and return it.

**Parameters**

  - `start` — the block that spawns the worker

**Returns**: the worker spec

**Examples**

```kex
Supervisor.worker { spawn do cacheLoop([]) end }
```

### `supervisor`

```kex
supervisor(restart: Atom, children: Block<[(Atom, Block<Process<A>>)]>) -> (Atom, Block<Process<A>>)
supervisor(restart: Atom, children: [(Atom, Block<Process<A>>)]) -> (Atom, Block<Process<A>>)
```

Returns a child spec for a supervisor over the children its block lists, one per line.

The parent starts it, and restarts it with all its children when the parent's strategy says so. `restart` takes the same strategies as `Supervisor.start`. It needs the BEAM backend (plain `kex`); `kex -R` does not support it.

**Parameters**

  - `restart` — `:only_crashed`, `:all` or `:crashed_and_newer`
  - `children` — the block listing its children

**Returns**: the supervisor spec

**Examples**

```kex
Supervisor.supervisor(restart: :all) do
  Supervisor.worker { startPool() }
  Supervisor.worker { startListener() }
end
```

### `register`

```kex
register(kind: Type<X>, as: Atom) -> (Atom, Block<Process<Any>>)
```

Returns a child spec for a server of the type `kind` names, started from that type's field defaults and registered under the type, so `Server.of(kind)` finds it. The name stays when the supervisor restarts the server, while a handle `Process.spawn` gave names one process only.

Every field of the type needs a default; give the server its starting work in a `starting` hook. The registry is the node's own.

`as: name` registers a second server of the type, and `key: k` one of many; `Server.of` takes the same label.

**Parameters**

  - `kind` — the server's state type

**Returns**: the child spec

**Examples**

```kex
Supervisor.start(restart: :only_crashed) do
  Supervisor.register(RateLimiter)
end
Server.of(RateLimiter).allowed?   # => Ok(true)
```
