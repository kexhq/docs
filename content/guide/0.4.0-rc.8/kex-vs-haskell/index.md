---
id: "guide-0-4-0-rc-8-kex-vs-haskell"
title: "Kex vs Haskell"
description: "What carries over from Haskell to Kex, and what changes: evaluation, application, effects, data types, and type classes."
path: "/guide/0.4.0-rc.8/kex-vs-haskell/"
draft: false
template: "page"
---
If you have written [Haskell](https://en.wikipedia.org/wiki/Haskell), a lot of Kex will feel like home. Values are immutable, functions can be defined clause by clause, sum types and pattern matching do most of the heavy lifting, and there is no `null` hiding anywhere. Kex even kept `Just`, although `Nothing` was renamed to `None`.

On the surface, though, Kex looks more like Ruby than Haskell, and a few decisions go the other way on purpose. Ordinary evaluation is eager, function application needs parentheses, and effects are marked with a keyword instead of being encoded in the type of every action. This page walks through the topics one by one: first the Haskell version, then the Kex equivalent, and then what is the same, what differs and why.

The comparison targets Kex 0.4.0 and plain [Haskell 2010](https://www.haskell.org/onlinereport/haskell2010/) as compiled by GHC. GHC extensions can do far more than what is described here.

## At a glance

| Haskell | Kex | Notes |
| --- | --- | --- |
| `x = 10` | `let x = 10` | Both immutable |
| `f :: Int -> Int` | `f : Integer -> Integer` | One colon; the declaration is optional, and single-body functions usually put the types inline instead |
| `f x = x * 2` | `let f(x: Integer) = x * 2` | Parameters are written in parentheses |
| `f 2 3` | `f(2, 3)` or `2.f(3)` | Two forms of function application, see [UFCS](../functions/) |
| `add 10` | `~add(10)` | Partial application is explicit |
| `(* 2)` | `~(*)(2)` | Operator sections |
| `\x -> x + 1` | A block with one parameter `x` | Lambdas are [blocks](../functions/) |
| `case x of ...` | `match x do ... end` | Arms use `=>` |
| Guards on equations | `n when n < 0 => ...` | Guards live in `match` arms |
| `Maybe a`, `Just x`, `Nothing` | `A?`, `Just(x)`, `None` | See [Optional](../types/optional/) |
| `Either e a` | `A or! E`, `Ok(x)`, `Error(e)` | See [Result](../types/result/), Kex also has an [Either](../types/either/) |
| `do` notation over `Maybe`/`Either` | `.try` | Early exit on failure |
| `IO a` | `foul` functions | See [Side effects](../functions/) |
| `class` / `instance` | `trait` / `make ..., implement:` | See [Traits](../traits/) |
| `data User = User { name :: String }` | `record User do ... end` | See [Records](../records/) |
| Lazy lists, `[1..]` | `Stream.from(1) { ... }` | Laziness is opt-in |
| `String` is `[Char]` | `String` is its own type | `.chars` and `.join` convert between them |
| `forkIO`, `MVar` | Processes, tasks, `serving` | Kex runs on the BEAM |

## Bindings

Haskell doesn't allow bindings to be reassigned, and the same is true for Kex's `let` bindings. Redeclaring one in the same scope is an error, just like a duplicate definition in Haskell. The difference is that Kex also has `var` (short for variable), a binding that can be reassigned. Before you shudder: the [Effects and local state](../effects/) chapter explains that this is a local rebinding, not shared mutation. A `var` can't leak out of the function that declared it, so a function using one can still be perfectly pure:

```kex
let sumTo(limit: Integer) -> Integer do
  var total = 0
  var current = 1
  while current <= limit do
    total = total + current
    current = current + 1
  end
  total
end

main do
  IO.printLine(sumTo(100))
end
```

```output filename="OUTPUT"
5050
```

In Haskell you would write `sum [1..limit]` (and in Kex `(1..limit).sum`), so this is not an argument for loops. Some algorithms are just easier to read with a counter, and Kex lets you write them that way without giving up purity. There is no `where` clause, so helper values go into `let` bindings at the top of the body instead.

## Functions and type signatures

Haskell definitions are equations, often with a separate signature, and Kex has a very similar shape: one colon instead of two, and parentheses around the parameters. `factorial n = n * factorial (n - 1)` becomes `let factorial(n) = n * factorial(n - 1)`, and clauses are tried from top to bottom in both languages. A function with a single body usually puts the types into its definition instead, as in `let double(x: Integer) -> Integer = x * 2`. Both forms are explained in [Functions and blocks](../functions/).

Guards are where the two languages part ways. Haskell puts them on the equation:

```haskell
classify :: Integer -> String
classify 0 = "zero"
classify n
  | n < 0     = "negative"
  | n < 10    = "small"
  | otherwise = "large"
```

Kex clauses only match on patterns, so the conditions move into a `match` with `when` guards:

```kex
classify : Integer -> String
let classify(0) = "zero"
let classify(n) do
  match n do
    x when x < 0  => "negative"
    x when x < 10 => "small"
    _             => "large"
  end
end

main do
  [-5, 0, 7, 42].each do |n|
    IO.printLine("${n} is ${classify(n)}")
  end
end
```

```output filename="OUTPUT"
-5 is negative
0 is zero
7 is small
42 is large
```

`_` plays the role of `otherwise`. The [Syntax chapter](../syntax/) also shows `if`/`elif`/`else`, which is often the more natural fit when there is no pattern to match.

Kex's `Integer` is arbitrary-precision, just like Haskell's `Integer`, and `Int` is only a shorter name for it. Kex has fixed-width types like `Int64` too.

## Application, currying and sections

This is the change you will trip over the most. In Haskell every function takes one argument, and partial application is just application:

```haskell
add :: Integer -> Integer -> Integer
add a b = a + b

main :: IO ()
main = do
  print (map (add 10) [1, 2, 3])
  print (map (* 2) [1, 2, 3])
  print (map (subtract 1) [1, 2, 3])
  print (foldr (+) 0 [1 .. 10])
```

In Kex, the type `Integer -> Integer -> Integer` looks the same, but it describes a function with two parameters, and calling it with too few arguments is an error. To get a new function you ask for it with the `~` operator:

```kex
add : Integer -> Integer -> Integer
let add(a, b) = a + b

main do
  let addTen = ~add(10)
  IO.printLine(addTen(5))
  IO.printLine([1, 2, 3].map(~add(10)))
  IO.printLine([1, 2, 3].map(~(*)(2)))
  IO.printLine([1, 2, 3].map(~(-)(_, 1)))
  IO.printLine((1..10).reduce(0, ~(+)))
end
```

```output filename="OUTPUT"
15
[11, 12, 13]
[2, 4, 6]
[0, 1, 2]
55
```

`~add(10)` fixes the first argument, `~(*)(2)` is a section, and `_` leaves a position open, so `~(-)(_, 1)` is the `subtract 1` you would have written in Haskell (and spares you the classic `(- 1)` puzzle). A bare `~(+)` passes the operator itself, like `(+)`.

Why not just do what Haskell does? Because Kex has default arguments, and because an accidental partial application in a language with parentheses is almost always a bug. Writing `[1, 2, 3].map(add(10))` gives you a readable error (`` `add` expects 2 argument(s), got 1 ``) instead of a surprising type somewhere else.

## Composition and chaining

Haskell programmers compose right to left:

```haskell
main :: IO ()
main = print . sum . map (^ 2) . filter odd $ [1 .. 10]
```

Kex has no composition operator, no `$`, and no way to invent new operator symbols (you can only give existing ones like `+` a meaning for your own types). Instead, the value before a dot becomes the first argument of the function after it, so a pipeline reads left to right, in the order it runs:

```kex
main do
  let total = (1..10).filter(&.odd?).map { |n| n * n }.sum
  IO.printLine(total)
end
```

```output filename="OUTPUT"
165
```

None of these are methods on an object: `filter`, `map` and `sum` are ordinary functions, and the dot is only a different way of calling them. `&.odd?` is a short block that calls `odd?` on its argument, the closest thing Kex has to point-free style. The nearest Haskell relative of the chain is `&` from `Data.Function`: `[1 .. 10] & filter odd & map (^ 2) & sum`.

## Algebraic data types and pattern matching

A Haskell `data` declaration:

```haskell
data Shape = Circle Double | Rectangle Double Double
  deriving (Show, Eq)

area :: Shape -> Double
area (Circle r)      = pi * r * r
area (Rectangle w h) = w * h
```

The same in Kex is a [sum type](../types/), and the function is written clause by clause again:

```kex
type Shape = Circle(Float) | Rectangle(Float, Float)

areaOf : Shape -> Float
let areaOf(Circle(r))       = Math.PI * r * r
let areaOf(Rectangle(w, h)) = w * h

main do
  let shapes = [Circle(1.0), Rectangle(2.0, 3.0)]
  IO.printLine(shapes.map(&.areaOf))
  IO.printLine(shapes)
end
```

```output filename="OUTPUT"
[3.141592653589793, 6.0]
[Circle(1.0), Rectangle(2.0, 3.0)]
```

There is no `deriving` line, because sum types and records can already be printed, and `==` compares them by their contents. Constructor arguments go in parentheses, and generic types use angle brackets, so Haskell's `data Tree a` becomes `type Tree<A>`. `match` replaces `case`, and leaving out a constructor, in a `match` or in a function's clauses, is a compile error, where GHC only warns about it (with `-Wincomplete-patterns`, part of `-Wall`). The [Pattern matching chapter](../patterns/) covers list, tuple and record patterns.

## Maybe and Optional

Kex's `Optional` is Haskell's `Maybe` with `None` replacing `Nothing`. The standard library defines it as `type Optional<X> = Just(X) | None`, and `T?` is the short spelling you will see most of the time.

The interesting part is how you chain them. Haskell uses `do` notation to stop at the first `Nothing`:

```haskell
import qualified Data.Map as Map
import Text.Read (readMaybe)

portOf :: Map.Map String String -> Maybe Int
portOf settings = do
  text <- Map.lookup "port" settings
  port <- readMaybe text
  if port > 0 then Just port else Nothing
```

Kex uses `.try`, which unwraps a value and leaves the function on `None`:

```kex
portOf : Map<String, String> -> Integer?
let portOf(settings) do
  let text = settings.get("port").try
  let port = text.to(Integer).try

  return port > 0 then Just(port) else None
end

main do
  IO.inspect(portOf({ "port": "8080" }))
  IO.inspect(portOf({ "port": "http" }))
  IO.inspect(portOf({}))
end
```

```output filename="OUTPUT"
Just(8080) : Optional<Integer>
None : Optional
None : Optional
```

The `<-` arrows became `.try` suffixes. `.try` is a language construct, not a monadic bind, and the compiler only allows it where the failure has somewhere to go: here the function returns `Integer?`, so a missing value becomes `None`. In a function that returns a plain `Integer` you have to handle the failure yourself, for example with a `rescue`. [Optional](../types/optional/) shows all the ways to unwrap one, including `map` and `or`, which correspond to `fmap` and `fromMaybe`.

## Either and Result

Haskell uses `Either` for failures with a reason, with the error on the `Left` by convention:

```haskell
import Text.Read (readMaybe)

data PortProblem = NotNumeric String | OutOfRange Int
  deriving Show

parsePort :: String -> Either PortProblem Int
parsePort text =
  case readMaybe text of
    Nothing -> Left (NotNumeric text)
    Just n
      | n < 1 || n > 65535 -> Left (OutOfRange n)
      | otherwise          -> Right n

nextPort :: String -> Either PortProblem Int
nextPort text = do
  port <- parsePort text
  return (port + 1)
```

Kex has a separate `Result` type for this, written `A or! E`, so success and failure are never a matter of convention:

```kex
type PortProblem = NotNumeric(String) | OutOfRange(Integer)

# X or! E is shorthand for Result<X, E>
let parsePort(text: String) -> Integer or! PortProblem do
  let n = Integer.parse(text).try
  return Error(OutOfRange(n)) if n < 1 || n > 65535
  Ok(n)
rescue return Error(NotNumeric(text))
end

let nextPort(text: String) -> Integer or! PortProblem do
  let port = parsePort(text).try
  Ok(port + 1)
end

main do
  IO.printLine(nextPort("8080"))
  IO.printLine(nextPort("http"))
  IO.printLine(nextPort("70000"))
end
```

```output filename="OUTPUT"
8081
Error(NotNumeric("http"))
Error(OutOfRange(70000))
```

`printLine` shows the `8081` without its `Ok` wrapper (`IO.inspect` would show it). `Integer.parse` fails with its own `NumberParseError`, which doesn't fit into `PortProblem`, so the `rescue` at the end of the function turns it into `NotNumeric`. In `nextPort` the error types match, so `.try` simply passes the `Error` on, exactly what the `do` block did in Haskell.

> [!NOTE]
> Kex does have an `Either<L, R>` with `Left` and `Right`, but neither side means failure. Use it for "one of two things", and use `Result` when something can go wrong. See [Either](../types/either/).

## Laziness

Haskell is non-strict, so infinite lists are everyday tools:

```haskell
main :: IO ()
main = print (take 5 (filter even (map (^ 2) [1 ..])))
```

Kex evaluates eagerly. Lists are built right away, function arguments are evaluated before the call, and only a few operators like `&&` and `||` [short-circuit](../syntax/). A range like `1..1_000_000` stores only its two ends, but calling `map` or `filter` on it builds the whole list. When you want laziness, you ask for a stream:

```kex
let naturals = Stream.from(1) { |n| n + 1 }

main do
  let evenSquares = naturals.map { |n| n * n }.filter(&.even?)
  IO.printLine(evenSquares.take(5))
  IO.printLine(evenSquares.drop(5).take(3))
end
```

```output filename="OUTPUT"
[4, 16, 36, 64, 100]
[144, 196, 256]
```

`Stream.from(start) { ... }` produces `start`, then applies the block to get each next element. `map`, `filter` and `drop` stay lazy, while `take` gives back an ordinary list. The [Streams chapter](../streams/) has the details, including feeds, which are read only once.

Why eager by default? Kex runs on the BEAM, where processes, messages and IO are everywhere, and it is much easier to reason about when work happens (and how much memory it holds on to) when it happens right where you wrote it. You also never have to sprinkle `seq` or bang patterns around to avoid a space leak. The price is that you can't write `let xs = [1..]` and figure out later how much of it you need.

> [!CAUTION]
> **`.or(default)` evaluates its argument even when the value is present.** It is an ordinary function call, so the fallback is computed before the call, unlike Haskell's `fromMaybe`. If the fallback is expensive, pass it as a block instead, as in `.or { expensive() }`: the block runs only on `None`.

## Effects without IO

In Haskell an effect is a value of type `IO a`, and running it is the job of `main`:

```haskell
greeting :: String -> String
greeting name = "Hello, " ++ name ++ "!"

main :: IO ()
main = mapM_ (putStrLn . greeting) ["Ada", "Grace"]
```

Kex keeps the separation, but marks it on the function instead of in its type. Pure functions are defined with `let`, and functions which may have side effects are defined with `foul`:

```kex
greeting : String -> String
let greeting(name) = "Hello, ${name}!"

greetAll : [String] -> Void
foul greetAll(names) do
  names.each { |name| IO.printLine(greeting(name)) }
end

main do
  greetAll(["Ada", "Grace"])
end
```

```output filename="OUTPUT"
Hello, Ada!
Hello, Grace!
```

The rule is the one you know: a pure function can't call an impure one. Calling `IO.printLine` from a `let` function fails with `cannot call foul function 'IO.printLine' from pure context`. (The one exception is `IO.inspect`, a debugging aid much like `trace` from `Debug.Trace`. Calls into Erlang through the `BEAM.` namespace aren't checked either, so mark a function `foul` yourself when such a call has side effects.) The difference is what an effect is. Calling a `foul` function simply performs it; there is no action value to pass around, store in a list or run twice. `mapM_`, `when`, `forM` and friends are just `each`, `if` and `map`, and Kex's `do ... end` is a plain block, not monadic `do` notation.

This was a deliberate trade-off. Kex wants the guarantee that matters most (a pure function doesn't do spooky action at a distance) without asking everyone to learn monads and monad transformers first. You lose the ability to abstract over effects as values, which Haskell is genuinely excellent at. If you want to swap out an effectful service, for example in tests, Kex offers [capabilities](../effects/) instead.

## Type classes and traits

A Haskell type class with a default method:

```haskell
class Shaped a where
  area :: a -> Double
  summary :: a -> String
  summary x = "shape with area " ++ show (area x)

newtype Disc = Disc Double
newtype Square = Square Double

instance Shaped Disc where
  area (Disc r) = pi * r * r

instance Shaped Square where
  area (Square s) = s * s
  summary (Square s) = "square with side " ++ show s
```

Kex calls these traits. Required functions are declarations, defaults have a body, and `make` attaches the implementation to a type:

```kex
trait Shaped do
  area :> Float
  let summary -> String = "shape with area ${this.area}"
end

record Disc do
  radius : Float
end

record Square do
  side : Float
end

make Disc, implement: Shaped do
  let area -> Float = Math.PI * @radius * @radius
end

make Square, implement: Shaped do
  let area -> Float = @side * @side
  let summary -> String = "square with side ${@side}"
end

main do
  IO.printLine(Disc { radius: 1.0 }.summary)
  IO.printLine(Square { side: 2.0 }.summary)
  IO.printLine(Disc { radius: 1.0 } == Disc { radius: 1.0 })
end
```

```output filename="OUTPUT"
shape with area 3.141592653589793
square with side 2.0
true
```

`:>` is a declaration with the receiver implied, so `area :> Float` reads as "`area` takes the implementing value and returns a `Float`". Inside `make`, `@radius` is short for `this.radius`. `Eq` and `Show` come for free, and `Ord` corresponds to the `Comparable` trait. One difference to watch for: a type that implements `Comparable` also gets its `==` from `compare`, so there is no separate `Eq` to disagree with `Ord`.

### Functor and Monad

Kex also has `Functor` and `Monad`, as traits over a type constructor. They build on each other as in GHC's standard library: `Monad` requires `Applicable`, which requires `Functor`. The names are a little different: `fmap` is `map`, `pure` is `wrap`, `liftA2` is `mapWith` (with the function last), and `>>=` is `into`. Lists, `Optional` and `Result` implement them, and so can your own types. One `make` block for `Monad` covers all three:

```kex filename="monad.kex"
type Box<A> = Box(A)

make Box<A>, implement: Monad do
  let map(@Box(x), f) = Box(f(x))
  let wrap(x) = Box(x)
  let mapWith(@Box(x), Box(y), f) = Box(f(x, y))
  let into(@Box(x), f) = f(x)
end

let incremented(M is Monad => xs: M<Integer>) -> M<Integer>
  = xs.into { |x| M.wrap(x + 1) }

main do
  IO.inspect(incremented([1, 2]))
  IO.inspect(incremented(Just(1)))
  IO.inspect(incremented(Box(1)))
end
```

```output filename="OUTPUT"
[2, 3] : [Integer]
Just(2) : Optional<Integer>
Box(2) : Box
```

In a `make` block `@` marks the pattern for the value the function is called on, so `@Box(x)` is the box itself, while the plain `Box(y)` in `mapWith` is an argument. `M is Monad =>` is the Kex way of writing `Monad m =>`, and `M.wrap` calls `wrap` of whichever monad `M` turns out to be. That said, there's no `do` notation, no monad transformers and no `mtl`. In everyday Kex code you mostly use `.try` on optionals and results, and reach for the traits when you really want "any monad". If your Haskell code leans on transformer stacks, plan to rewrite those parts in a more concrete style.

## Record syntax and records

The `Disc` and `Square` in the traits example are records, Kex's answer to Haskell's record syntax. Fields are read with a dot, so two records can both have a `radius` without any accessor clashes, and `Disc { ...disc, radius: 2.0 }` copies a value with one field changed, like `disc { radius = 2.0 }` would. The [Records chapter](../records/) has the rest.

## Concurrency

Haskell has green threads and `MVar`s or STM for shared state:

```haskell
import Control.Concurrent

main :: IO ()
main = do
  box <- newEmptyMVar
  _ <- forkIO (putMVar box (sum [1 .. 1000 :: Integer]))
  result <- takeMVar box
  print result
```

Kex runs on the BEAM, so its model is Erlang's: lightweight processes that share nothing and talk through messages. For "run this somewhere else and give me the answer", a task is the shortest route:

```kex
let slowSum(limit: Integer) -> Integer = (1..limit).sum

main do
  let firstTask = Task.start { slowSum(1_000) }
  let secondTask = Task.start { slowSum(2_000) }
  IO.printLine(firstTask.await(timeout: 5000))
  IO.printLine(secondTask.await(timeout: 5000))
end
```

```output filename="OUTPUT"
500500
2001000
```

`await` returns a `Result`, because the other process may fail or time out. There is no STM, and the standard library has no shared mutable memory apart from `Process.Shared`, a named slot that every process on the node can read with `get` and replace with `put`. Writing to it is expensive, so it is meant for data that is read constantly and changed rarely, such as configuration. State that has to outlive a call lives in a process, usually a [typed server](../servers/). The [Processes chapter](../processes/) explains messages, mailboxes and timeouts.

## Where Haskell is stronger

To be fair about it:

- **The type system.** A more mature type system, with effects baked right into it.
- **Effects as values.** Being able to pass, combine and interpret `IO` actions (or your own effect types) is powerful, and `foul` deliberately doesn't try to do that.
- **Laziness when you want it.** Knot-tying, infinite structures and `where`-clauses that are computed only when needed are natural in Haskell; in Kex you have to reach for streams explicitly.
- **Maturity.** Hackage, decades of research and tooling. Kex is pre-1.0 and changes between releases.

In exchange, Kex gives you eager, predictable evaluation, a familiar syntax for people who never saw a monad, and the BEAM's processes, fault tolerance and distribution out of the box.

Continue with [Functions and blocks](../functions/), [Types](../types/), [Errors](../errors/) or [Streams and feeds](../streams/).
