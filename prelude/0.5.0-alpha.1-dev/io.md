---
package: prelude
version: "0.5.0-alpha.1-dev"
source: io.kex
title: IO
entities:
  - { kind: module, name: "IO" }
---

# IO

## module `IO`

Console input and output.

`IO` is a capability: its functions act on the outside world, so only `foul` code and `main` can call them. The exception is `inspect`, which writes a debugging view of a value and returns the value, so it can go in the middle of a chain.

```kex
main do
  IO.print("name? ")
  let name = IO.readLine.try.or("world")
  IO.printLine("hello, ${name.trim}")
end
```

### `printLine` (foul)

```kex
printLine(msg: Showable) -> Void
```

Writes `msg` to stdout followed by a newline.

Any `Showable` value prints through its `show`, so numbers, lists, maps and records need no conversion. With no argument it prints an empty line.

**Parameters**

  - `msg` — the value to write

**Examples**

_Printing values of different types_

```kex
IO.printLine("hello")        # prints: hello
IO.printLine(42)             # prints: 42
IO.printLine([1, 2, 3])      # prints: [1, 2, 3]
IO.printLine                 # prints an empty line
```

_Interpolating values into the line_

```kex
let user = "ada"
IO.printLine("logged in as ${user}")   # prints: logged in as ada
```

### `print` (foul)

```kex
print(msg: Showable) -> Void
```

Writes `msg` to stdout without a newline.

Use it to build a line from several pieces, or to print a prompt that the answer is typed next to.

**Parameters**

  - `msg` — the value to write

**Examples**

_Building one line from several writes_

```kex
IO.print("hello ")
IO.print("world")
IO.printLine         # stdout: hello world
```

_A prompt the answer is typed next to_

```kex
IO.print("continue? [y/N] ")
let answer = IO.readLine.try.or("n")
```

### `inspect`

```kex
inspect(val: A) -> A
```

Writes a colored rendering of `val` and its type to stderr, and returns `val` unchanged.

Since it returns its argument, `inspect` can be put in the middle of a chain to see what passes through, and taken out again later. It writes to stderr, so a program's piped stdout stays clean. The type checker treats it as pure, so pure functions can call it too.

To get the rendering as a `String`, use `inspected`.

**Parameters**

  - `val` — any inspectable value

**Returns**: `val`, unchanged

**Examples**

_Watching an intermediate step of a chain_

```kex
[1, 2, 3, 4]
  .map { |n| n * 3 }
  .inspect             # stderr: [3, 6, 9, 12] : [Integer]
  .filter(~even?)      # => [6, 12]
```

_The rendering carries the value's type_

```kex
IO.inspect("hi")     # stderr: "hi" : String
IO.inspect((1..4))   # stderr: 1..4 : Range
```

### `readLine` (foul)

```kex
readLine -> Result<String?, ReadError>
```

Reads one line from stdin, without its line ending.

Returns `Ok(None)` at the end of the input, and an `Error` only when the input cannot be read as text. Same as `IO.in.readLine`.

**Returns**: the line, `Ok(None)` at end of input, or why it could not be read

**Examples**

_Reading an answer with a default, at the end of input or not_

```kex
let answer = IO.readLine.try.or("")
```

_Copying stdin to stdout line by line_

```kex
foul echoAll -> Void do
  match IO.readLine do
    Ok(Just(line)) => do
      IO.printLine(line)
      echoAll
    end
    Ok(None) => ()
    Error(e) => IO.printError("cannot read stdin: ${e}")
  end
end
```

### `readChar` (foul)

```kex
readChar -> Result<String?, ReadError>
```

Reads one character from stdin, as a one-character `String`.

Returns `Ok(None)` at the end of the input, and an `Error` when the read fails. Same as `IO.in.readChar`.

**Returns**: the character, `Ok(None)` at end of input, or why it could not be read

**Examples**

```kex
let key = IO.readChar.try.or("")
IO.printLine("you pressed ${key}")
```

### `prompt` (foul)

```kex
prompt(text: String, completions: [String] = …) -> Result<String?, ReadError>
```

Writes `text` and reads the line typed after it, without its line ending.

On BEAM, when stdin and stdout are a terminal, the line can be edited as it is typed: arrow keys, Home and End, the history of earlier answers (up and down, Ctrl-R to search), and Tab completing the word before the cursor from `completions`. There Ctrl-D deletes forward rather than ending the input, so a program that prompts in a loop should offer its own way out. Elsewhere, and in the interpreter, it is `IO.print` then `IO.readLine`.

**Parameters**

  - `text` — the prompt, written without a newline
  - `completions` — the words Tab completes to

**Returns**: the line, `Ok(None)` at end of input, or why it could not be read

**Examples**

_A question with a default answer_

```kex
let name = IO.prompt("name? ").try.or("world")
```

_Completing commands_

```kex
let command = IO.prompt("> ", completions: ["help", "list", "quit"])
```

### `printError` (foul)

```kex
printError(msg: Showable) -> Void
```

Writes `msg` to stderr followed by a newline.

Diagnostics go to stderr so that the program's output on stdout can be piped or redirected on its own. It only prints; the program keeps running.

**Parameters**

  - `msg` — the message to write

**Examples**

_Reporting a problem without exiting_

```kex
IO.printError("config file not found: using defaults")
```

_Keeping stdout for the result_

```kex
IO.printError("scanning ${dir}...")   # progress, on stderr
IO.printLine(results.join("\n"))      # the output, on stdout
```

### `out` (constant)

```kex
out : FileHandle<CannotRead, CanWrite>
```

Standard output, as a handle.

`IO.printLine(x)` and `IO.out.printLine(x)` both write to stdout. The handle is for passing to a function that takes a `Writable`, so the caller chooses where it writes. `IO.error` and `IO.in` are the other two standard streams.

The handle types say what each stream allows: writing to `IO.in` or reading from `IO.out` is a compile error, as it is for a file opened `Read`.

Getting a handle is pure; reading or writing through it is `foul`. `Mock.IO` captures writes made through `IO.out` as well as through `IO.printLine`, but a `with IO = ...` override replaces only calls to the `IO` functions.

**Examples**

_Letting the caller choose where a report goes_

```kex
foul report(out: Writable, lines: [String]) -> Void do
  lines.each { |line| out.printLine(line) }
end

report(IO.out, results)
report(IO.error, warnings)
report(FS.File.open("report.txt", FS.Write).try, results)
```



### `error` (constant)

```kex
error : FileHandle<CannotRead, CanWrite>
```

Standard error, as a handle: where `IO.printError` writes.

**Examples**

```kex
IO.error.printLine("config file not found")
```



### `in` (constant)

```kex
in : FileHandle<CanRead, CannotWrite>
```

Standard input, as a handle: where `IO.readLine` and `IO.readChar` read from.

**Examples**

_One function for reading a file or a pipe_

```kex
foul firstLine(source: Readable) -> Result<String, ReadError> do
  source.readLine.try.or("(empty)")
end

firstLine(IO.in)
```


