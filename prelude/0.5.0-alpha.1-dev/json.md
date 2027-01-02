---
package: prelude
version: "0.5.0-alpha.1-dev"
source: json.kex
title: JSON
entities:
  - { kind: module, name: "JSON" }
---

# JSON

## module `JSON`

### `parse`

```kex
parse(text: String) -> Result<Value, JSONError>
parse(text: String, options: {Atom: Bool}) -> Result<Value, JSONError>
```

Parses a strict JSON document.

The text must be one JSON value; anything after it is a `TrailingInput` error. Objects come back as maps with string keys, arrays as lists, and `null` as `Null`.

**Parameters**

  - `text` — the JSON document

**Returns**: the parsed value, or why it failed

**Examples**

```kex
JSON.parse("{\"a\": 1, \"b\": [true, null, 2.5]}")
# => Ok({ "a": 1, "b": [true, Null, 2.5] })
JSON.parse("[1, 2")   # => Error(UnexpectedEnd(5))
```

_Reading a config file_

```kex
match JSON.parse(FS.File.read("config.json").or("")) do
  Ok(config) => IO.printLine(config)
  Error(e)   => IO.printError("config.json is not valid JSON: ${e}")
end
```

### `fields`

```kex
fields(value: Value) -> {String: Value}?
```

Returns the fields of a parsed object, or `None` for any other value.

Use this to read a parsed `Value` as an object, and to tell an object from something else.

**Parameters**

  - `value` — a parsed value

**Returns**: its fields, or `None` when it is no object

**Examples**

```kex
JSON.fields(JSON.parse("{\"a\": 1}").or({}))   # => Just({ "a": 1 })
JSON.fields(JSON.parse("[1]").or({}))          # => None
```

_Reading a field of a value that may not be an object_

```kex
let name = JSON.fields(value).into { |object| object["name"] }
```

### `items`

```kex
items(value: Value) -> [Value]?
```

Returns the elements of a parsed array, or `None` for any other value.

**Parameters**

  - `value` — a parsed value

**Returns**: its elements, or `None` when it is no array

**Examples**

```kex
JSON.items(JSON.parse("[1, 2]").or([]))   # => Just([1, 2])
JSON.items(JSON.parse("{}").or([]))       # => None
```

### `stringify`

```kex
stringify(value: Any) -> String
```

Renders a Kex value as strict JSON text.

Maps become objects, lists arrays, `JSON.Null` and `None` `null`, and strings are escaped. Atom keys become strings, so `{ name: "Ada" }` becomes `{"name":"Ada"}`. Object keys come out in the map's key order.

Records become objects with their fields in declaration order, tuples become arrays, and atoms, characters and constructors without a payload (`Monday`) become strings. `Just(x)` renders as `x`. Any other constructor with a payload, such as `Ok(1)`, renders as `null`, as does anything else with no JSON form, so `stringify` never fails.

**Parameters**

  - `value` — the value to render

**Returns**: the JSON text

**Examples**

```kex
JSON.stringify({ name: "Ada", n: 1, ok: true })
# => "{\"n\":1,\"name\":\"Ada\",\"ok\":true}"
JSON.stringify([1, 2, 3])
# => "[1,2,3]"
```

_Writing a JSON file_

```kex
FS.File.write("out.json", JSON.stringify(report))
```

_A round trip_

```kex
JSON.parse(JSON.stringify({ "a": 1 }))   # => Ok({ "a": 1 })
```

## type `JSONError`

Why a document could not be parsed. Every variant except `UnknownOption` carries the character position where the parser stopped.

```kex
JSON.parse("[1, 2")    # => Error(UnexpectedEnd(5))
JSON.parse("// c\n1")  # => Error(UnexpectedCharacter("/", 0))
```

**Variants**

  - `UnexpectedCharacter(String, Integer)`
  - `UnexpectedEnd(Integer)`
  - `InvalidLiteral(String, Integer)`
  - `InvalidNumber(String, Integer)`
  - `InvalidEscape(String, Integer)`
  - `InvalidUnicodeEscape(String, Integer)`
  - `UnterminatedComment(Integer)`
  - `TrailingInput(Integer)`
  - `UnknownOption(Atom)`

Implements [`Errorable`](errorable.md#trait-errorable-errorable).

### Functions

#### `message` (from Errorable)

```kex
message -> String
```

Returns the failure as a sentence for a person to read.

**Returns**: the message

**Examples**

```kex
JSON.parse("[1, 2").mapError(~message)   # => Error("unexpected end of input at 5")
```

## type `Null`

JSON's `null`: a value of its own, not `None`, so that a document's `null` and a field it lacks are told apart, and a parsed value is never confused with an optional.

```kex
JSON.parse("null")              # => Ok(Null)
JSON.parse("[1, null]")         # => Ok([1, Null])
JSON.stringify([1, JSON.Null])  # => "[1,null]"
```

**Variants**

  - `Null`



## type `Value`

A parsed JSON value: a string, a number (an `Integer` or a `Float`, as written), a `Bool`, `Null`, an array of values or an object of them with string keys. A `match` with a type pattern per case reads one.

```kex
let describe(value: JSON.Value) -> String = match value do
  text: String => "text"
  number: Integer => "integer"
  number: Float => "float"
  flag: Bool => "bool"
  JSON.Null => "null"
  items: [JSON.Value] => "array"
  fields: {String: JSON.Value} => "object"
end
```

**Variants**

  - `String`
  - `Integer`
  - `Float`
  - `Bool`
  - `Null`


