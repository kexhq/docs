---
id: "413bae5535e0dd6a04a0a01d7c860b869308f7c28bcbce2861fdd498d0c91580"
title: "Either"
description: "Hold one of two differently typed values with `Either`, and write it shorter with `or`."
path: "/guide/0.4.0-rc.5/types/either/"
draft: false
template: "page"
---
`Either` is a type which can wrap two differently typed values.

## Shape

Within the prelude, `Either` is defined like this:

```kex
# In the prelude:
type Either<L, R> = Left(L) | Right(R)
```

Instead of `Just`, an `Either` value is wrapped via either the `Left` or the `Right` constructor. These wrap the value exactly the same as `Just` does and just like in `Optional` (since this is also a sum type) only one can be used at the same time.

## Usage

To use it, just wrap the values in either the `Left` or `Right` constructor:

```kex
record Account do
  old? : Bool
  oldId : Integer
  id : String
end

let oldOrNewId(account: Account) -> Either<Integer, String> do
  if account.old?
    return Left(account.oldId)
  end

  return Right("id-${account.id}")
end
```

`Account` is a [record](../../records/), a type with named fields. Records get their own chapter later.

Then other functions can pattern match on them:

```kex
doOperation : Either<Integer, String> -> Void
foul doOperation(Left(oldId))  = IO.printLine("Migrating old account ${oldId}")
foul doOperation(Right(newId)) = IO.printLine("Updating account ${newId}")

main do
  doOperation(oldOrNewId(Account { old?: true, oldId: 42, id: "a12b" }))
  doOperation(oldOrNewId(Account { old?: false, oldId: 42, id: "a12b" }))
end
```

```output filename="OUTPUT"
Migrating old account 42
Updating account id-a12b
```

There is syntactic sugar for `Either` which simplifies working with them, through `or` between the types:

```kex check="skip"
oldOrNewId : Account -> Integer or String # same as above

doOperation : Integer or String -> Void
```

`Integer or String` is exactly the same type as `Either<Integer, String>`, so the two spellings can be mixed freely.

> [!TIP]
> Technically `Either` could be used as a result type and some languages do use it. However, Kex comes with `Result`, which is much better suited for this purpose.

Continue with [Pattern matching](../../patterns/).
