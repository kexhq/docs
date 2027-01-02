---
package: prelude
version: "0.5.0-alpha.1-dev"
source: system.kex
title: System
entities:
  - { kind: module, name: "System" }
  - { kind: record, name: "RunResult" }
  - { kind: function, name: "die" }
---

# System

## module `System`

Exiting the program, finding out what platform it runs on, and running other programs.

```kex
System.OS          # => :macos
System.posix?      # => true
System.exit(1)     # ends the program with status 1
System.run("git", ["rev-parse", "HEAD"])   # => Ok(RunResult { exitCode: 0, ... })
```

### `exit` (foul)

```kex
exit(code: Integer) -> Void
```

Ends the program at once with exit status `code`.

The status goes to whatever started the program: 0 means success, and anything else means failure. Nothing after the call runs, and nothing is cleaned up, so close what needs closing first, or use `stop`.

**Parameters**

  - `code` — the exit status

**Examples**

_Failing with a message_

```kex
IO.printError("config not found")
System.exit(1)
```

_Reporting a test run's result_

```kex
System.exit(failures.empty? then 0 else 1)
```

### `stop` (foul)

```kex
stop(code: Integer) -> Void
```

Ends the program in order with exit status `code`: on BEAM every server and supervisor is stopped, children first, open files and sockets are closed and output is flushed, and then the program exits. `exit` ends it at once instead. Nothing after the call runs. The tree-walker has no supervision tree to take down, and there the two are the same.

**Parameters**

  - `code` — the exit status

**Examples**

_Shutting a service down cleanly_

```kex
IO.printLine("shutting down")
System.stop(0)
```

### `OS` (foul)

```kex
OS -> OperatingSystem
```

The operating system family this program is running on.

For a single yes-or-no question, `macOS?`, `linux?`, `windows?` and `posix?` read better. Use `OS` to branch several ways.

All five are `foul`: the answer belongs to the machine the program runs on, not to the program.

**Returns**: the platform

**Examples**

```kex
System.OS   # => :macos
```

_Choosing a config location per platform_

```kex
match System.OS do
  :macos => "~/Library/Application Support/app"
  :linux => "~/.config/app"
  _      => "."
end
```

### `BITWIDTH` (constant)

```kex
BITWIDTH : Integer
```

The machine's pointer width in bits: 64 on current hardware, 32 on some small targets.

**Examples**

```kex
System.BITWIDTH   # => 64
```



### `macOS?` (foul)

```kex
macOS? -> Bool
```

Returns `true` when running on macOS.

**Returns**: `true` on macOS

**Examples**

```kex
let opener = System.macOS? then "open" else "xdg-open"
```

### `linux?` (foul)

```kex
linux? -> Bool
```

Returns `true` when running on Linux.

**Returns**: `true` on Linux

**Examples**

```kex
if System.linux?
  IO.printLine("using /proc")
end
```

### `windows?` (foul)

```kex
windows? -> Bool
```

Returns `true` when running on Windows.

**Returns**: `true` on Windows

**Examples**

```kex
let separator = System.windows? then "\\" else "/"
```

### `posix?` (foul)

```kex
posix? -> Bool
```

Returns `true` when the platform follows POSIX conventions for paths and shells.

That is every supported platform except Windows and WebAssembly. An unknown platform is not assumed to be POSIX.

**Returns**: `true` on a POSIX-like platform

**Examples**

```kex
System.posix?   # => true on macOS and Linux
```

_Refusing to guess on an unrecognised platform_

```kex
if !System.posix?
  IO.printError("this tool assumes POSIX paths")
  System.exit(1)
end
```

### `run` (foul)

```kex
run(command: String, args: [String]) -> Result<RunResult, String>
run(command: String, args: [String], timeout: Duration) -> Result<RunResult, String>
run(command: String, args: [String], timeout: Integer) -> Result<RunResult, String>
```

Runs an executable with a list of arguments and captures its output.

No shell is involved: nothing is glob-expanded or split on spaces, and an argument containing spaces needs no quoting. Output is read as UTF-8.

A non-zero exit status is still `Ok`; check `exitCode` on the result. `Error` means the program could not be started at all.

**Parameters**

  - `command` — the executable to run
  - `args` — its arguments, one per element

**Returns**: the captured result, or why it could not start

**Examples**

```kex
match System.run("echo", ["hello"]) do
  Ok(r)    => IO.printLine(r.stdout.trim)   # prints: hello
  Error(e) => IO.printError(e)
end
```

_A non-zero status is still Ok_

```kex
System.run("false", [])   # => Ok(RunResult { exitCode: 1, ... })
```

_A command that does not exist is an Error_

```kex
System.run("no-such-command", [])   # => Error("executable not found: no-such-command")
```

_Reading a command's output as data_

```kex
System.run("git", ["rev-parse", "HEAD"])
  .map { |r| r.stdout.trim }
  .or("unknown")
```

### `stream` (foul)

```kex
stream(command: String, args: [String]) -> Result<Integer, String>
```

Runs an executable connected to the caller's stdin, stdout and stderr, and returns its exit code.

Output appears as the program writes it, and a program that reads the terminal (a REPL, a password prompt) can. Nothing is captured; use `run` when you need the output as a string.

**Parameters**

  - `command` — the executable to run
  - `args` — its arguments, one per element

**Returns**: the exit code, or why it could not start

**Examples**

_Watching a build as it runs_

```kex
match System.stream("make", ["-j8"]) do
  Ok(0)    => IO.printLine("build succeeded")
  Ok(code) => IO.printError("build failed with ${code}")
  Error(e) => IO.printError(e)
end
```

### `exec` (foul)

```kex
exec(command: String, args: [String]) -> Integer
```

Runs an executable and returns its exit code, discarding its output.

A command that could not be started gives `127`, the shell's code for "command not found". Use `run` when you need the output or must tell a failed start from a failed run.

**Parameters**

  - `command` — the executable to run
  - `args` — its arguments, one per element

**Returns**: the exit code, or `127` if it could not start

**Examples**

```kex
System.exec("true", [])              # => 0
System.exec("false", [])             # => 1
System.exec("no-such-command", [])   # => 127
```

_Testing for a tool's presence_

```kex
let haveGit = System.exec("git", ["--version"]) == 0
```

## type `OperatingSystem`

The operating system families a program can run on.

A platform Kex does not recognise is `:unknown`. The set is closed, so a `match` over it can be exhaustive.

**Examples**

_Branching on the platform_

```kex
match System.OS do
  :windows => "\\"
  :unknown => die("unsupported platform")
  _        => "/"
end
```



## record `RunResult`

The exit status and output of an external command.

`System.run` returns it inside `Ok` whatever the exit status.

**Fields**

  - `exitCode` : [Integer](integer.md#make-integer)
  - `stdout` : [String](string.md#make-string)
  - `stderr` : [String](string.md#make-string)



## function `die`

```kex
die -> Never
die(message: String) -> Never
```

Ends the program with a fatal error message.

`message` goes to stderr after a `"fatal: "` prefix, and the exit status is 1. `die` aborts the program; `trying` and `rescue` cannot catch it. Use it where the program has no way to continue, such as a bad argument to `Random.sample`.

Its result type is `Never`, so a branch that dies takes the type of the other branch: `if b == 0 then die("divide by zero") else a end` is an `Integer`.

`die` is declared at the top level, like `assert`, so it is always in scope.

**Parameters**

  - `message` — the fatal message; omitted for a generic one

**Returns**: never returns

**Examples**

```kex
die("unreachable state")   # stderr: fatal: unreachable state
```

_Using it in a branch that must produce a value_

```kex
let denominator = if divisor == 0 then die("divide by zero") else divisor end
```
