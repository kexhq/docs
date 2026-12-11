---
id: "guide-0-4-0-rc-5-walkthrough"
title: "A complete command-line program"
description: "Build a small command-line tool step by step: parse its input purely, report problems precisely, read a file, and test the core."
path: "/guide/0.4.0-rc.5/walkthrough/"
draft: false
template: "page"
---
By now you have seen values, functions, records, errors, files and tests one by one. In this chapter we put them together and write a small but complete command-line program, one step at a time.

The program is called `totals`. It reads a file which has one integer per line, and prints how many numbers it found and their sum. Blank lines are skipped, and if a line is not a number, the program says exactly which line was wrong. When we are done, it will work like this:

```sh
kex totals.kex numbers.txt
```

```output filename="OUTPUT"
count=3, sum=25
```

The plan is the one the [Files chapter](../io/) recommended: a pure core which turns text into a result, and a thin `foul` shell around it which deals with the command line and the file.

## Step 1: Look at the input

Here is the file we will work with. Save it as `numbers.txt`. Note the blank third line:

```text filename="numbers.txt"
10
20

-5
```

Before reading any files, let's see what this text looks like to Kex. We'll put the same content into a string, and split it into lines:

```kex filename="totals.kex"
main do
  let text = "10\n20\n\n-5\n"
  IO.printLine(text.lines)
  IO.printLine(text.lines.count)
end
```

```output filename="OUTPUT"
["10", "20", "", "-5"]
4
```

Four lines, and the third one is empty. The final newline didn't produce a fifth, empty line, which is exactly what we want. The blank line, however, will have to be skipped.

## Step 2: Parse one number

Each line is a `String`, and we need an `Integer`. `Integer.parse` does the conversion, and since a line might not be a number at all, it returns a [`Result`](../types/result/):

```kex filename="totals.kex"
main do
  IO.inspect(Integer.parse("10"))
  IO.inspect(Integer.parse("-5"))
  IO.inspect(Integer.parse("twenty"))
  IO.inspect(Integer.parse(" 20 ".trim))
end
```

```output filename="OUTPUT"
Ok(10) : Result<Integer, ?>
Ok(-5) : Result<Integer, ?>
Error(NoDigits(0)) : Result<?, NumberParseError>
Ok(20) : Result<Integer, ?>
```

Numbers become `Ok`, words become an `Error` with a detailed `NumberParseError`. The last line shows that it is a good idea to `trim` the lines first, since people (and editors) love to leave spaces around.

## Step 3: Add them up

We need two numbers at the end, the count and the sum, so let's give them a name with a [record](../records/). Both fields default to `0`, so `Totals {}` is an empty tally. `addNumber` takes a tally and one more number, and returns the next tally:

```kex filename="totals.kex"
record Totals do
  count : Integer = 0
  sum   : Integer = 0
end

addNumber : Totals -> Integer -> Totals
let addNumber(totals, n) = Totals { count: totals.count + 1, sum: totals.sum + n }

parseTotals : String -> Totals
let parseTotals(text) do
  let lines = text.lines.map(&.trim).reject(&.empty?)
  let numbers = lines.map { |line| Integer.parse(line).or(0) }
  numbers.reduce(Totals {}) { |totals, n| addNumber(totals, n) }
end

main do
  IO.printLine(parseTotals("10\n20\n\n-5\n"))
  IO.printLine(parseTotals("10\ntwenty\n"))
end
```

```output filename="OUTPUT"
Totals { count: 3, sum: 25 }
Totals { count: 2, sum: 10 }
```

`parseTotals` trims the lines, drops the empty ones, parses the rest, then folds the numbers into a single `Totals` with `reduce`, starting from the empty one. The first result is right: three numbers, `10 + 20 - 5 = 25`.

The second one is a lie, though. `.or(0)` quietly turned `twenty` into a zero, and the program claims it found two numbers. Imagine using this to add up an invoice! The `Result` was trying to tell us something, and we threw it away.

## Step 4: Report the bad line

To report a problem, we first have to describe it. A one-variant [sum type](../types/) is enough for now, and it leaves room for more kinds of problems later. It carries the line number and the offending text:

```kex filename="totals.kex"
type TotalsProblem = | InvalidNumber(Integer, String)
```

> [!NOTE]
> The leading `|` marks a sum type with a single variant. The compiler accepts it without the bar here too, because the variant carries data; a bare `type HowMany = One` would be read as an alias for a type called `One`. With the bar, the definition reads as a choice which just happens to have one option so far.

The line number is the tricky part. Once the blank lines are dropped, we no longer know where the remaining ones were. So the lines have to be numbered first, with `mapIndexed`, and only then filtered.

You might be tempted to use a loop with `next` to skip blank lines. This example won't compile:

```kex filename="totals.kex"
let parseTotals(text: String) -> Integer do
  var total = 0
  text.lines.each do |line|
    next if line.trim.empty?  # ERROR: 'next' cannot be used inside a closure
    total += Integer.parse(line.trim).or(0)
  end
  total
end
```

The block passed to `each` is a closure, a little function of its own, and `next` only works in real `while` and `loop` loops. So we filter the blank lines out with `reject` before walking the rest:

```kex filename="totals.kex"
type TotalsProblem = | InvalidNumber(Integer, String)

record Totals do
  count : Integer = 0
  sum   : Integer = 0
end

addNumber : Totals -> Integer -> Totals
let addNumber(totals, n) = Totals { count: totals.count + 1, sum: totals.sum + n }

parseTotals : String -> Result<Totals, TotalsProblem>
let parseTotals(text) do
  var totals = Totals {}
  let numbered = text.lines.mapIndexed { |line, i| (i + 1, line.trim) }

  numbered.reject { |_, line| line.empty? }.each do |lineNumber, line|
    match Integer.parse(line) do
      Ok(n)    => totals = addNumber(totals, n)
      Error(_) => return Error(InvalidNumber(lineNumber, line))
    end
  end

  Ok(totals)
end

report : Result<Totals, TotalsProblem> -> String
let report(result) = match result do
  Ok(totals)                       => "count=${totals.count}, sum=${totals.sum}"
  Error(InvalidNumber(line, text)) => "line ${line}: invalid integer '${text}'"
end

main do
  IO.printLine(report(parseTotals("10\n20\n\n-5\n")))
  IO.printLine(report(parseTotals("10\ntwenty\n")))
  IO.printLine(report(parseTotals("")))
end
```

```output filename="OUTPUT"
count=3, sum=25
line 2: invalid integer 'twenty'
count=0, sum=0
```

That's much more honest. A few things happened here:

- `mapIndexed` turned every line into a `(lineNumber, line)` tuple. Indexes start from `0`, but people count lines from `1`, hence `i + 1`.
- The blocks of `reject` and `each` take the tuple apart into two parameters, so `|_, line|` ignores the number while `|lineNumber, line|` keeps both.
- `return` inside the `each` block leaves `parseTotals` itself, as soon as the first bad line is found. There is no point in adding up the rest.
- `totals` is a `var`, a [local mutable binding](../effects/). It never leaves the function, so `parseTotals` is still pure: same text in, same result out.
- `report` turns either outcome into the text we want to print. Since it is pure too, it can be tested without capturing any output.

An empty input is not an error, it simply has no numbers in it.

> [!NOTE]
> `report` could also be written with two clauses, `report(Ok(totals))` and `report(Error(...))`. Both forms are checked the same way: leave out the `Error` case, and the compiler refuses to build the program with ``non-exhaustive clauses of `report` ``. Choosing between them is a matter of style, as the [Functions chapter](../functions/#multiple-clauses) says.

## Step 5: Read the file

The core is ready, and so far it never touched the outside world. Now comes the thin shell. `main` can take the command-line arguments as a list of strings, and we expect exactly one of them, the path of the file:

```kex filename="totals.kex"
using FS

type TotalsProblem = | InvalidNumber(Integer, String)

record Totals do
  count : Integer = 0
  sum   : Integer = 0
end

addNumber : Totals -> Integer -> Totals
let addNumber(totals, n) = Totals { count: totals.count + 1, sum: totals.sum + n }

parseTotals : String -> Result<Totals, TotalsProblem>
let parseTotals(text) do
  var totals = Totals {}
  let numbered = text.lines.mapIndexed { |line, i| (i + 1, line.trim) }

  numbered.reject { |_, line| line.empty? }.each do |lineNumber, line|
    match Integer.parse(line) do
      Ok(n)    => totals = addNumber(totals, n)
      Error(_) => return Error(InvalidNumber(lineNumber, line))
    end
  end

  Ok(totals)
end

report : Result<Totals, TotalsProblem> -> String
let report(result) = match result do
  Ok(totals)                       => "count=${totals.count}, sum=${totals.sum}"
  Error(InvalidNumber(line, text)) => "line ${line}: invalid integer '${text}'"
end

main(args) do
  match args do
    [path] => match FS.File.read(path) do
      Ok(text) => IO.printLine(report(parseTotals(text)))
      Error(e) => IO.printError("cannot read input: ${e}")
    end
    _ => IO.printError("usage: kex totals.kex <file>")
  end
end
```

This is the complete program. Everything above `main` is the core from the previous step, unchanged. `main` itself only has to make two decisions:

1. **Are the arguments right?** The pattern `[path]` only matches a list with exactly one element. Anything else, no arguments or too many, falls to `_` and gets the usage message.
2. **Could the file be read?** `FS.File.read` returns a `Result`, so a missing file is just another branch of a `match`.

The diagnostics go to standard error with `IO.printError`, so they won't mix with the real output if someone redirects it into a file.

Let's try it with our `numbers.txt`:

```sh
kex totals.kex numbers.txt
```

```output filename="OUTPUT"
count=3, sum=25
```

Now with a file called `invalid.txt`, where the second line is spelled out:

```text filename="invalid.txt"
10
twenty
```

```sh
kex totals.kex invalid.txt
```

```output filename="OUTPUT"
line 2: invalid integer 'twenty'
```

A file that doesn't exist:

```sh
kex totals.kex missing.txt
```

```output filename="OUTPUT"
cannot read input: ReadFailed("missing.txt", NotFound)
```

And finally, forgetting the argument:

```sh
kex totals.kex
```

```output filename="OUTPUT"
usage: kex totals.kex <file>
```

> [!TIP]
> **Report failures with an exit status, too.** Scripts calling your program usually don't read its messages, they check whether it succeeded. Our teaching version always finishes normally, which counts as success. A real tool would end the failing branches with `System.exit`, using a non-zero code:
>
> ```kex filename="totals.kex"
> _ => do
>   IO.printError("usage: kex totals.kex <file>")
>   System.exit(2)
> end
> ```

## Step 6: Test the core

Since all the interesting logic lives in pure functions, testing them needs no files, no mocks and no command-line arguments, just strings. Save this next to the program as `totals.spec.kex`. As the [Testing chapter](../testing/) explained, a spec file sees the declarations of the file it is named after, without running its `main`:

```kex filename="totals.spec.kex"
describe("parseTotals") do
  it("adds up the numbers and skips blank lines") do
    Assert.equal(parseTotals("10\n20\n\n-5\n"), Ok(Totals { count: 3, sum: 25 }))
  end

  it("accepts an empty input") do
    Assert.equal(parseTotals(""), Ok(Totals { count: 0, sum: 0 }))
  end

  it("reports the original line number") do
    Assert.equal(parseTotals("10\n\nbad"), Error(InvalidNumber(3, "bad")))
  end
end

describe("report") do
  it("shows the totals") do
    Assert.equal(report(Ok(Totals { count: 2, sum: 5 })), "count=2, sum=5")
  end

  it("explains the problem") do
    Assert.equal(report(Error(InvalidNumber(2, "twenty"))), "line 2: invalid integer 'twenty'")
  end
end
```

```sh
kex totals.spec.kex
```

```output filename="OUTPUT"
parseTotals
  ✓ adds up the numbers and skips blank lines
  ✓ accepts an empty input
  ✓ reports the original line number
report
  ✓ shows the totals
  ✓ explains the problem

5 passed, 0 failed
```

The third case is the important one: `bad` is on the third line, after a blank one, and the reported number is still `3`. That is exactly the bug the numbering-before-filtering order protects us from. If someone ever "simplifies" `parseTotals` by swapping the two, this test will tell them.

The only untested part is `main`, which is a few lines of plumbing. We tried it by hand above. If it ever grows, move the file reading into a small `foul` function, and test that with `Mock.Files`, as the [Testing chapter](../testing/) shows.

## Where to go from here

`totals` is small, but it already has the shape of most command-line tools: arguments come in, a pure core does the work, and the result or a precise error goes out. Some ideas, if you want to keep going:

- **Larger inputs.** `FS.File.read` loads the whole file into memory. For huge files, `FS.File.feed` reads the lines one by one; see [Streams and feeds](../streams/).
- **More problems.** Add a variant to `TotalsProblem`, say for numbers that are too large, and watch the compiler point at the `match` in `report`, since it no longer covers every case.
- **Options.** If the tool grows flags like `--average`, don't take `args` apart by hand. The standard library's `OptionParser` declares the options, prints the help and reports bad input for you. Run `kex -s OptionParser` to see it.
- **A package.** Once there are a few files and specs, turn it into a package with `tey new`, as described in [Packages and tooling](../packages/).

Continue with [Processes and tasks](../processes/).
