---
id: "e27130a6b444525342272265038f2f4d3e8254839575c7420f368f3dfaf99689"
title: "Result"
description: "Return either a value or an error with `Result`, and check which one you got with pattern matching, `if let` and predicates."
path: "/guide/0.4.0-rc.7/types/result/"
draft: false
template: "page"
---
`Result` is a sibling of `Optional`. It is defined and works very similarly, but instead of only wrapping one value, it can also wrap an error.

## Shape

Within the standard library, `Result` is defined like this:

```kex check="skip"
# In the prelude:
type Result<T, E> = Ok(T) | Error(E)
```

Instead of `Just`, the `Result`'s value is wrapped via the `Ok` constructor. It wraps the value exactly the same as `Just` does. Moreover, it also has an `Error` constructor which can wrap the error.

## Usage

Let's say we want to convert a string to a number. This operation can fail in many ways (empty input, non-number input, etc.), so its errors must be handled appropriately:

```kex
main do
  let r1 = Integer.parse("1337") # => Ok(1337)
  IO.printLine(r1)

  let r2 = Integer.parse("5 EUR") # => Error(Trailing(5, " EUR")) : Result<Integer, NumberParseError>
end
```

When the conversion is successful, the returned value will be wrapped in the `Ok(T)` constructor. This fact can then be checked in many ways, similarly to `Optional<T>`.

### Using pattern matching

Normal pattern matching works with both of `Result`'s constructors:

```kex
printParsed : Result<Integer, NumberParseError> -> Void
foul printParsed(Ok(n))    = IO.printLine("The parsed number is: ${n}")
foul printParsed(Error(_)) = IO.printError("Not a number :(")

main do
  printParsed(Integer.parse("1337"))
end
```

One other way is to pattern-match in the `if let` condition:

```kex
main do
  if let Ok(n) = Integer.parse("1337")
    IO.printLine("The parsed number is: ${n}")
  else
    IO.printLine("Not a number :(")
  end
end
```

```output filename="OUTPUT"
The parsed number is: 1337
```

If the pattern match fails, the `else` branch will be executed. This branch is optional, so omitting it will work, too:

```kex
main do
  if let Ok(n) = Integer.parse("1337")
    IO.printLine("The parsed number is: ${n}")
  end
end
```

```output filename="OUTPUT"
The parsed number is: 1337
```

If the condition cannot be matched, no code will run.

### Using predicate functions

The `ok?` and `error?` predicates can also be used for checking validity of the computation:

```kex
main do
  let r = Integer.parse("1337")
  if r.ok?
    IO.printLine("The parsed number is: ${r.try}")
  end
end
```

Since `ok?` is only true for an `Ok`, the `r.try` inside the `if` can never fail. Its opposite is `error?`, which is only true for an `Error`.

## Returning results

Our own functions can return a `Result`, too. Wrap the value in `Ok` when the computation succeeds and the reason in `Error` when it doesn't:

```kex
let parseDigit(ch: Char) -> Result<Integer, String> do
  let isDigit = ch.in?('0'..'9')  # ch.digit? would also work

  return Error("'${ch}' is not a digit") if !isDigit
  return Ok(ch.codepoint - '0'.codepoint)
end

main do
  IO.printLine(parseDigit('7'))
  IO.printLine(parseDigit('x'))
end
```

```output filename="OUTPUT"
7
Error("'x' is not a digit")
```

Just like it does with `Just`, `printLine` shows only the value of an `Ok`, but keeps the `Error` visible. The return type could also be written as `Integer or! String`, the [syntactic sugar](../#typing-syntax-summary) for `Result<Integer, String>`.

Continue with [Either](../either/).
