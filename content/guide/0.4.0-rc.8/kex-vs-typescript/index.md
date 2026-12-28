---
id: "guide-0-4-0-rc-8-kex-vs-typescript"
title: "Kex vs TypeScript"
description: "Port a small delivery tracker from TypeScript to Kex, and see where records, optionals, unions, mutation, errors, effects, and traits differ."
path: "/guide/0.4.0-rc.8/kex-vs-typescript/"
draft: false
template: "page"
---
[TypeScript](https://en.wikipedia.org/wiki/TypeScript) programmers already like types, so a lot of Kex will make sense right away: there are unions, generics, inference and optional values. The surprises are elsewhere. Kex types are nominal instead of structural, values never change, errors are returned instead of thrown, and functions which print or fetch have to admit it.

Instead of a list of features, let's port something: a tiny delivery tracker. It has parcels, a recipient who may be missing, a status that changes as the parcel moves, and some code that prints what is going on. Each step starts with TypeScript, then shows the Kex version and what changes in meaning. You can read the page in order or jump to the topic you need.

The comparison targets Kex 0.4.0 and TypeScript 7 with `strict` enabled, which has been the default since TypeScript 6.0.

## At a glance

| TypeScript | Kex | Notes |
| --- | --- | --- |
| `const x = 1` | `let x = 1` | Kex's `let` is TypeScript's `const`, and then some |
| `let x = 1` | `var x = 1` | A binding that can be reassigned |
| `function f(n: number): string` | `let f(n: Integer) -> String` | `foul` instead of `let` for side effects |
| `(n) => n * 2` | A block with one parameter `n` | See [Blocks](../functions/) |
| `` `Hello, ${name}` `` | `"Hello, ${name}"` | Same interpolation, ordinary quotes |
| `number` | `Integer`, `Float`, `Number` | `Integer` is arbitrary-precision |
| `interface`, object literal | `record`, `Parcel { ... }` | Nominal, not structural |
| `x?: T`, `undefined` | `T?`, `Just(x)` or `None` | See [Optional](../types/optional/) |
| `a?.b ?? c` | `a.map(...).or(c)` |  |
| `interface` with functions, `implements` | `trait`, `make X, implement: Trait` | See [Traits](../traits/) |
| Discriminated union | Sum type | See [Types](../types/) |
| `switch` on `kind` | `match` | Exhaustive by default |
| `throw`, `try`/`catch` | `Result`, `.try`, `rescue` | See [Errors](../errors/) |
| Branded types | `distinct type` |  |
| `Promise`, `async`/`await` | Tasks and processes | See [Processes](../processes/) |

## 1. Give a parcel a shape

A TypeScript interface describes the fields a parcel should have:

```typescript
interface Parcel {
  id: number;
  recipient?: string;
}

const parcel: Parcel = { id: 42, recipient: "Ada" };
console.log(parcel.id); // 42
```

In Kex, a [record](../records/) declares the fields and is also how you construct a value:

```kex
record Parcel do
  id : Integer
  recipient : String? = None
end

let parcel = Parcel { id: 42, recipient: Just("Ada") }

main do
  IO.printLine(parcel.id)
end
```

```output filename="OUTPUT"
42
```

The constructor must supply `id`; leaving it out is a compile error (`missing mandatory field`). `recipient` may be omitted, because it defaults to `None`.

The bigger difference is invisible in this snippet. TypeScript checks types [structurally](https://www.typescriptlang.org/docs/handbook/type-compatibility.html): any object with an `id: number` (and no `recipient` of some other type) is a `Parcel`, whether or not anyone meant it to be one. Kex's `Parcel` is a named type, and only values built as a `Parcel` are parcels. Two records with the same fields are still two different types. This rules out a class of mix-ups, at the cost of some flexibility that TypeScript programmers rely on for quick object literals.

## 2. Handle the missing recipient

In TypeScript an optional field may be `undefined`, and optional chaining with nullish coalescing gives it a fallback:

```typescript
function recipientLabel(parcel: Parcel): string {
  return parcel.recipient?.toUpperCase() ?? "UNASSIGNED";
}

console.log(recipientLabel(parcel));    // ADA
console.log(recipientLabel({ id: 43 })); // UNASSIGNED
```

Kex has no `undefined` or `null`. The field is an [Optional](../types/optional/) instead, a `String?`, which is either `Just("Ada")` or `None`. The snippet reuses `Parcel` and `parcel` from step 1:

```kex
let recipientLabel(value: Parcel) -> String = value.recipient.map(&.upperCase).or("UNASSIGNED")

main do
  IO.printLine(recipientLabel(parcel))
  IO.printLine(recipientLabel(Parcel { id: 43 }))
end
```

```output filename="OUTPUT"
ADA
UNASSIGNED
```

`map` transforms the name only when there is one, just like `?.`, and `or` supplies the fallback, like `??`. These aren't methods on the optional: the value before a dot simply becomes the first argument of an ordinary function ([UFCS](../functions/#uniform-function-call-syntax-and-chaining)), so `value.recipient.map(...)` is `map(value.recipient, ...)`. `&.upperCase` is a short block that calls `upperCase` on its argument, like `(name) => name.toUpperCase()`.

With `strictNullChecks`, TypeScript is honestly quite close here. The difference is that a TypeScript project can turn that option off, and a single `!` silences it for one expression. Kex has neither: a `String?` never passes for a `String`. When the absence has a reason that callers need to know, use a `Result` instead, as shown in step 5.

## 3. Make the possible states visible

The tracker needs three states. TypeScript uses a discriminated union, where `kind` decides which other fields are available:

```typescript
type Delivery =
  | { kind: "queued" }
  | { kind: "sent"; receipt: string }
  | { kind: "failed"; reason: string };

function statusText(value: Delivery): string {
  switch (value.kind) {
    case "queued": return "waiting";
    case "sent": return `receipt ${value.receipt}`;
    case "failed": return `failed: ${value.reason}`;
  }
}

const statuses: Delivery[] = [
  { kind: "queued" },
  { kind: "sent", receipt: "R-42" },
  { kind: "failed", reason: "offline" },
];
statuses.forEach((status) => console.log(statusText(status)));
```

Kex names the three alternatives directly, as a [sum type](../types/):

```kex
type Delivery = Queued | Sent(String) | Failed(String)

let statusText(value: Delivery) -> String do
  match value do
    Queued         => "waiting"
    Sent(receipt)  => "receipt ${receipt}"
    Failed(reason) => "failed: ${reason}"
  end
end

main do
  [Queued, Sent("R-42"), Failed("offline")].each do |status|
    IO.printLine(statusText(status))
  end
end
```

```output filename="OUTPUT"
waiting
receipt R-42
failed: offline
```

`Sent` carries a receipt, `Failed` carries a reason and `Queued` carries nothing. There is no `kind` field to spell correctly, because the constructor itself is the tag, and the pattern `Sent(receipt)` both selects the case and pulls out its payload.

What happens when someone adds a `Returned` state? In TypeScript, the `switch` above would only complain because of the declared `string` return type, and many codebases add an `assertNever(value)` helper to make sure. In Kex, every `match` has to be exhaustive, so the compiler points at each one: `non-exhaustive match on Delivery: missing case(s) Returned`. See [Pattern matching](../patterns/) for guards and nested patterns.

## 4. Update a list of parcels

This is where familiar-looking collection code can mislead you. A TypeScript `const` prevents rebinding the variable, but `push` still changes the array it refers to:

```typescript
const parcels: number[] = [42];
const earlier = parcels;
parcels.push(43);
console.log(parcels.length); // 2
console.log(earlier.length); // 2, the same array
```

Kex values are always immutable, so there is nothing to `push` into. Instead, `var` declares a binding that may change, and `push!` rebinds it to a new list:

```kex
main do
  var parcels = [42]
  let earlier = parcels
  parcels.push!(43)
  IO.printLine(parcels.count)
  IO.printLine(earlier.count)
end
```

```output filename="OUTPUT"
2
1
```

`earlier` still holds the old list. In other words, Kex's `let` is what you might have hoped `const` was: not just "this name won't be reassigned", but "this value won't change, ever". TypeScript can get part of the way with `readonly` and `as const`, but those are opt-in and compile-time only, and `readonly` is shallow. The [Effects and local state](../effects/) chapter explains how local `var` bindings and process-owned state cover the cases where you really need change.

## 5. Errors without exceptions

Tracking codes come from the outside world, so parsing one can fail. The typical TypeScript version throws:

```typescript
function parseTrackingCode(code: string): number {
  if (!code.startsWith("PKG-")) throw new Error(`${code}: not a parcel code`);
  const digits = code.slice(4);
  if (!/^\d+$/.test(digits)) throw new Error(`${code}: broken number`);
  return Number(digits);
}

for (const code of ["PKG-42", "PKG-x", "BOX-1"]) {
  try {
    console.log(`parcel ${parseTrackingCode(code)}`);
  } catch (e) {
    console.log((e as Error).message);
  }
}
```

Kex has no `throw`. A function which can fail returns a [Result](../types/result/), written `Integer or! TrackingError`, and the possible errors are a sum type:

```kex
type TrackingError = WrongPrefix(String) | NotANumber(String)

let parseTrackingCode(code: String) -> Integer or! TrackingError do
  return Error(WrongPrefix(code)) if !code.startsWith?("PKG-")

  match Integer.parse(code.drop(4)) do
    Ok(id)   => Ok(id)
    Error(_) => Error(NotANumber(code))
  end
end

main do
  ["PKG-42", "PKG-x", "BOX-1"].each do |code|
    match parseTrackingCode(code) do
      Ok(id)                => IO.printLine("parcel ${id}")
      Error(WrongPrefix(c)) => IO.printLine("${c}: not a parcel code")
      Error(NotANumber(c))  => IO.printLine("${c}: broken number")
    end
  end
end
```

```output filename="OUTPUT"
parcel 42
PKG-x: broken number
BOX-1: not a parcel code
```

Look at the `catch` in the TypeScript version: `e` is `unknown`, and nothing in `parseTrackingCode`'s signature says that it throws, or what. In Kex the signature tells the whole story, and the caller's `match` must handle every error. When you just want to pass a failure on, `.try` unwraps an `Ok` and returns the `Error` from the current function, a bit like `await` unwraps a promise. The [Errors](../errors/) chapter shows `.try`, `trying` and `rescue`.

## 6. Put effects at the edge

TypeScript allows `console.log` anywhere. Here is a summary line for the `Delivery` type from step 3:

```typescript
function summaryOf(id: number, status: Delivery): string {
  return `parcel ${id}: ${statusText(status)}`;
}

function printSummary(id: number, status: Delivery): void {
  console.log(summaryOf(id, status));
}

printSummary(42, { kind: "sent", receipt: "R-42" });
```

Kex asks a function to say when it performs IO, by defining it with `foul` instead of `let`. `Delivery` and `statusText` are the ones from step 3:

```kex
let summaryOf(id: Integer, status: Delivery) -> String = "parcel ${id}: ${statusText(status)}"

foul printSummary(id: Integer, status: Delivery) -> Void = IO.printLine(summaryOf(id, status))

main do
  printSummary(42, Sent("R-42"))
end
```

```output filename="OUTPUT"
parcel 42: receipt R-42
```

`summaryOf` only builds a string, so it stays pure, and a pure function is not allowed to call `IO.printLine` at all (`cannot call foul function 'IO.printLine' from pure context`). `printSummary` does the printing and is marked `foul`. The TypeScript version is just as well structured, but nothing enforces it: the next refactoring can add a `fetch` call to `summaryOf`, and its signature won't change. (`IO.inspect`, a debugging aid, is the one printing function that pure code may call, and direct calls to Erlang through the `BEAM.` namespace aren't checked.) [Functions and blocks](../functions/) explains the rules.

> [!CAUTION]
> **A `=` body must start on the same line as the `=`.** Writing `foul printSummary(...) -> Void =` and continuing on the next line is a syntax error. Use `do ... end` when a body doesn't fit on one line, or move the `=` itself down, so that the next line starts with `= `.

## 7. Keep identifiers apart

Parcels and customers both have numeric identifiers. In TypeScript two aliases of `number` are the same type, so a project that wants them apart reaches for a branded type:

```typescript
type ParcelId = number & { readonly __brand: "ParcelId" };
type CustomerId = number & { readonly __brand: "CustomerId" };

function labelFor(parcelId: ParcelId, customerId: CustomerId): string {
  return `parcel ${parcelId} for customer ${customerId}`;
}

const parcelId = 42 as ParcelId;
const customerId = 7 as CustomerId;
console.log(labelFor(parcelId, customerId));
```

Kex has this built in, with [distinct types](../types/):

```kex
distinct type ParcelId = Integer
distinct type CustomerId = Integer

let labelFor(parcelId: ParcelId, customerId: CustomerId) -> String do
  "parcel ${parcelId} for customer ${customerId}"
end

main do
  let parcelId = 42.as(ParcelId)
  let customerId = 7.as(CustomerId)
  IO.printLine(labelFor(parcelId, customerId))
end
```

```output filename="OUTPUT"
parcel 42 for customer 7
```

Swapping the two arguments is now a compile error (`` `labelFor` expects argument 1 to be ParcelId, but got CustomerId ``), and so is passing an ordinary `Integer` binding. `.as(...)` makes the conversion explicit, just like the cast in TypeScript, but without the `__brand` trick that exists only to fool the structural checker.

## 8. Share behavior between parcel kinds

Letters and crates are different things, but both need a label. In TypeScript an interface names the shared function, and each class implements it:

```typescript
interface Labelled {
  label(): string;
}

class Letter implements Labelled {
  constructor(public id: number) {}
  label() { return `letter ${this.id}`; }
}

class Crate implements Labelled {
  constructor(public id: number, public kilos: number) {}
  label() { return `crate ${this.id}, ${this.kilos} kg`; }
}

const items: Labelled[] = [new Letter(1), new Crate(2, 40)];
items.forEach((item) => console.log(item.label()));
```

Kex has no classes. Records hold the data, and a [trait](../traits/) plays the part of the interface:

```kex
trait Labelled do
  label :> String
end

record Letter do
  id : Integer
end

record Crate do
  id : Integer
  kilos : Integer
end

make Letter, implement: Labelled do
  let label -> String = "letter ${@id}"
end

make Crate, implement: Labelled do
  let label -> String = "crate ${@id}, ${@kilos} kg"
end

main do
  let items : [Labelled] = [Letter { id: 1 }, Crate { id: 2, kilos: 40 }]
  items.each do |item|
    IO.printLine(item.label)
  end
end
```

```output filename="OUTPUT"
letter 1
crate 2, 40 kg
```

`label :> String` is the requirement: every `Labelled` type must have a `label` function returning a `String`. `make Letter, implement: Labelled` attaches the functions to the record and signs the contract, and the compiler checks that nothing is missing. Inside `make`, `@id` reads a field of the value the function was called on, a bit like `this.id`.

The difference is, again, nominal versus structural. In TypeScript any object with a `label()` function is `Labelled`, with or without `implements`. In Kex a type is `Labelled` only when a `make` block says so. A trait can also give default functions to every type that implements it, which is closer to an abstract class than to an interface. [Traits](../traits/) covers both.

## 9. Asynchronous work

Finally, calculating shipping costs in parallel. TypeScript reaches for promises:

```typescript
const shippingCost = async (weight: number): Promise<number> => weight * 3 + 5;

const costs = await Promise.all([1, 2, 10].map(shippingCost));
console.log(costs); // [ 8, 11, 35 ]
```

Kex runs on the BEAM, so instead of an event loop it has lightweight processes. A task runs a function in its own process and gives the result back:

```kex
let shippingCost(weight: Integer) -> Integer = weight * 3 + 5

main do
  let tasks = [1, 2, 10].map { |w| Task.start { shippingCost(w) } }
  let costs = tasks.map { |t| t.await(timeout: 5000).or(0) }
  IO.printLine(costs)
end
```

```output filename="OUTPUT"
[8, 11, 35]
```

Functions aren't marked `async`, and don't return promises: `shippingCost` is an ordinary function, and any function can be run in a task. The tasks really run in parallel on all CPU cores, not just interleaved on one thread. `await` returns a `Result`, since a task may fail or time out, which is why `.or(0)` is there. [Processes and tasks](../processes/) explains the model, and [Typed servers](../servers/) shows how to keep state in a process.

## Where TypeScript is stronger

To be fair about it:

- **Structural typing.** Being able to pass any object with the right shape, and to describe existing JavaScript APIs after the fact, is extremely practical.
- **The type-level language.** Mapped types, conditional types and template literal types can express things Kex's type system doesn't even try to.
- **Reach.** TypeScript compiles to JavaScript, which runs in every browser and on practically every serverless platform, and npm has a package for everything.
- **Gradual adoption.** You can add TypeScript to a JavaScript codebase one file at a time. Kex is all or nothing.

In exchange, Kex gives you immutable values, exhaustive matching, errors in signatures and effect tracking, all checked by the compiler by default.

Continue with [Types](../types/), [Optional](../types/optional/), [Errors](../errors/) or [Records](../records/).
