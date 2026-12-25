---
id: "guide-0-4-0-rc-7-syntax"
title: "Syntax and control flow"
description: "Bindings, expressions, branches, loops, and punctuation."
path: "/guide/0.4.0-rc.7/syntax/"
draft: false
template: "page"
---
As a convention, most source files' extension is `.kex`, templates are `.ket` (Kex template), while test file names end with `.spec.kex`.

Every Kex program contains a special block called `main` which signifies the entry point of the program:

```kex filename="hello.kex"
main do
  IO.printLine("Hello, world!")
end
```

## Bindings and expressions

```kex filename="immutable.kex"
main do
  let x = 10
end
```

In the example above the `let` keyword binds the value `10` to the binding called `x`.

### Binding names

Binding names must start with a letter or `_`, although starting with `_` is reserved for internal identifiers.

| Binding name | Problem | Valid |
| --- | --- | --- |
| `helloWorld` | - | ✅ |
| `y` | - | ✅ |
| `hello_world2` | - | ✅ |
| `A` | Single capital letters are reserved for types (see later) | ❌ |
| `Something` | Valid, but discouraged: names like this are used for types | ✅ |
| `1more` | Cannot start with a number | ❌ |
| `.aaa` | Cannot start with a dot | ❌ |
| `__nice` | Valid, but discouraged | ✅ |
| `LANG` | Valid, usually used for "magic" bindings, for "constants" like `PI` | ✅ |
| `make` | Reserved Kex keyword | ❌ |
| `árvíztűrő` |  | ✅ |
| `Φ` |  | ✅ |

`let` bindings are always immutable; reassigning them is an error:

```kex filename="error_immutable.kex"
main do
  let x = 10
  x = 20       # ERROR: cannot assign to immutable binding: x
  let x = 11   # ERROR: cannot redeclare immutable binding: x
end
```

Immutability allows the compiler to optimize code generation and helps the programmer avoid accidental changes. Still, some algorithms are easier to express with mutable bindings.

### Mutable bindings

To create mutable bindings (actual variables), use the `var` keyword:

```kex filename="mutable.kex"
main do
  var y = 10
  y = 20

  IO.printLine(y) # Prints: 20

  y = y + 10
  IO.printLine(y) # Prints: 30
end
```

```output filename="OUTPUT"
20
30
```

Redeclarations are not allowed, even via `var`. Also, bindings must be declared either mutable or immutable, but never both:

```kex filename="error_decl.kex"
main do
  var y = 10
  var y = 20      # ERROR: cannot redeclare 'y': already declared with 'var'
  var y = "hello" # ERROR: cannot redeclare 'y': already declared with 'var'

  let y = 0       # ERROR: cannot redeclare 'y': was declared with 'var'

  a = 2           # ERROR: undefined variable: `a`, did you mean `y`?
end
```

> [!TIP]
> **Prefer immutable data structures over mutable ones.** Immutability helps eliminate bugs in the code, since the source of data is more predictable (changes cannot be made from unknown places, only the source).

### Comparisons

`<`, `>`, `==` and such operators allow comparisons to be made between values. Each of them evaluates to either `true` or `false`. These [booleans](https://en.wikipedia.org/wiki/Boolean_data_type) can then be used for making decisions in control structures.

| Spelling | Meaning |
| --- | --- |
| `x < y` | Evaluates to `true` if `x` is **smaller** than `y` |
| `x > y` | Evaluates to `true` if `x` is **greater** than `y` |
| `x <= y` | Evaluates to `true` if `x` is **smaller or equal to** `y` |
| `x >= y` | Evaluates to `true` if `x` is **greater or equal to** `y` |
| `x == y` | Evaluates to `true` if `x` is the **same** as `y` |
| `x != y` | Evaluates to `true` if `x` is **different** from `y` |

Boolean values also come with their own operators:

- `x && y` evaluates to `true` if **both** `x` **and** `y` are `true`.
- `x || y` evaluates to `true` if **either** `x` **or** `y` is `true`.
- `!x` evaluates to `true` if `x` is `false`, or `false` if `x` is `true`: always the **opposite**.

These operators allow the creation of complex expressions, which can be embedded into each other, if needed. `()` are used to define evaluation order.

> [!NOTE]
> "Evaluation order" is called precedence. Kex follows the usual rules: `*` and `/` go before `+` and `-`, arithmetic before comparisons, comparisons before `&&`, and `&&` before `||`. When in doubt, add parentheses.

```kex filename="bool.kex"
main do
  let a = 1
  let b = 2
  let c = false

  let r = (a < b) && (a != b) || (c || true)
  IO.printLine(r)
end
```

```output filename="OUTPUT"
true
```

> [!IMPORTANT]
> **Operators don't have to evaluate their operands in every case.**
>
> If the left side of `||` evaluates to `true`, there is no need to also check its right side, because it only needs either of them to be `true`.
>
> This is called [short-circuit evaluation](https://en.wikipedia.org/wiki/Short-circuit_evaluation): when the program runs, the right side is skipped whenever it could not change the result:
>
> ```kex filename="wont_print.kex"
> foul print do
>   IO.printLine("This will never be seen")
>   true
> end
>
> main do
>   let x = true || print # Output will be empty
> end
> ```
>
> `print` is defined with `foul` instead of `let`, because printing is a side effect. [Functions and blocks](../functions/#functions-with-side-effects) explains `foul`.

## Branches

### If ... else

Branches are defined via the keyword `if`:

```kex filename="if.kex"
main do
  let n = 5

  if n == 5
    IO.printLine("is 5")
  end
end
```

```output filename="OUTPUT"
is 5
```

The optional `else` branch runs if the condition doesn't hold:

```kex filename="if.kex"
main do
  let n = 5

  if n == 0
    IO.printLine("is zero")
  else
    IO.printLine("non-zero")
  end
end
```

```output filename="OUTPUT"
non-zero
```

### Elif

For multiple conditions `elif` can be used:

```kex
main do
  let n = 5

  let x = if n < 0
    "negative"
  elif n == 0
    "zero"
  else
    "positive"
  end

  IO.printLine(x)
end
```

```output filename="OUTPUT"
positive
```

This is possible because `if` always returns the value of the last expression of the branch that was evaluated, `"positive"` in the above example.

### Shortened condition

There is a shortened version of the conditional statement:

```kex
main do
  let n = -2

  let r = n >= 0 then "positive" else "negative"
  IO.printLine(r) # "negative"
end
```

```output filename="OUTPUT"
negative
```

> [!NOTE]
> In other languages this is done by the [ternary conditional operator](https://en.wikipedia.org/wiki/Ternary_conditional_operator) `?:`, which is absent in Kex. `then`/`else` seemed much more readable, especially when using predicate functions, since those end with `?`:
>
> ```kex
> let remainingQuotaFor(file: WebUpload, user: User) do
>   user.canUpload? then (user.fileQuota - file.size) else user.fileQuota
> end
> ```

### Trailing if

`if` can also be placed after the expression it guards:

```kex check="skip"
let canUpload?(file: WebUpload, user: User) do
  return true if user.canUpload?

  return false
end
```

## Matching

`match` is comparable to `switch`/`case` in other languages. It makes the selection between multiple values easier:

```kex
main do
  let n = 1

  let result = match n do
    -1 => "minus one"
    0  => "zero"
    1  => "one"
    _  => "something else"
  end
  IO.printLine(result)
end
```

```output filename="OUTPUT"
one
```

`_` matches anything, so the last arm catches every number the others didn't. The arms have to cover every possible value: without `_`, the compiler would refuse this `match`.

Just like in `if`...`else`, the match arms return their values as the result of `match` itself.

A `match` arm can contain multiple values, split via `,`:

```kex
main do
  let n = -1

  let result = match n do
    -1, 1 => "±1"
    0     => "zero"
    _     => "something else"
  end
  IO.printLine(result)
end
```

```output filename="OUTPUT"
±1
```

This keyword plays well with other language features; later chapters will introduce more useful usages, especially pattern matching.

## Loops

### While

Use collection functions when transforming a collection. For an explicitly stateful algorithm, `while` and `loop` support `break` and `next`:

```kex
main do
  let n = 5

  var i = 1
  var j = 1
  while i <= n do
    j = j * i
    i += 1
  end

  IO.printLine(j)
end
```

```output filename="OUTPUT"
120
```

The keyword `break` can be used to escape from the loop:

```kex
main do
  let n = 100

  var i = 1
  while i <= n do
    break if i.modulo(5) == 0

    i = i + 1
  end

  IO.printLine(i)
end
```

```output filename="OUTPUT"
5
```

> [!NOTE]
> The `modulo` function returns what is left over when one number is divided by another. In this case `i.modulo(5) == 0` returns `true` if `i` is divisible by `5` (nothing is left over from `i / 5`). The `%` operator gives the same answer for positive numbers, but it keeps the sign of the left side, so `-7 % 3` is `-1`, while `(-7).modulo(3)` is `2`.
>
> Functions will be discussed in later chapters.

`next` skips the rest of the current iteration:

```kex
main do
  var sum = 0
  var k = 0
  while k < 10 do
    k = k + 1
    next if k.modulo(2) == 0
    sum = sum + k
  end

  IO.printLine(sum)
end
```

```output filename="OUTPUT"
25
```

### Looping without conditions

Sometimes, especially when handling events, it makes sense to create loops without conditions. You could either use `while true do ... end` or the much more expressive `loop`. The keywords `break` and `next` work exactly the same within `loop`s:

```kex filename="loop_fact.kex"
main do
  let n = 5

  var i = 1
  var j = 1
  loop do
    j = j * i
    i += 1

    break if i > n
  end

  IO.printLine(j)
end
```

```output filename="OUTPUT"
120
```

Continue with [Values and primitive types](../values/).
