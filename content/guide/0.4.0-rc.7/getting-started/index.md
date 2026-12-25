---
id: "guide-0-4-0-rc-7-getting-started"
title: "Getting started"
description: "Install Kex with Tey, then run, check and compile your first program and explore it in the REPL."
path: "/guide/0.4.0-rc.7/getting-started/"
draft: false
template: "page"
---
Before you can write Kex, you need the compiler. This chapter installs it, runs your first program, deliberately breaks it, and shows the tools you'll use while working through the rest of the guide.

## Installing Kex

Kex ships with **Tey**, its toolchain and package manager. Tey installs compiler versions, switches between them, and later manages your projects and their dependencies. Installing Tey also gives you a working `kex` command.

> [!TIP]
> **Just want to try it?** You can run Kex in your browser at [kex.run](https://kex.run) without installing anything.

### With Homebrew

On macOS, or on Linux with [Homebrew](https://brew.sh):

```sh
brew tap kexhq/tey
brew install kexhq/tey/tey
kex --version
```

Homebrew puts `kex` on your `PATH`, and also installs [Erlang/OTP](https://www.erlang.org), which Kex runs on.

### With the install script

Without Homebrew, use the install script. It needs Erlang/OTP 27 or newer (the `erl` command), because Tey itself runs on Erlang. Some Linux distributions ship an older one (Ubuntu 24.04 has OTP 25, for example), and the script tells you how to get a newer one. On Linux, Kex also needs glibc 2.38 or newer.

The script fetches the latest release, verifies its checksum, and installs both Tey and a Kex compiler:

```sh
curl -fsSL https://kex.run/install.sh | sh
```

If `kex` isn't on your `PATH` yet, the script prints the line to add to your shell's startup file.

> [!CAUTION]
> **Read scripts before you pipe them into your shell.** If you'd rather check what it does first, download it, read it, then run it:
>
> ```sh
> curl -fsSL https://kex.run/install.sh -o install.sh
> sh install.sh --help
> sh install.sh
> ```
>
> It installs everything under `~/.local/share/tey` and doesn't edit your shell's startup files.

### Choosing a compiler version

The `kex` command on your `PATH` is a small dispatcher: it runs whichever compiler version Tey has selected. You can have several versions installed side by side:

| Command | What it does |
| --- | --- |
| `tey kex list` | Show released and installed versions, newest first |
| `tey kex list --pre` | The same, including pre-releases |
| `tey kex install 0.4.0` | Install a version (without a version: the newest stable one) |
| `tey kex use 0.4.0` | Make `kex` run that version |
| `tey kex which` | Print the path of the compiler `kex` currently runs |

This guide is written for Kex 0.4.0-rc.7, so select it:

```sh
tey kex install 0.4.0-rc.7
tey kex use 0.4.0-rc.7
kex --version
```

> [!NOTE]
> Once 0.4.0 is released, `tey kex install 0.4.0` gets you the final version. Until then, `tey kex list --pre` shows the pre-releases.

You don't have to update Tey separately: each Kex release comes with the Tey it was tested with, and `tey kex use` switches both. (If you ever want a newer Tey on its own, `tey upgrade` does that.)

## Hello world!

Create a file called `hello.kex`:

```kex filename="hello.kex"
main do
  IO.printLine("Hello, world!")
end
```

and run it:

```sh
kex hello.kex
```

```output filename="OUTPUT"
Hello, world!
```

That's it! A lot happened behind that one command, though. Kex first **checked** the whole program: every name exists, every function gets the types it expects, and pure functions don't do anything foul. Only then did it **compile** the program through [Core Erlang](https://www.erlang.org/blog/core-erlang-by-example/) into BEAM bytecode, **run** it on the Erlang virtual machine, and clean up the compiled files afterwards.

## When something goes wrong

Mistakes are part of programming, so let's make one on purpose. Pass a number where `greeting` expects a `String`:

```kex filename="typo.kex"
let greeting(name: String) -> String = "Hello, ${name}!"

main do
  IO.printLine(greeting(42))  # ERROR: `greeting` expects argument 1 to be
                              # String, but got Integer
end
```

Running it prints the error, the declaration of the function involved, and the two places in your code that disagree. Nothing runs:

```output filename="OUTPUT"
typo.kex:4:25: [KEXET-0491]: Error, `greeting` expects argument 1 to be String, but got Integer

greeting : String -> String
  |
1 | let greeting(name: String) -> String = "Hello, ${name}!"
  |                    ------ expected because of this parameter
 ...
4 |   IO.printLine(greeting(42))
  |                         ^^ this has type Integer
Aborted: 1 type error. Fix them before running, or skip the check with --no-check.
```

`typo.kex:4:25` points to line 4, column 25 of the file, right at the `42`. `KEXET-0491` is the error's code, handy when you search for it or ask someone about it. Pass a string instead, such as `greeting("Ada")`, and the error goes away.

> [!CAUTION]
> **Don't make `--no-check` a habit.** As the message says, `kex --no-check typo.kex` skips the check and runs the program anyway. Here it happily prints `Hello, 42!`, but in a real program that sort of mistake usually blows up later, at a point that is much harder to trace. The check is what finds these bugs for you.

When a message leaves you puzzled, the [Troubleshooting](../troubleshooting/) page at the end of the guide collects the most common errors, with the reason behind each one and the fix.

## Command-line arguments

`main` can receive the program's command-line arguments as a list of strings:

```kex filename="greet.kex"
main(args) do
  let name = args.first.or("stranger")
  IO.printLine("Hello, ${name}!")
end
```

```sh
kex greet.kex
kex greet.kex Ada
```

```output filename="OUTPUT"
Hello, stranger!
Hello, Ada!
```

`args.first` is `None` when there are no arguments, and `or` supplies the fallback. Optional values like this one are explained in the [Optional chapter](../types/optional/).

> [!IMPORTANT]
> **Options for `kex` go before the file name.** Everything after the file belongs to your program, so `kex greet.kex --no-colors` prints `Hello, --no-colors!` instead of turning off colors. Write `kex --no-colors greet.kex`.

For real command-line tools, don't take `args` apart by hand. The standard library's `OptionParser` declares the options, prints the help and reports bad input. Run `kex -s OptionParser` to see how to use it.

## Other ways to run a program

Running on the BEAM is the default, but the `kex` command can do more:

| Command | What it does |
| --- | --- |
| `kex hello.kex` | Check, compile and run on the BEAM |
| `kex -R hello.kex` | Check and run with the built-in tree-walk interpreter |
| `kex -C hello.kex` | Only check the program, without running it. Prints `No errors found.` when everything is fine |
| `kex -c hello.kex` | Compile to `.beam` files without running |
| `kex -c -o build hello.kex` | Compile into the `build` directory, creating it if needed |
| `kex build/kex_hello.beam` | Run a program compiled earlier |
| `kex -e 'IO.printLine(6 * 7)'` | Run a line of code without a file |
| `kex` | Start the BEAM REPL |
| `kex -i` | Start the interpreter REPL |
| `kex --help` | List every option |

`-C` is what you'll use most while editing: it finds type errors without running the program. The one exception is [compile-time code](../compiled/), which the compiler runs while it checks.

`-c` writes the program's own `kex_hello.beam` plus the runtime and standard library it needs, a couple of hundred files in total. That's why it's worth giving it a directory with `-o`.

> [!NOTE]
> The interpreter and the BEAM run the same language, and almost every example in this guide behaves the same on both. The exceptions, such as networking, say so. Processes and distribution are where the BEAM shines, so most real programs run there.

## The REPL

Running `kex` without a file starts a [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) (read-eval-print loop). Type an expression, and it prints the value along with its type:

```text filename="REPL"
kex(beam)> let name = "Kex"
=> "Kex" : String
kex(beam)> name.count
=> 3 : Integer
kex(beam)> "hello".upperCase
=> "HELLO" : String
kex(beam)> [1, 2, 3].map { |n| n * 2 }
=> [2, 4, 6] : [Integer]
kex(beam)> IO.printLine("Hello, ${name}!")
Hello, Kex!
kex(beam)> let double(n: Integer) = n * 2
=> defined double
kex(beam)> 21.double
=> 42 : Integer
```

The REPL is allowed to have side effects, which is why `IO.printLine` works directly. Functions you define with `let` are still pure, just like in a file.

When a line opens a `do` without closing it, the REPL waits for the rest:

```text filename="REPL"
kex(beam)> let shout(text: String) do
  ...>   text.upperCase + "!"
  ...> end
=> defined shout
kex(beam)> shout("szia")
=> "SZIA!" : String
```

Commands start with `/`:

| Command | What it does |
| --- | --- |
| `/help` | List every command |
| `/load hello.kex` | Load a file's definitions into the session |
| `/reload` | Load the loaded files again, after you've edited them |
| `/reset` | Forget every binding of the session |
| `/clear` | Clear the screen |
| `/exit` | Leave the REPL (`exit`, `/quit` and Ctrl+C work too) |

`/load` is handy for trying out functions from a file you're working on. Here is `typo.kex` from earlier, with the `42` replaced by a string:

```text filename="REPL"
kex(beam)> /load typo.kex
  loaded typo.kex
kex(beam)> greeting("REPL")
=> "Hello, REPL!" : String
```

## Looking things up

The standard library documents itself. `kex -s` followed by a type or module name prints what it offers, and a full name prints one function with its examples:

```sh
kex -s List.first
```

```output filename="OUTPUT"
List.first  (make [X])
  first :> X?

Returns the first element wrapped in `Just`, or `None` if the list is empty.

Returns: X?

Example:
  [1, 2, 3].first   # => Just(1)
  [].first          # => None
```

`kex -s List` lists everything lists can do, `kex -s` alone lists every type and module, and `kex -s first` searches for a name across all of them. Quote names that end in `?`, because shells treat `?` as a wildcard: `kex -s "List.empty?"`.

The same documentation is browsable in the [standard library reference](/prelude/).

## Editor support

The **Kex** extension for [Visual Studio Code](https://code.visualstudio.com) adds syntax highlighting, diagnostics as you type, completion after `.`, type information on hover, go to definition, and a test explorer. It uses the same compiler as your terminal. If you have several versions installed, **Kex: Select Toolchain** picks one.

Other editors can use Kex's [language server](https://en.wikipedia.org/wiki/Language_Server_Protocol) directly: `kex --lsp` runs it over standard input and output. The Kex repository also includes Vim and Neovim support under `editors/vim`.

## Growing into a package

A single file is all you need for this guide. Once a program grows into several files or needs libraries, turn it into a package:

```sh
tey new hello_app --app
cd hello_app
tey run
```

```output filename="OUTPUT"
Hello from hello_app!
```

`tey new` creates a `package.kex` manifest, the entry point in `src/main.kex`, and a `spec/` directory for tests. [Packages and tooling](../packages/) explains all of it.

Continue with [Syntax and control flow](../syntax/).
