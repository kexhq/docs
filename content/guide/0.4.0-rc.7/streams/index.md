---
id: "guide-0-4-0-rc-7-streams"
title: "Streams and feeds"
description: "Compute values only when you need them, work with infinite sequences, and read big files one line at a time."
path: "/guide/0.4.0-rc.7/streams/"
draft: false
template: "page"
---
A list holds all of its elements at once. That's usually what you want, but not always: sometimes there are too many elements to fit into memory, sometimes there are infinitely many, and sometimes producing them is expensive and you will only need the first few anyway.

For these cases Kex has two more kinds of sequences. A `Stream` computes its elements only when you ask for them, while a `Feed` reads them from a source, like a file, exactly once. To make things concrete, we will count sheep until we fall asleep.

## Lists are eager

First, let's see what happens with a plain list. The block of `map` prints each sheep it counts, so we can see when the work happens:

```kex filename="eager.kex"
main do
  let sheep = [1, 2, 3, 4, 5].map do |n|
    IO.printLine("counting sheep ${n}")
    n
  end

  IO.printLine(sheep.take(2))
end
```

```output filename="OUTPUT"
counting sheep 1
counting sheep 2
counting sheep 3
counting sheep 4
counting sheep 5
[1, 2]
```

`map` on a list is [eager](https://en.wikipedia.org/wiki/Eager_evaluation): it counts all five sheep immediately, even though we only needed the first two. With five sheep this doesn't matter. With five billion it does, and with infinitely many sheep the program would never get to `take` at all.

## Creating a stream

`Stream.from` describes a sequence with a first element and a function that makes the next element from the current one:

```kex filename="sheep.kex"
main do
  let sheep = Stream.from(1) { |n| n + 1 }

  IO.printLine(sheep.take(5))
  IO.printLine(sheep.take(3))
end
```

```output filename="OUTPUT"
[1, 2, 3, 4, 5]
[1, 2, 3]
```

`sheep` is infinite: 1, 2, 3, and so on forever. That's not a problem, since creating the stream computes nothing. `take(n)` is what does the work: it computes the first `n` elements and returns them as an ordinary list.

A stream can also be read as many times as you like, and it always starts from the beginning. Taking three sheep after taking five gives the first three again.

The step function can do anything, as long as it makes a value of the same type:

```kex filename="from.kex"
main do
  IO.printLine(Stream.from(1) { |n| n * 2 }.take(8))
  IO.printLine(Stream.from(1.0) { |x| x / 2.0 }.take(4))
  IO.printLine(Stream.from("z") { |s| s + "z" }.take(4))
  IO.printLine(Stream.from(1.second) { |d| d * 2 }.take(4).map(&.wholeSeconds))
end
```

```output filename="OUTPUT"
[1, 2, 4, 8, 16, 32, 64, 128]
[1.0, 0.5, 0.25, 0.125]
["z", "zz", "zzz", "zzzz"]
[1, 2, 4, 8]
```

The last one doubles a [`Duration`](../time/#spans-of-time) at every step, which is how [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff) delays between retries are usually computed. `Stream.empty` is the stream without any elements, for when you need a stream but have nothing to put in it.

## Lazy pipelines

`map`, `filter` and `drop` work on streams too, but instead of a list they return another stream. Nothing runs until something is taken. Let's count sheep the noisy way again:

```kex filename="lazy.kex"
main do
  let sheep = Stream.from(1) { |n| n + 1 }.map do |n|
    IO.printLine("counting sheep ${n}")
    n
  end

  IO.printLine("nothing counted yet")
  IO.printLine(sheep.take(2))
end
```

```output filename="OUTPUT"
nothing counted yet
counting sheep 1
counting sheep 2
[1, 2]
```

The stream is [lazy](https://en.wikipedia.org/wiki/Lazy_evaluation): creating it printed nothing, and `take(2)` only counted the two sheep it needed.

In a pipeline of several steps, each element travels through the whole pipeline before the next one starts:

```kex filename="pipeline.kex"
main do
  let odd = Stream.from(1) { |n| n + 1 }
    .map do |n|
      IO.printLine("square ${n}")
      n * n
    end
    .filter do |n|
      IO.printLine("check ${n}")
      n.odd?
    end

  IO.printLine(odd.take(2))
end
```

```output filename="OUTPUT"
square 1
check 1
square 2
check 4
square 3
check 9
[1, 9]
```

With a list, `map` would square every element first and `filter` would check them afterwards. Here, `1` is squared and checked, then `2`, then `3`, and the stream stops as soon as it has two odd squares.

`drop` skips elements and still returns a stream, so `drop` and `take` together cut a window out of the middle. This is handy for paging:

```kex filename="pages.kex"
let sheep = Stream.from(1) { |n| n + 1 }

pageOf : Integer -> [String]
let pageOf(n) = sheep.drop(n * 3).take(3).map { |s| "sheep #${s}" }

main do
  IO.printLine(pageOf(0))
  IO.printLine(pageOf(1))
  IO.printLine(pageOf(100))
end
```

```output filename="OUTPUT"
["sheep #1", "sheep #2", "sheep #3"]
["sheep #4", "sheep #5", "sheep #6"]
["sheep #301", "sheep #302", "sheep #303"]
```

> [!TIP]
> **Keep the blocks of a stream pure.** The examples above print from inside `map` only to show *when* elements are computed. In real code, you shouldn't have to care when or how many times a stream calls your function, and with pure functions you don't.

## Infinite sequences

Many sequences from mathematics are easiest to describe as "start here and keep going". The step function of `Stream.from` takes only one value, so when the next element depends on more than one previous element, put them in a [tuple](../overview/compound-types/#tuples). The [Fibonacci sequence](https://en.wikipedia.org/wiki/Fibonacci_sequence) needs the last two numbers:

```kex filename="fibonacci.kex"
nextPair : (Integer, Integer) -> (Integer, Integer)
let nextPair((a, b)) = (b, a + b)

firstOf : (Integer, Integer) -> Integer
let firstOf((a, _)) = a

main do
  let fibs = Stream.from((0, 1), ~nextPair).map(~firstOf)

  IO.printLine(fibs.take(12))
  IO.printLine(fibs.filter(&.even?).take(5))
  IO.printLine(fibs.drop(100).take(1))
end
```

```output filename="OUTPUT"
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
[0, 2, 8, 34, 144]
[354224848179261915075]
```

The stream walks the pairs `(0, 1)`, `(1, 1)`, `(1, 2)`, `(2, 3)` and so on, and `map(~firstOf)` keeps the first number of each pair. Since we pass named functions, captured with `~`, no block is needed at all. Thanks to [arbitrary-precision](../values/#numbers) integers, the 101st Fibonacci number is no problem either, even though it's far too big for a 64-bit integer.

Filtering an infinite stream is also fine. Here are the [prime numbers](https://en.wikipedia.org/wiki/Prime_number), all of them:

```kex filename="primes.kex"
prime? : Integer -> Bool
let prime?(n) = n > 1 && (2..n).filter { |d| d * d <= n }.none? { |d| n % d == 0 }

main do
  let primes = Stream.from(2) { |n| n + 1 }.filter(~prime?)

  IO.printLine(primes.take(10))
  IO.printLine(primes.drop(999).take(1))  # the 1000th prime
end
```

```output filename="OUTPUT"
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
[7919]
```

> [!CAUTION]
> **Laziness postpones work, it doesn't make work disappear.** `take(1)` on a filtered stream has to keep looking until it finds a match. If no element ever matches, it looks forever:
>
> ```kex
> let negative = Stream.from(1) { |n| n + 1 }.filter { |n| n < 0 }
> negative.take(1)  # never finishes
> ```
>
> The same goes for `each` on an infinite stream. Always make sure something limits how far a stream is read.

### What streams can't do

A stream doesn't know how long it is, and finding out might take forever. So the functions which need to see every element, like `count`, `sum`, `sort` or indexing, are not defined for streams. Neither are `first`, `find` and `takeWhile`: a stream has `map`, `filter`, `drop`, `take` and `each`, and the rest is for lists. This example won't compile:

```kex filename="stream_count.kex"
main do
  let sheep = Stream.from(1) { |n| n + 1 }
  IO.printLine(sheep.count) # ERROR: `count` expects argument 1 to be Binary, but got Stream.Stream<Integer>
end
```

The compiler names a type that *does* have a `count` (here `Binary`), and `Stream` isn't one of them. It calls the stream type `Stream.Stream`, because the type `Stream` lives in a module also called `Stream`. The fix is to `take` a finite list first, then use any list function on it:

```kex filename="stream_count.kex"
main do
  let sheep = Stream.from(1) { |n| n + 1 }
  IO.printLine(sheep.take(100).count)
  IO.printLine(sheep.take(100).sum)
end
```

```output filename="OUTPUT"
100
5050
```

## Feeds

A stream can be read over and over. A file, a network connection or a keyboard can't: once a line was read, it's gone, and the next read gets the next line. A `Feed` models exactly this. `Feed.Elements` makes one from a list, which is handy for trying feeds out:

```kex filename="queue.kex"
main do
  let queue = Feed.Elements(["Ada", "Ben", "Cecil", "Dana", "Eve"])

  IO.printLine(queue.take(2))
  IO.printLine(queue.take(2))
  IO.inspect(queue.pull)
  IO.inspect(queue.pull)
  IO.printLine(queue.spent?)
end
```

```output filename="OUTPUT"
["Ada", "Ben"]
["Cecil", "Dana"]
Just("Eve") : Optional<String>
None : Optional
true
```

The same `take(2)` returned different names each time. Reading a feed consumes it. `pull` reads a single element, as an `Optional`, since the feed might have run out. `spent?` tells whether it has, but only after a read came back empty: right after pulling Eve, the feed doesn't know yet that she was the last.

`map`, `filter` and `drop` work on feeds as well, but they don't make a copy. The new feed reads from the same source:

```kex filename="shared_feed.kex"
main do
  let numbers = Feed.Elements([1, 2, 3, 4, 5, 6, 7, 8])
  let evens = numbers.filter(&.even?)

  IO.printLine(evens.take(2))
  IO.printLine(numbers.take(2))
  IO.printLine(evens.items)
end
```

```output filename="OUTPUT"
[2, 4]
[5, 6]
[8]
```

To find two even numbers, `evens` had to read `1`, `2`, `3` and `4` from `numbers`. So the next read from `numbers` starts at `5`. `items` reads everything that is left into a list. By then only `7` and `8` remained, and only `8` is even.

> [!IMPORTANT]
> **A feed can be read only once.** Two pipelines built from the same feed are not independent copies, they compete for the same elements. If you need the elements twice, read them into a list with `items` first.

## Files as feeds

Enough sheep. Feeds are mostly used for reading files line by line, so let's write a web shop's log file and look for errors in it:

```kex filename="shop_log.kex"
main do
  let log = [
    "08:00 INFO  server started",
    "08:15 INFO  order 1041: 2 x coffee mug",
    "09:02 ERROR payment provider timed out",
    "09:30 INFO  order 1042: 1 x notebook",
    "10:45 ERROR out of stock: tea towel",
    "11:00 INFO  order 1043: 3 x notebook"
  ]
  FS.File.write("shop.log", log.join("\n") + "\n").try

  let lines = FS.File.feed("shop.log").try
  lines.filter { |line| line.contains?("ERROR") }.each { |line| IO.printLine(line) }
  IO.printLine(lines.spent?)
end
```

```output filename="OUTPUT"
09:02 ERROR payment provider timed out
10:45 ERROR out of stock: tea towel
true
```

`FS.File.feed` opens the file and returns a `Feed<String>` of its lines, without the newline characters. Lines are read only when the pipeline asks for them, so the file could be many gigabytes large and the program would still only hold one line at a time. `each` reads until the end of the file, so the feed is spent afterwards. Writing and opening the file can both fail, and in `main`, `.try` stops the program if they do.

`FS.File.readLines` would read the whole file into a `[String]` list in one go. It's simpler, but only fine when the file is small.

### Skipping the header

A CSV file usually starts with a header line. `pull` reads it, and the rest of the feed then holds only data. A `var` can sum the numbers while the feed is drained, so the file never has to fit into memory:

```kex filename="sales.kex"
main do
  FS.File.write("sales.csv", "product,quantity\nmug,2\nnotebook,1\ntea towel,3\n").try

  let sales = FS.File.feed("sales.csv").try
  IO.printLine(sales.pull)

  var sold = 0
  sales.each do |line|
    sold += line.split(",").at(1).or("0").to(Integer).or(0)
  end
  IO.printLine(sold)
end
```

```output filename="OUTPUT"
product,quantity
6
```

`sales.drop(1)` would skip the header without handing it to you.

Each line is split at the comma, the second field is converted to an `Integer`, and a malformed line counts as `0`. That's fine for a demo, but [A complete command-line program](../walkthrough/) shows how to report such lines instead. The [Strings chapter](../strings/#splitting-and-joining) has more on taking lines like these apart.

### When the file is missing

Opening a file can fail, so `FS.File.feed` returns a [`Result`](../types/result/). So far `.try` stopped the program on a failure, but a function can handle the error instead:

```kex filename="first_errors.kex"
foul firstErrors(path: String, n: Integer) -> [String] do
  match FS.File.feed(path) do
    Ok(lines) => lines.filter { |l| l.contains?("ERROR") }.take(n)
    Error(e)  => ["cannot read ${path}: ${e}"]
  end
end

main do
  IO.printLine(firstErrors("missing.log", 1))
end
```

```output filename="OUTPUT"
["cannot read missing.log: ReadFailed(\"missing.log\", NotFound)"]
```

You could also write `FS.File.feed(path).or(Feed.empty)` to treat a missing file as an empty one. Be careful with that, though: a typo in the file name then looks exactly like a file without any errors in it.

> [!NOTE]
> `firstErrors` is `foul`, because it touches the file system. Tests can replace the file system with an in-memory fixture, so they don't need real files. The [Testing chapter](../testing/) shows how.

## From streams to feeds and back

A stream gives the same elements every time you read it, so it has to be able to produce them again. A feed walks forward once and forgets what it has passed. `toFeed` and `toStream` convert between the two:

```kex filename="convert.kex"
using Stream

main do
  let sheep = Stream.from(1) { |n| n + 1 }
  let once = sheep.toFeed

  IO.printLine(once.take(3))
  IO.printLine(once.take(3))
  IO.printLine(Stream.from(1) { |n| n + 1 }.toFeed.take(1000000).sum)

  let replay = Feed.Elements(["a", "b", "c"]).toStream
  IO.printLine(replay.take(2))
  IO.printLine(replay.take(3))
end
```

```output filename="OUTPUT"
[1, 2, 3]
[4, 5, 6]
500000500000
["a", "b"]
["a", "b", "c"]
```

Notice the `using Stream` at the top. `toFeed` comes with every stream, but `toStream` belongs to the `Stream` module, so a feed only has it after a `using Stream`. Without that line the compiler says so: ``undefined function `toStream` for `Feed<String>`. `Stream` adds it``.

`toFeed` turns a stream into a one-pass cursor, the way to walk a very long stream without holding on to its beginning: the third `printLine` sums a million sheep and forgets each one after adding it. `toStream` goes the other way and lets you read a feed's elements again, but to do that it has to keep everything it has read. Only use it on small feeds.

## Choosing a sequence

| Need | Use |
| --- | --- |
| A small amount of data you already have | List |
| Every number between two endpoints | [Range](../overview/compound-types/#ranges) |
| A computed, possibly infinite sequence you may read again | `Stream` |
| Input that arrives once, like a file, a socket or a big generated sequence | `Feed` |

When in doubt, start with a list. Reach for a stream when you notice you are computing more than you need, and for a feed when the data doesn't fit into memory or can only be read once.

Continue with [Testing](../testing/).
