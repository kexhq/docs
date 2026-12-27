---
id: "50ab8bb24650cc588a168caf3b79ce602e18baa6d79476030b8c5a82a230c238"
title: "Optional"
description: "Mark values that may be missing with `Optional`, and unwrap them with pattern matching, `if let`, `or` and `.try`."
path: "/guide/0.4.0-rc.8/types/optional/"
draft: false
template: "page"
---
Some computations might not be able to return any valid value. Therefore most languages have created a notion of a `NULL`, `nil`, `null` or even `nullptr` value. This could then be used as a stand-in for missing values. [This is now considered harmful and should be avoided.](https://en.wikipedia.org/wiki/Null_pointer#History)

## Optional values

Thus, Kex has no such value. Unfortunately, showing that a value is missing is still needed in a lot of places, so Kex uses the `Optional<T>` generic type or `T?` for short.

It is defined by the standard library in this way:

```kex check="skip"
type Optional<T> = Just(T) | None
```

For example, a list might not have a first element, therefore we have to show that:

```kex check="skip"
# In List:

first : [X] -> X?
let first([])       = None
let first([x | xs]) = Just(x)
```

So, our program won't crash when we try to get the first element of an empty list:

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let empty = []

  IO.printLine(nums.first)
  IO.printLine(empty.first)
end
```

```output filename="OUTPUT"
1

```

`printLine` won't show `None` values, but `inspect` will. This is because we usually don't want to show values which don't exist. However, `inspect` will help us by printing the exact internal shape, including its type and that the value is wrapped:

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let empty = []

  IO.inspect(nums.first)
  IO.inspect(empty.first)
end
```

```output filename="OUTPUT"
Just(1) : Optional<Integer>
None : Optional
```

Unfortunately, this also means that the compiler will not allow the same operations on an `Integer?` as an `Integer`, since it won't be able to tell if it will have a valid value at runtime. But this feature makes them safe to use in our programs.

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let ns = [10, 9, 3]

  IO.printLine(nums.first + ns.first) # Error: `+` is not defined
                                      # for Integer? and Integer?
end
```

### Unwrapping via pattern matching

To read back the value of an optional we have quite a few solutions. The first is to pattern match on the `Optional` constructors:

```kex
addFirsts : Integer? -> Integer? -> Integer
let addFirsts(Just(a), Just(b)) = a + b
let addFirsts(_, _)             = 0

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = [10, 9, 3]

  IO.printLine(addFirsts(nums.first, ns.first))
end
```

```output filename="OUTPUT"
11
```

### Unwrapping via `if let`

`if let` is a special case of `if`. It assigns a binding if the pattern matches:

```kex
let firstOf(list: [Integer]) -> Integer do
  if let Just(f) = list.first
    return f
  end
  return 0
end

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = [10, 9, 3]

  IO.printLine(firstOf(nums) + firstOf(ns))
end
```

```output filename="OUTPUT"
11
```

`else` works the same way as you would expect, but it doesn't make this example simpler, since we are already returning early:

```kex
let firstOf(list: [Integer]) -> Integer do
  if let Just(f) = list.first
    return f
  else
    return 0
  end
end
```

### Unwrapping via `or`

Very often we simply have a sensible default for the missing value. `or` gives back the wrapped value, or the default when there is none:

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.printLine(nums.first.or(0) + ns.first.or(0))
end
```

```output filename="OUTPUT"
1
```

The result is a plain `Integer`, so the `+` works without any more unwrapping.

Sometimes the default is expensive to compute, or computing it does something visible. Then give `or` a block instead. The block only runs when the value is `None`:

```kex
foul fallback(name: String) -> Integer do
  IO.printLine("${name} is empty, using 0")
  0
end

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.printLine(nums.first.or { fallback("nums") } + ns.first.or { fallback("ns") })
end
```

```output filename="OUTPUT"
ns is empty, using 0
1
```

`nums` has a first element, so its block never ran.

### Unwrapping via `try`

The last way to unwrap an `Optional` is to use `try`. This is not a function, even though it looks like it. It is a language construct:

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let ns = [10, 9, 3]

  IO.printLine(nums.first.try + ns.first.try)
end
```

```output filename="OUTPUT"
11
```

As you can see this is the easiest so far. And this is also the most dangerous of them. With both lists having elements it won't cause any problems. However, this will:

```kex
main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.printLine(nums.first.try + ns.first.try)
end
```

```output filename="OUTPUT"
Error: .try failed with no rescue handler: None
```

But this is only true for `main`. Inside a function, `.try` doesn't stop the program; it hands the `None` back to whoever called the function:

```kex
let addFirstOf(f: [Integer], s: [Integer]) do
  return Just(f.first.try + s.first.try)
end

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.inspect(addFirstOf(nums, ns))
  IO.inspect(addFirstOf(nums, nums))
end
```

```output filename="OUTPUT"
None : Optional
Just(2) : Optional<Integer>
```

`addFirstOf` doesn't say what it returns, so Kex works it out: `.try` may leave early with a `None`, and otherwise the sum comes back in a `Just`, so the result is an `Integer?`. Kex never adds the `Just` on its own: if we returned the plain sum, the compiler would ask us to write `Just(...)` around it.

If we promise a plain `Integer` instead, there's no room left for the `None`, and the compiler says so:

```kex
let addFirstOf(f: [Integer], s: [Integer]) -> Integer do
  return f.first.try + s.first.try  # ERROR: `.try` can fail, and `addFirstOf` returns Integer, which cannot hold the failure: return a Result or an Optional, or handle it with `trying` or a `rescue`
end
```

The compiler reports this once for each `.try` on the line. The error tells us a lot of things. Of course the most important one is that this operation can fail and we defined no protection against it.

## Protecting against failures

The easiest protection would be adding a `rescue`:

```kex
let addFirstOf(f: [Integer], s: [Integer]) do
  return f.first.try + s.first.try

rescue |e|
  return 0
end

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.printLine(addFirstOf(nums, ns))
end
```

The `rescue` caught the issue at runtime and returned from the function with a `0` instead.

For this example this could be further simplified, as we don't really care about the exact issue:

```kex
let addFirstOf(f: [Integer], s: [Integer]) do
  return f.first.try + s.first.try

rescue return 0
end

main do
  let nums = [1, 2, 3, 4, 5]
  let ns = []

  IO.printLine(addFirstOf(nums, ns))
end
```

The [Errors](../../errors/#recovering-with-rescue) chapter covers `rescue` in full, along with `trying` and designing your own error types.

Continue with [Result](../result/).
