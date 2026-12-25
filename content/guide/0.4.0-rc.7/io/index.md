---
id: "guide-0-4-0-rc-7-io"
title: "Files and structured data"
description: "Read and write files, open handles safely, read the environment, and turn JSON into typed values."
path: "/guide/0.4.0-rc.7/io/"
draft: false
template: "page"
---
Sooner or later every useful program has to talk to the world outside of it: read a configuration file, write a report, check an environment variable or understand some JSON a web service sent. The outside world is messy. Files go missing, disks fill up, and people put `"lots"` where you expected a number.

This chapter shows how Kex lets you do all of this, while keeping the messy parts visible in the types, so the compiler can remind you about them.

## Reading a file

For the examples in this chapter, create a small shopping list called `groceries.txt` next to your program:

```text filename="groceries.txt"
bread
cheese
yogurt
```

The filesystem lives in the `FS` module, and reading a whole file is a single call to `FS.File.read`:

```kex filename="read.kex"
using FS

main do
  let contents = FS.File.read("groceries.txt")
  IO.printLine(contents)
  IO.inspect(contents)
end
```

```output filename="OUTPUT"
bread
cheese
yogurt

Ok("bread\ncheese\nyogurt\n") : Result<String, ?>
```

`printLine` showed the text, but `inspect` reveals what we really got back: not a `String`, but a `String` wrapped in `Ok`. Reading a file can fail, so `FS.File.read` returns a [`Result`](../types/result/):

```kex filename="stdlib"
# Under FS.File:
read : FilePath -> Result<String, FileError>
```

`FilePath` is just a `String` with a more descriptive name (the [Types chapter](../types/) explains this kind of alias), while `FileError` tells you what went wrong. Calls like `FS.File.read` work anywhere, but the `using FS` at the top of these programs is what lets you write the module's types, like `FileError`, without the `FS.` prefix. Since the result can be either `Ok` or `Error`, the usual way to handle it is a `match`:

```kex filename="read_match.kex"
using FS

main do
  match FS.File.read("groceries.txt") do
    Ok(text) => IO.printLine("The list has ${text.lines.count} items")
    Error(e) => IO.printLine("Could not read the list: ${e}")
  end

  match FS.File.read("chores.txt") do
    Ok(text) => IO.printLine("The chores: ${text}")
    Error(e) => IO.printLine("Could not read the chores: ${e}")
  end
end
```

```output filename="OUTPUT"
The list has 3 items
Could not read the chores: ReadFailed("chores.txt", NotFound)
```

Nobody wrote `chores.txt` (what a surprise), so the second read failed with `ReadFailed`. The program did not crash, it simply took the `Error` arm. A missing file is an ordinary value in Kex, and the compiler will not let you forget about it: there is no way to get the `String` out of the `Result` without saying what should happen when there is none.

> [!IMPORTANT]
> **A failed read is not an empty file.** It is tempting to write `FS.File.read(path).or("")` and move on, but then a missing configuration file and an empty one look exactly the same to the rest of the program. Use `.or` only when the two really mean the same thing to you.

### Reading lines

Text files are very often processed line by line. `readLines` reads the file and splits it in one step, without the trailing newlines:

```kex filename="read_lines.kex"
using FS

main do
  let items = FS.File.readLines("groceries.txt")
  IO.inspect(items)
  IO.printLine(items.or([]).map(&.upperCase))
end
```

```output filename="OUTPUT"
Ok(["bread", "cheese", "yogurt"]) : Result<[String], ?>
["BREAD", "CHEESE", "YOGURT"]
```

Shouting your shopping list is optional.

### What can go wrong

Every failing operation in `FS.File` fails with a `FileError`. It carries the path (or paths) it failed on, and the reason the operating system gave:

| Constructor | Meaning |
| --- | --- |
| `OpenFailed(path, reason)` | The file could not be opened |
| `ReadFailed(path, reason)` | The file could not be read, for example because it does not exist |
| `WriteFailed(path, reason)` | Writing failed, for example because the directory does not exist |
| `CreateFailed(path, reason)` | The file could not be created |
| `DeleteFailed(path, reason)` | The file could not be deleted |
| `CopyFailed(from, to, reason)` | Copying from the first path to the second failed |
| `RenameFailed(from, to, reason)` | Renaming the first path to the second failed |
| `ModeFailed(path, reason)` | Its permissions could not be changed |
| `InvalidUtf8(path, offset)` | The file was read, but its bytes are not valid UTF-8 text |

The reason is one of `NotFound`, `PermissionDenied`, `IsDirectory`, `Exists`, `NotEmpty`, or `Other(text)` for everything rarer. So you can tell a missing file from one you aren't allowed to read, and react differently if you want to.

## Files and purity

The [Functions chapter](../functions/) explained that pure functions cannot do side effects. Reading a file is one: the same call can return something different today than it did yesterday, because someone edited the file. This example won't compile:

```kex filename="pure_read.kex"
using FS

let itemCount(path: String) -> Integer do
  FS.File.read(path).or("").lines.count  # ERROR: cannot call foul function 'FS.File.read'
                                         # from pure context
end
```

Everything in `FS.File` is `foul`, so functions using it must be `foul` too. The `FS.Path` module on the other hand only does arithmetic on path strings, like `FS.Path.join("src", "main.kex")`, so it can be used anywhere.

### Passing failures on with `.try`

Once `itemCount` is `foul`, the next temptation is to unwrap the result with `.try`. This won't compile either:

```kex filename="try_error.kex"
using FS

itemCount : String -> Integer
foul itemCount(path) do
  FS.File.read(path).try.lines.count  # ERROR: `.try` can fail, and `itemCount` returns Integer,
                                      # which cannot hold the failure: return a Result or an
                                      # Optional, or handle it with `trying` or a `rescue`
end
```

As the [Errors](../errors/#where-try-is-allowed) chapter showed, `.try` leaves the function on an `Error`, carrying the failure with it, and an `Integer` has no room for a `FileError`. The error message lists the ways out. We'll look at the two most common ones. The first is to admit that counting can fail and return a `Result`:

```kex filename="try_result.kex"
using FS

itemCount : String -> Result<Integer, FileError>
foul itemCount(path) do
  let text = FS.File.read(path).try
  Ok(text.lines.count)
end

main do
  IO.printLine(itemCount("groceries.txt"))
  IO.inspect(itemCount("chores.txt"))
end
```

```output filename="OUTPUT"
3
Error(ReadFailed("chores.txt", NotFound)) : Result<?, FileError>
```

The second is to decide on the spot what a failure means, with a `rescue`:

```kex filename="try_rescue.kex"
using FS

itemCount : String -> Integer
foul itemCount(path) do
  FS.File.read(path).try.lines.count
rescue return 0
end

main do
  IO.printLine(itemCount("groceries.txt"))
  IO.printLine(itemCount("chores.txt"))
end
```

```output filename="OUTPUT"
3
0
```

Whether "no file" should really mean "no items" depends on your program.

By the way, the `Result` version doesn't need `.try` at all: `map` transforms the value inside the `Result`, and leaves an `Error` alone:

```kex filename="try_map.kex"
using FS

itemCount : String -> Result<Integer, FileError>
foul itemCount(path) = FS.File.read(path).map { |text| text.lines.count }
```

> [!TIP]
> **Keep the effectful part small.** Read the file in a thin `foul` function, then hand the text to pure functions which parse and transform it. Pure functions are easy to test with a plain string, without any files at all. The walkthrough, [A complete command-line program](../walkthrough/), builds a whole program this way.

## Writing files

Writing works the same way. `write` replaces the whole file, while `append` adds to its end:

```kex filename="write.kex"
using FS

main do
  FS.File.write("shopping.txt", "bread\ncheese\n")
  FS.File.append("shopping.txt", "yogurt\n")

  IO.printLine(FS.File.read("shopping.txt"))
  IO.printLine(FS.File.exists?("shopping.txt"))

  FS.File.delete("shopping.txt")
  IO.printLine(FS.File.exists?("shopping.txt"))
end
```

```output filename="OUTPUT"
bread
cheese
yogurt

true
false
```

Writing can fail too, so `write`, `append` and `delete` all return a `Result`. Its success holds nothing interesting (`Void`), but the error is still worth checking:

```kex filename="write_error.kex"
using FS

main do
  match FS.File.write("no/such/dir/shopping.txt", "bread") do
    Ok(_)    => IO.printLine("saved")
    Error(e) => IO.printLine("could not save: ${e}")
  end
end
```

```output filename="OUTPUT"
could not save: WriteFailed("no/such/dir/shopping.txt", NotFound)
```

The example in `write.kex` ignored those results to keep it short. A real program that writes a file someone relies on should not.

Questions about the filesystem, such as `FS.File.exists?(path)`, `file?` and `directory?`, can't fail, so they simply return a `Bool`.

## File handles

`read` and `write` handle the whole file at once. That is the simplest way, as long as the file fits comfortably in memory. When you want to read a file a little at a time, or make many small writes, open it and work through a **handle**:

```kex filename="handle.kex"
using FS

main do
  match FS.File.open("groceries.txt", FS.Read) do
    Ok(file) => do
      IO.inspect(file.readLine)
      IO.inspect(file.readLine)
      file.close
    end
    Error(e) => IO.printLine("cannot open: ${e}")
  end
end
```

```output filename="OUTPUT"
Ok(Just("bread")) : Result<Optional<String>, ?>
Ok(Just("cheese")) : Result<Optional<String>, ?>
```

Each `readLine` reads the next line and moves forward in the file, so we never got to the yogurt. The result is wrapped twice, and both wrappers mean something. You get `Ok(Just(line))` for a line, `Ok(None)` once the file has run out, and an `Error` if reading itself failed, for example because the bytes aren't valid UTF-8.

> [!CAUTION]
> An open handle holds on to an operating system resource, so it has to be closed with `close`. If you open one by hand, every way out of your code has to close it, including early `return`s and failures. That is easy to get wrong, so prefer the block form below.

### The block form

Pass a block to `FS.File.open`, and it will open the file, run the block with the handle, then close the handle when the block is finished, no matter how it finished:

```kex
using FS

firstLine : String -> Result<String?, FileError>
foul firstLine(path) do
  FS.File.open(path, FS.Read) do |file|
    file.readLine.or { |_| None }
  end
end

main do
  IO.inspect(firstLine("groceries.txt"))
  IO.inspect(firstLine("chores.txt"))
end
```

```output filename="OUTPUT"
Ok(Just("bread")) : Result<Optional<String>, ?>
Error(OpenFailed("chores.txt", NotFound)) : Result<?, FileError>
```

`.or { |_| None }` treats a line we couldn't read like a missing one, which is fine for this function.

Why not `.or(None)`? The compiler refuses a bare `None` as the fallback and reminds you that `or` is meant for getting a plain value *out* of a result, while here the line is supposed to stay wrapped. The block form, which receives the error first, is accepted.

The type of `firstLine` tells the whole story. The outer `Result` says whether the file could be opened, while the `String?` inside says whether it had a first line at all, since an empty file has none. Two different questions, two different wrappers.

### File modes

The second argument of `open` is the mode, which decides what the handle can do:

| Mode | Can read | Can write | Effect on the existing content |
| --- | --- | --- | --- |
| `FS.Read` | ✅ | ❌ | Kept |
| `FS.Write` | ❌ | ✅ | Replaced (the file is truncated) |
| `FS.Append` | ❌ | ✅ | Kept, new content goes to the end |
| `FS.ReadWrite` | ✅ | ✅ | Kept, but writing starts at the beginning and overwrites what is there |

`FS.Write` and `FS.Append` create the file when it doesn't exist, while `FS.Read` and `FS.ReadWrite` fail with `OpenFailed`.

Let's put a to-do list together with them:

```kex filename="modes.kex"
using FS

main do
  FS.File.open("todo.txt", FS.Write) do |file|
    file.printLine("buy bread")
    file.printLine("buy cheese")
  end

  FS.File.open("todo.txt", FS.Append) do |file|
    file.printLine("hate on Monday")
  end

  let lines = FS.File.open("todo.txt", FS.Read) do |file|
    file.read.or("").lines
  end
  IO.printLine(lines)

  FS.File.delete("todo.txt")
end
```

```output filename="OUTPUT"
["buy bread", "buy cheese", "hate on Monday"]
```

The mode is not only checked at runtime. It is part of the handle's type: a handle opened with `FS.Read` is a `FileHandle<CanRead, CannotWrite>`. So writing through a read-only handle is caught before the program ever runs:

```kex filename="mode_error.kex"
using FS

main do
  FS.File.open("groceries.txt", FS.Read) do |file|
    file.printLine("more yogurt")  # ERROR: `printLine` expects argument 1 to be
                                 # FileHandle<A, CanWrite>, but got
                                 # FileHandle<CanRead, CannotWrite>
  end
end
```

The same is true the other way around. Calling `readLine` on a handle opened with `FS.Append` fails with `readLine expects argument 1 to be FileHandle<CanRead, A>, but got FileHandle<CannotRead, CanWrite>`.

### Writing anywhere

Standard output, standard error and writable file handles all implement the `Writable` trait. A function which only needs somewhere to write can take a `Writable`, and let the caller decide where the text goes:

```kex filename="writable.kex"
using FS

report : Writable -> [String] -> Void
foul report(out, items) do
  out.printLine("Shopping list:")
  items.each { |item| out.printLine("- ${item}") }
end

main do
  let items = ["bread", "cheese", "yogurt"]
  report(IO.out, items)

  FS.File.open("list.txt", FS.Write) do |file|
    report(file, items)
  end
  IO.printLine(FS.File.read("list.txt").or("").lines.count)
  FS.File.delete("list.txt")
end
```

```output filename="OUTPUT"
Shopping list:
- bread
- cheese
- yogurt
4
```

The first call printed to the screen, the second one wrote the very same four lines into `list.txt`. `IO.error` would send it to standard error instead. [Traits](../traits/) explain how this works.

> [!NOTE]
> For files too large to fit into memory, `FS.File.feed(path)` gives you its lines as a lazy `Feed`, which reads them only as you ask for them. The [Streams and feeds chapter](../streams/) shows how to use one.

## Environment variables

Environment variables are another kind of outside input. You read them from `ENV`, with the same functions as a `Map<String, String>`:

```kex filename="env.kex"
main do
  IO.inspect(ENV.get("SHOP"))
  IO.printLine(ENV.get("SHOP", "the corner shop"))
  IO.printLine(ENV.has?("SHOP"))
end
```

Run it once as it is, then once with the variable set:

```sh
kex env.kex
SHOP=Aldi kex env.kex
```

```output filename="OUTPUT"
None : Optional
the corner shop
false
Just("Aldi") : Optional<String>
Aldi
true
```

`ENV.get(key)` returns an `Optional`, since the variable might not be set at all. With a second argument it returns that default instead, so no unwrapping is needed.

Just like files, the environment can change between runs, so reading `ENV` is `foul`. This example won't compile:

```kex filename="env_error.kex"
let greeting -> String do
  "Hello, ${ENV.get("USER_NAME", "stranger")}!"  # ERROR: cannot call foul function 'ENV.get'
                                                 # from pure context
end
```

There is a nicer way than making `greeting` `foul`. `main` can receive the environment as its second parameter, right after the command-line arguments. From there it is a plain `Map` that can be passed around, and reading a parameter is pure:

```kex filename="env_param.kex"
greeting : Map<String, String> -> String
let greeting(env) do
  let name = env.get("USER_NAME", "stranger")
  "Hello, ${name}!"
end

main(args, env) do
  IO.printLine(greeting(env))
end
```

```sh
kex env_param.kex
USER_NAME=Ada kex env_param.kex
```

```output filename="OUTPUT"
Hello, stranger!
Hello, Ada!
```

> [!TIP]
> **Pass the environment in, instead of reaching out for it.** A function that takes `env` as a parameter shows its dependency in its signature, and testing it only needs an ordinary map.

Environment values are always strings. Convert and check them before the rest of the program uses them:

```kex filename="env_number.kex"
maxItems : Map<String, String> -> Integer?
let maxItems(env) do
  let text = env.get("MAX_ITEMS").try
  text.to(Integer)
end

main(args, env) do
  IO.inspect(maxItems(env))
end
```

```sh
kex env_number.kex
MAX_ITEMS=12 kex env_number.kex
MAX_ITEMS=lots kex env_number.kex
```

```output filename="OUTPUT"
None : Optional
Just(12) : Optional<Integer>
None : Optional
```

`.try` works on an `Optional` too: if `MAX_ITEMS` isn't set, `maxItems` returns `None` right there. A malformed number becomes `None` as well, since `to(Integer)` returns an `Optional`. So a missing variable and a malformed one look the same. If the user should learn *why* their setting was ignored, use `Integer.parse`, which returns a `Result` with the reason.

## JSON

[JSON](https://en.wikipedia.org/wiki/JSON) is the lingua franca of configuration files and web services. The `JSON` module parses it into ordinary Kex values: an object becomes a `Map` with string keys, an array becomes a list, and `null` becomes `Null`:

```kex filename="json.kex"
using JSON

main do
  let text = `{"name": "yogurt", "tags": ["dairy", "fresh"], "quantity": 2, "brand": null}`
  match JSON.parse(text) do
    Ok(value) => IO.inspect(value)
    Error(e)  => IO.printLine("not JSON: ${e}")
  end

  IO.inspect(JSON.parse("{broken"))
  IO.inspect(JSON.parse("[1, 2"))
end
```

```output filename="OUTPUT"
{ "brand": Null, "name": "yogurt", "quantity": 2, "tags": ["dairy", "fresh"] } : Map
Error(UnexpectedCharacter("expected object key", 1)) : Result<?, JSONError>
Error(UnexpectedEnd(5)) : Result<?, JSONError>
```

Notice that the keys came back sorted: a `Map` doesn't remember the order they were written in. And `null` is not `None`: `JSON.Null` is a value of its own, so a field set to `null` and a field that is missing stay different things. Broken input gives a `JSONError` with the position where the parser gave up. The backticks are handy here, since JSON is full of `"` characters which would need escaping otherwise.

### Narrowing a `JSON.Value`

The compiler cannot know what shape a JSON document will have before it reads it, so `parse` returns a `JSON.Value`, a union of everything a JSON document can hold:

```kex filename="stdlib"
# Under JSON:
type Value = String | Integer | Float | Bool | Null | [Value] | {String: Value}

parse : String -> Result<Value, JSONError>
```

You can print and compare a `Value`, but not much else: `value.get("name")` won't compile, since not every value is a map. To use it, first narrow it with a type pattern in a `match`, where `f: {String: Value}` only matches if the value is really a map (`{String: Value}` is the short way to write `Map<String, Value>`):

```kex filename="narrow.kex"
using JSON

describeValue : Value -> String
let describeValue(value) = match value do
  text: String       => "the text '${text}'"
  n: Integer         => "the number ${n}"
  f: {String: Value} => "an object with ${f.count} fields"
  Null               => "nothing at all"
  _                  => "something else"
end

foul show(text: String) do
  IO.printLine(JSON.parse(text).map(~describeValue).or("not JSON at all"))
end

main do
  show(`"yogurt"`)
  show(`42`)
  show(`{"a": 1, "b": 2}`)
  show(`[1, 2]`)
  show(`null`)
  show(`{broken`)
end
```

```output filename="OUTPUT"
the text 'yogurt'
the number 42
an object with 2 fields
something else
nothing at all
not JSON at all
```

The arms are tried from top to bottom, and the first type that fits wins. Inside an arm the binding has the narrowed type, so `text.upperCase` or `f.count` work there. `map` runs `describeValue` only when parsing succeeded.

### From JSON to records

Valid JSON can still have the wrong fields, or a `"lots"` where a number should be. The safest approach is to check everything once, at the edge of the program, and turn the document into a [record](../records/). From then on the rest of the code works with an `Item`, not with a `Value`:

```kex filename="items.kex"
using JSON

record Item do
  name     : String
  quantity : Integer
end

type ItemProblem = NotJSON(JSONError)
                 | NotAnObject
                 | MissingField(String)
                 | WrongType(String)

textField : Map<String, Value> -> String -> Result<String, ItemProblem>
let textField(fields, key) do
  match fields.get(key) do
    None        => Error(MissingField(key))
    Just(value) => match value do
      text: String => Ok(text)
      _            => Error(WrongType(key))
    end
  end
end

numberField : Map<String, Value> -> String -> Result<Integer, ItemProblem>
let numberField(fields, key) do
  match fields.get(key) do
    None        => Error(MissingField(key))
    Just(value) => match value do
      n: Integer => Ok(n)
      _          => Error(WrongType(key))
    end
  end
end

parseItem : String -> Result<Item, ItemProblem>
let parseItem(text) do
  let value = JSON.parse(text).mapError { |e| NotJSON(e) }.try
  let fields = match value do
    f: {String: Value} => f
    _                  => return Error(NotAnObject)
  end

  Ok(Item {
    name: textField(fields, "name").try,
    quantity: numberField(fields, "quantity").try
  })
end

main do
  IO.inspect(parseItem(`{"name": "yogurt", "quantity": 2}`))
  IO.inspect(parseItem(`{"name": "yogurt", "quantity": "lots"}`))
  IO.inspect(parseItem(`{"name": "yogurt"}`))
  IO.inspect(parseItem(`["yogurt", 2]`))
  IO.inspect(parseItem(`{"name": `))
end
```

```output filename="OUTPUT"
Ok(Item { name: "yogurt", quantity: 2 }) : Result<Item, ?>
Error(WrongType("quantity")) : Result<?, ItemProblem>
Error(MissingField("quantity")) : Result<?, ItemProblem>
Error(NotAnObject) : Result<?, ItemProblem>
Error(NotJSON(UnexpectedEnd(9))) : Result<?, ItemProblem>
```

It is a bit more code than just grabbing fields from the map, but every way the input can be wrong now has a name. `mapError` converts the parser's `JSONError` into our own `ItemProblem`, so that a single `.try` can pass it on. Inside `parseItem`, the `match` that picks out the map has a `return` in its fallback arm, so a non-object leaves the function right there, and below it `fields` is always a map. And `parseItem` is pure: it takes a string, so you can test it without any files.

### Writing JSON

`JSON.stringify` goes the other way. It never fails, since every Kex value has some JSON form. Records become objects with their fields in declaration order:

```kex filename="stringify.kex"
using JSON

record Item do
  name     : String
  quantity : Integer
end

main do
  let basket = [
    Item { name: "bread", quantity: 1 },
    Item { name: "yogurt", quantity: 2 }
  ]
  IO.printLine(JSON.stringify(basket))
  IO.printLine(JSON.stringify({ shop: "corner", open: true, owner: None }))
end
```

```output filename="OUTPUT"
[{"name":"bread","quantity":1},{"name":"yogurt","quantity":2}]
{"open":true,"owner":null,"shop":"corner"}
```

`None` became `null`, and the map's atom keys became strings. Write the result to a file with `FS.File.write`, and you have saved your basket.

> [!CAUTION]
> A correct parser does not protect your program from a gigantic input. When a document comes from someone you don't trust, check its size before reading the whole thing into memory, for example with `FS.File.size(path)`.

Continue with [Streams and feeds](../streams/).
