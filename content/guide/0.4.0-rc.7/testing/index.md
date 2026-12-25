---
id: "guide-0-4-0-rc-7-testing"
title: "Testing"
description: "Write specs with describe, it and assertions, read their failures, use hooks, and replace files and the environment in tests."
path: "/guide/0.4.0-rc.7/testing/"
draft: false
template: "page"
---
So far we checked our programs by running them and looking at the output. That works for a single example, but it gets tedious fast, and nobody re-reads the output of fifty examples after every small change. Tests do the looking for you: you write down once what a piece of code should do, and the computer checks it every time you ask.

Kex ships with a small testing library, in the style of Ruby's [RSpec](https://en.wikipedia.org/wiki/RSpec). Tests live in **spec files**, which are ordinary Kex files whose names end with `.spec.kex`.

## Your first spec

Let's say we are writing a guest list, and we want to clean up the names people type in. Here is the first version, in `names.kex`:

```kex filename="names.kex"
normalizeName : String -> String
let normalizeName(text) = text.trim.capitalize

main do
  IO.printLine(normalizeName("  aDA "))
end
```

```output filename="OUTPUT"
Ada
```

Next to it, create `names.spec.kex`:

```kex filename="names.spec.kex"
describe("normalizeName") do
  it("trims the spaces") do
    assert(normalizeName("  Ada  ") == "Ada")
  end

  it("capitalizes the name") do
    assert(normalizeName("aDA") == "Ada")
  end
end
```

Run it the same way you would run a program:

```sh
kex names.spec.kex
```

```output filename="OUTPUT"
normalizeName
  ✓ trims the spaces
  ✓ capitalizes the name

2 passed, 0 failed
```

A few things to notice:

- The spec has no `main`. Its top level is the test suite itself.
- `normalizeName` was never imported. A spec named `names.spec.kex` automatically sees the declarations of `names.kex` beside it, but it doesn't run its `main`.
- `describe` groups related **cases**, and each `it` is one case. The names are meant to be read together, like a sentence: "normalizeName trims the spaces".
- `assert` fails the case it is in when its condition is `false`.

`describe`, `it` and `assert` are not keywords, just ordinary functions which every program has. So don't name your own functions after them.

> [!TIP]
> **Test one behavior per case, and give it a name which says what should happen.** When "capitalizes the name" fails, you know what broke before even looking at the code.

## When a test fails

Now we'd like the guest list to handle full names too. Before changing the code, let's add a case to the spec which describes what we want:

```kex filename="names.spec.kex"
describe("normalizeName") do
  it("trims the spaces") do
    assert(normalizeName("  Ada  ") == "Ada")
  end

  it("capitalizes the name") do
    assert(normalizeName("aDA") == "Ada")
  end

  it("capitalizes every word") do
    assert(normalizeName("ada lovelace") == "Ada Lovelace")
  end
end
```

```output filename="OUTPUT"
normalizeName
  ✓ trims the spaces
  ✓ capitalizes the name
  ✗ capitalizes every word: assertion failed

2 passed, 1 failed
```

The new case failed, as it should, since we haven't changed `normalizeName` yet. The other two cases still ran: a failure stops only its own case, not the whole suite. When at least one case fails, the run also ends with a non-zero exit status, so scripts and CI systems notice it too.

Writing the failing test first, then the code that makes it pass, is called [test-driven development](https://en.wikipedia.org/wiki/Test-driven_development). You don't have to work this way, but it guarantees that each test can actually fail.

### Better failure messages

"assertion failed" is not very talkative. `assert` only sees a `false`, it has no idea what was compared. You can give it a message as a second argument, but usually the better choice is `Assert.equal`, which knows both sides. To keep this example self-contained, the spec defines `normalizeName` itself: a spec can hold ordinary declarations next to its cases.

```kex filename="messages.spec.kex"
let normalizeName(text: String) -> String = text.trim.capitalize

describe("normalizeName") do
  it("capitalizes every word") do
    assert(normalizeName("ada lovelace") == "Ada Lovelace", "every word should start with a capital")
  end

  it("capitalizes every word, with Assert.equal") do
    Assert.equal(normalizeName("ada lovelace"), "Ada Lovelace")
  end
end
```

```output filename="OUTPUT"
normalizeName
  ✗ capitalizes every word: assertion failed: every word should start with a capital
  ✗ capitalizes every word, with Assert.equal: assertion failed: expected Ada Lovelace, got Ada lovelace

0 passed, 2 failed
```

"expected Ada Lovelace, got Ada lovelace" shows the problem right away: `capitalize` only touches the first letter of the whole string. So let's split the name into words, drop the empty ones (which also takes care of extra spaces), capitalize each word, and glue them back together:

```kex filename="names.kex"
normalizeName : String -> String
let normalizeName(text) = text.split(" ").reject(&.empty?).map(&.capitalize).join(" ")

main do
  IO.printLine(normalizeName("  aDA   lovelace "))
end
```

```output filename="OUTPUT"
Ada Lovelace
```

While we are at it, let's switch the spec to `Assert.equal`, and add two more cases for the edges: lots of spaces between the words, and a name made of nothing but spaces:

```kex filename="names.spec.kex"
describe("normalizeName") do
  it("trims the spaces") do
    Assert.equal(normalizeName("  Ada  "), "Ada")
  end

  it("capitalizes the name") do
    Assert.equal(normalizeName("aDA"), "Ada")
  end

  it("capitalizes every word") do
    Assert.equal(normalizeName("ada lovelace"), "Ada Lovelace")
  end

  it("squeezes the spaces between words") do
    Assert.equal(normalizeName("ada    lovelace"), "Ada Lovelace")
  end

  it("keeps an empty name empty") do
    Assert.equal(normalizeName("   "), "")
  end
end
```

```output filename="OUTPUT"
normalizeName
  ✓ trims the spaces
  ✓ capitalizes the name
  ✓ capitalizes every word
  ✓ squeezes the spaces between words
  ✓ keeps an empty name empty

5 passed, 0 failed
```

All green. The edge cases are where most bugs hide: the empty input, the one-element list, the missing file. A test for the happy path and one for each edge is usually worth more than ten variations of the happy path.

## Assertions

The `Assert` module has a helper for the most common questions. Each of them reports what it got when it fails:

| Spelling | Fails unless |
| --- | --- |
| `assert(condition)` | `condition` is `true` |
| `assert(condition, "message")` | `condition` is `true`, and shows `message` if it isn't |
| `Assert.equal(actual, expected)` | `actual == expected` |
| `Assert.notEqual(actual, other)` | `actual != other` |
| `Assert.some(value)` | `value` is a `Just` |
| `Assert.none(value)` | `value` is `None` |
| `Assert.ok(value)` | `value` is an `Ok` |
| `Assert.error(value)` | `value` is an `Error` |
| `Assert.truthy(condition)` | `condition` is `true`, and says it expected `true` |
| `Assert.falsy(condition)` | `condition` is `false`, and says it expected `false` |

`Assert.equal` takes the actual value first and the expected one second, which is how its message reads: "expected ..., got ...".

> [!TIP]
> **Compare values, not their printed form.** `Assert.equal(Integer.parse("12"), Ok(12))` is precise. Comparing `"${Integer.parse("12")}"` to `"12"` would also pass if `parse` returned a plain `12`, since printing hides the `Ok`.

### Failures in a case

A case body is allowed to fail in more ways than a failed assertion. If the code under test hits a runtime error, only that case fails, and the rest of the suite keeps running.

Cases can also use `.try`. If the `Result` or `Optional` holds a failure, the case stops and fails, with the failure in its message. That is handy when a test needs a value from something that can fail, and a failure there means the test is broken anyway:

```kex filename="try.spec.kex"
describe("Integer.parse") do
  it("parses digits") do
    let n = Integer.parse("12").try
    Assert.equal(n * 2, 24)
  end

  it("parses words") do
    let n = Integer.parse("twelve").try
    Assert.equal(n * 2, 24)
  end
end
```

```output filename="OUTPUT"
Integer.parse
  ✓ parses digits
  ✗ parses words: .try propagated out of the test body: NoDigits(0)

1 passed, 1 failed
```

> [!CAUTION]
> The same rule applies to the last value of a case. A case whose last expression is an `Error` fails, even without a `.try`. `IO.inspect` returns the value it prints, so ending a case with `IO.inspect(someError)` makes it fail. Put an assertion last.

## Groups and selecting cases

`describe` blocks can be nested, which helps when a module has lots of functions, or a function has lots of situations. The output is indented to match:

```kex filename="nested.spec.kex"
let normalizeName(text: String) -> String = text.split(" ").reject(&.empty?).map(&.capitalize).join(" ")

describe("normalizeName") do
  describe("with one word") do
    it("capitalizes it") do
      Assert.equal(normalizeName("ada"), "Ada")
    end
  end

  describe("with several words") do
    it("capitalizes each") do
      Assert.equal(normalizeName("ada lovelace"), "Ada Lovelace")
    end

    it("squeezes the spaces") do
      Assert.equal(normalizeName("ada   lovelace"), "Ada Lovelace")
    end
  end
end
```

```output filename="OUTPUT"
normalizeName
  with one word
    ✓ capitalizes it
  with several words
    ✓ capitalizes each
    ✓ squeezes the spaces

3 passed, 0 failed
```

When you are working on one thing, running everything is just noise. `--test-only` runs a single case, or a whole group. The name is the path of the groups and the case joined by ` > `, or just the case's own label. As with every option, it goes before the file name:

```sh
kex --test-only "normalizeName > with several words > squeezes the spaces" nested.spec.kex
```

```output filename="OUTPUT"
normalizeName
  with several words
    ✓ squeezes the spaces

1 passed, 0 failed
```

Here are all the test options. The last two are meant for editors and other tools rather than people:

| Option | What it does |
| --- | --- |
| `--test-only <name>` | Runs only the named case or group. Can be given more than once |
| `--test-list` | Prints every group and case as JSON, with its file and line, without running any case |
| `--test-json` | Runs the cases, but reports each result as one JSON object per line |

> [!NOTE]
> `--test-list` doesn't run the case bodies, but it does run the top level of the spec, since that is what registers the cases. Keep anything with real consequences inside the cases or the hooks.

## Hooks

Sometimes several cases need the same preparation, or something to be cleaned up after them. Instead of repeating it in every case, put it in a **hook**. `before` runs before each case of its `describe`, `after` runs after each one. With `:all`, they run only once for the whole group. To see the order, here is a spec which only prints:

```kex filename="checkout.spec.kex"
describe("the checkout") do
  before(:all) do
    IO.printLine("open the register")
  end

  before do
    IO.printLine("  empty the cart")
  end

  after do
    IO.printLine("  print the receipt")
  end

  after(:all) do
    IO.printLine("close the register")
  end

  it("sells a notebook") do
    IO.printLine("  selling a notebook")
  end

  describe("with a coupon") do
    before do
      IO.printLine("  scan the coupon")
    end

    it("sells a pen at half price") do
      IO.printLine("  selling a pen")
    end
  end
end
```

```output filename="OUTPUT"
the checkout
open the register
  empty the cart
  selling a notebook
  print the receipt
  ✓ sells a notebook
  with a coupon
  empty the cart
  scan the coupon
  selling a pen
  print the receipt
    ✓ sells a pen at half price
close the register

2 passed, 0 failed
```

The hooks' own lines are printed as they run, so they don't follow the indentation of the report around them. Hooks of the outer group also run around the cases of the inner groups. Setup goes from the outside in (empty the cart, then scan the coupon), and cleanup goes from the inside out. `after` hooks run even when the case failed, which is what makes them the right place for cleanup.

> [!TIP]
> **Prefer plain functions for test data.** If a few cases need the same value, a `let` at the top of the spec is simpler than a hook, and there is no hidden order to think about. Hooks are for effects: creating and removing things.

## Replacing the outside world

Pure functions are easy to test: same input, same output. But sooner or later you will want to test code which reads a file or an environment variable. Let's extend `names.kex` with two `foul` functions, one which reads a name from a file, and one which greets the user named by `USER_NAME`:

```kex filename="names.kex"
using FS

normalizeName : String -> String
let normalizeName(text) = text.split(" ").reject(&.empty?).map(&.capitalize).join(" ")

loadName : String -> Result<String, FileError>
foul loadName(path) = FS.File.read(path).map { |text| normalizeName(text.trim) }

foul greet do
  let name = ENV.get("USER_NAME", "stranger")
  IO.printLine("Hello, ${normalizeName(name)}!")
end
```

Testing these against the real filesystem would mean creating files before the test and deleting them afterwards, and the result of `greet` would depend on who runs the tests. Instead, a test can **replace** the filesystem or the environment for a region of code, with the `with` you met in the [Effects and local state](../effects/#capabilities) chapter:

```kex filename="names.spec.kex"
using FS

describe("loadName") do
  it("normalizes the contents of the file") do
    with FS.File = Mock.Files { files: { "name.txt": "  ada LOVELACE\n" } } do
      Assert.equal(loadName("name.txt"), Ok("Ada Lovelace"))
    end
  end

  it("reports a missing file") do
    with FS.File = Mock.Files {} do
      Assert.equal(loadName("name.txt"), Error(ReadFailed("name.txt", NotFound)))
    end
  end
end

describe("greet") do
  it("greets by name") do
    with ENV = Mock.Env { vars: { "USER_NAME": "grace hopper" } } do
      greet
    end
  end

  it("greets strangers") do
    with ENV = Mock.Env {} do
      greet
    end
  end
end
```

```output filename="OUTPUT"
loadName
  ✓ normalizes the contents of the file
  ✓ reports a missing file
greet
Hello, Grace Hopper!
  ✓ greets by name
Hello, Stranger!
  ✓ greets strangers

4 passed, 0 failed
```

Inside the `with` block every call to `FS.File`, including the one deep inside `loadName`, goes to the `Mock.Files` value instead of the disk. Notice that `loadName` itself didn't change at all: the code under test is the same code that runs in production. When the block ends, the real filesystem is back.

This works because `FS.File` and `ENV` are capabilities, and the standard library comes with a stand-in for each:

| Capability | Stand-in | Holds |
| --- | --- | --- |
| `FS.File` | `Mock.Files { files: ... }` | A map from paths to their contents |
| `ENV` | `Mock.Env { vars: ... }` | A map from variable names to their values |

A stand-in is just a record value: there is no global state to reset, and it cannot leak into the next case. The flip side is that it cannot change either, so writing to a `Mock.Files` fails with a `WriteFailed` error instead of storing anything.

> [!NOTE]
> These two cases don't check what `greet` printed, the output simply shows up in the test run. To check it, capture it: call `Mock.IO.start` in a `before` hook and `Mock.IO.stop` in an `after` hook, then compare `Mock.IO.output` with the text you expect. It is often easier to split the function in two, though: a pure one which builds the text, and a tiny `foul` one which prints it, as you'll see with `report` in [A complete command-line program](../walkthrough/).

### Files that change

When a test needs to write a file and read it back, a read-only `Mock.Files` won't do. `Mock.FS` is different: it holds files in memory for the whole spec run, and `FS.File` reads and writes the files you declared there, without a `with`. Let's write a guestbook:

```kex filename="guestbook.kex"
using FS

normalizeGuest : String -> String
let normalizeGuest(text) = text.split(" ").reject(&.empty?).map(&.capitalize).join(" ")

signGuestbook : String -> String -> Result<Void, FileError>
foul signGuestbook(path, guest) = FS.File.append(path, "${normalizeGuest(guest)}\n")

guests : String -> Result<[String], FileError>
foul guests(path) = FS.File.readLines(path)
```

Since `Mock.FS` is global state, the spec sets it up in a `before` hook and empties it with `Mock.FS.clear()` in an `after` hook, so no case sees what the previous one wrote:

```kex filename="guestbook.spec.kex"
describe("the guestbook") do
  before do
    Mock.FS.files({ "guestbook.txt": "Grace Hopper\n" })
  end

  after do
    Mock.FS.clear()
  end

  it("keeps the earlier guests") do
    Assert.equal(guests("guestbook.txt"), Ok(["Grace Hopper"]))
  end

  it("adds a new guest to the end") do
    signGuestbook("guestbook.txt", "  ada LOVELACE ").try
    Assert.equal(guests("guestbook.txt"), Ok(["Grace Hopper", "Ada Lovelace"]))
  end

  it("does not remember the previous case") do
    Assert.equal(guests("guestbook.txt").or([]).count, 1)
  end
end
```

```output filename="OUTPUT"
the guestbook
  ✓ keeps the earlier guests
  ✓ adds a new guest to the end
  ✓ does not remember the previous case

3 passed, 0 failed
```

The last case proves the cleanup works: Ada signed the guestbook in the previous case, but the book starts fresh again. And no `guestbook.txt` ever appeared on the disk.

> [!CAUTION]
> **`Mock.FS` is not a sandbox.** Only the files you declared live in memory. Reading or writing any other path goes to the real disk. If the code under test creates a file, declare it first, even if it's empty: `Mock.FS.files({ "guestbook.txt": "" })`.

### Mocks are for tests only

A mock makes one part of the program lie to another. That is exactly what a test wants, and exactly what a production program must never do. So `Mock.*` only works when the program being run is a spec file. This example compiles, but refuses to run:

```kex filename="sneaky.kex"
using FS

main do
  with FS.File = Mock.Files { files: { "name.txt": "ada" } } do
    IO.printLine(FS.File.read("name.txt"))
  end
end
```

```output filename="OUTPUT"
Error: Mock.Files is test-only — Mock.* runs in spec files (*.spec.kex), the REPL, or with --allow-mocks
```

As the message says, the REPL and an explicit `kex --allow-mocks sneaky.kex` are allowed too. Don't use the flag to run a real program.

## Running specs

Here is a summary of the ways to run specs. The `tey test` rows are for packages, which you create with Tey, the project tool you met at the end of [Getting started](../getting-started/#growing-into-a-package):

| Command | What it runs |
| --- | --- |
| `kex names.spec.kex` | One spec file, on the [BEAM](../getting-started/#other-ways-to-run-a-program) |
| `kex -R names.spec.kex` | The same, with the built-in interpreter |
| `kex --test-only "<name>" names.spec.kex` | One case or group of the file |
| `tey test` | Every `spec/*.spec.kex` file of a package |
| `tey test spec/names.spec.kex` | One spec file of a package |
| `tey test --only "<name>"` | One case or group |
| `tey test --list`, `tey test --json` | The same as `--test-list` and `--test-json` |
| `tey test --interpret` | The package's specs with the interpreter |

Inside a package, prefer `tey test`. Package specs usually import the package's modules with `using`, and only Tey knows where those modules and the dependencies live. [Packages and tooling](../packages/) shows how to create one.

Continue with [A complete command-line program](../walkthrough/).
