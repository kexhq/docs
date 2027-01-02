---
package: prelude
version: "0.5.0-alpha.1-dev"
source: evaluator.kex
title: Evaluator
entities:
  - { kind: module, name: "Evaluator" }
---

# Evaluator

## module `Evaluator`

Runs Kex source code at run time, in a sandbox.

Use it for code your program is given, such as a formula in a config file or a filter a user typed. Each call gets a fresh evaluator that cannot see the caller's variables, and the code can reach only what `EvaluatorOptions` allows. Step and depth limits stop a runaway program.

```kex
using Evaluator

Evaluator.runExpression("1 + 2")           # => Ok(3)
Evaluator.runExpression("[3,1,2].sort")    # => Ok([1, 2, 3])
```

Nothing here is in scope until `using Evaluator`. On BEAM a call runs the code through the `kex` executable, under the same limits; lending functions with `EvaluatorOptions.modules` works only under the walker (`kex -R`). An answer holding an atom, a type or a constructor that the calling program does not have comes back as an `Error` there: BEAM never frees an atom.

### `run`

```kex
run(source: String) -> Result<Any, EvaluationError>
run(source: String, opts: EvaluatorOptions) -> Result<Any, EvaluationError>
```

Evaluates a whole Kex program and returns its result.

The source may declare functions, records and a `main`, as a file would, and the result is what `main` returns. Source that does not parse or check, a call the sandbox does not allow, running past a limit, and a failure while it runs, `die` included, come back as an `Error` saying which (`EvaluationError`).

**Parameters**

  - `source` — the Kex program to run
  - `opts` — what the sandbox allows; omitted for the defaults

**Returns**: the program's result, or why it failed

**Examples**

```kex
Evaluator.run("main do 1 + 1 end")   # => Ok(2)
```

_Running a user-supplied script with a tighter budget_

```kex
Evaluator.run(script, EvaluatorOptions {
  allow: [:Math, :List],
  maxSteps: 10_000
})
```

### `runExpression`

```kex
runExpression(source: String) -> Result<Any, EvaluationError>
runExpression(source: String, opts: EvaluatorOptions) -> Result<Any, EvaluationError>
```

Evaluates a single Kex expression and returns its value.

Use it when the input is a formula: there is no `main` to write. It fails as `run` does.

**Parameters**

  - `source` — the Kex expression to evaluate
  - `opts` — what the sandbox allows; omitted for the defaults

**Returns**: the value, or why it failed

**Examples**

```kex
Evaluator.runExpression("1 + 2")          # => Ok(3)
Evaluator.runExpression("[3,1,2].sort")   # => Ok([1, 2, 3])
Evaluator.runExpression("nope()")
# => Error(CheckFailed(["1:1: undefined function: `nope`"]))
```

_Evaluating a formula from a config file_

```kex
Evaluator.runExpression(formula).or(0)
```

## type `EvaluationError`

Why evaluated code produced no result.

Each kind asks something different of the caller: wrong source (`ParseFailed`, `CheckFailed`), source that may be right but ran out of budget (`StepLimitReached`, `DepthLimitReached`), a call the options do not allow (`NotAllowed`), and a failure while it ran, a `die` included (`Failed`). `message` says it in words.

**Examples**

```kex
match Evaluator.run(source) do
  Ok(value)                         => value
  Error(StepLimitReached(steps)) => "gave up after ${steps} steps"
  Error(error)                      => error.message
end
```

**Variants**

  - `ParseFailed(String, Integer, Integer)`
  - `CheckFailed([String])`
  - `StepLimitReached(Integer)`
  - `DepthLimitReached(Integer)`
  - `NotAllowed(String)`
  - `Failed(String)`

Implements [`Errorable`](errorable.md#trait-errorable-errorable).

### Functions

#### `message` (from Errorable)

```kex
message -> String
```

The error in words, with its line and column for a parse error.

**Returns**: what went wrong

**Examples**

```kex
Evaluator.ParseFailed("unexpected token: Eof", 1, 7).message
# => "parse error at 1:7: unexpected token: Eof"
```

## record `EvaluatorOptions`

What evaluated code may call, and how long it may run.

By default it gets pure computation over the common data types, with no filesystem, network or processes. Narrow `allow` or lower the limits for less trusted source.

**Fields**

  - `allow` : [[Atom](atom.md#make-atom)] (optional)
  - `modules` : {[String](string.md#make-string): {[String](string.md#make-string): (Any) -> Any}} (optional)
  - `maxSteps` : Int (optional)
  - `maxDepth` : Int (optional)


