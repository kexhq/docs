---
package: prelude
version: "0.5.0-alpha.1-dev"
source: errorable.kex
title: Errorable
entities:
  - { kind: module, name: "Errorable" }
---

# Errorable

## module `Errorable`

`Errorable`: the trait for error values that carry a message.

An error type implements it by supplying `message`. A handler that only needs to show or log the error can then take any `Errorable`.

It is not in the prelude: bring it in with `using Errorable` to name the trait, as a parameter type or in a `make`. Every standard-library error type implements it: the prelude's `NumberParseError<T>`, `ReadError`, `WriteError`, `MessageError`, `Crash` and `Format.PatternError` here, and the others (`Time.TimeError`, `FS.FileError`, `JSON.JSONError`, `Net.NetError`, ...) beside their declarations. Their `message` answers without the `using`. `.try` and `rescue` do not need it; they pass any error along.

```kex
using Errorable

foul report(e: Errorable) -> Void do
  IO.printError("error: ${e.message}")
end
```



## trait `Errorable`

The trait for error values that carry a message, for a person to read.

Implemented by [`NumberParseError.NumberParseError<T>`](#make-numberparseerror-numberparseerror), [`ReadError`](#make-readerror), [`WriteError`](#make-writeerror), [`MessageError.MessageError`](#make-messageerror-messageerror), [`Crash`](#make-crash), [`Format.PatternError`](#make-format-patternerror), [`EvaluationError`](evaluator.md#make-evaluationerror), [`FileError`](fs.md#make-fileerror), [`JSONError`](json.md#make-jsonerror), [`NetError`](net.md#make-neterror), [`OptionParseError`](option_parser.md#make-optionparseerror), [`ParseError`](parsing.md#make-parseerror), [`RegexError`](regex.md#make-regexerror), [`TemplateError`](template.md#make-templateerror), [`TimeError`](time.md#make-timeerror), [`URIError`](uri.md#make-urierror), [`ParseError`](kex/ast.md#make-parseerror), [`UnitError`](units/dynamic.md#make-uniterror).

### Required functions

#### `message`

```kex
message -> String
```

Returns a description of what went wrong, written for a person to read.

To decide what to do about an error, match on its type or fields; the wording of the message may change.

**Returns**: the failure message

**Examples**

```kex
IO.printError("error: ${e.message}")
```



## extends `NumberParseError.NumberParseError<T>`

More functions for [`NumberParseError.NumberParseError`](number.md#), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).

The prelude's error types. Each one's `message` is declared beside the type, so it answers without this module; these blocks say that it is the `Errorable` message.



## extends `ReadError`

More functions for [`ReadError`](file_handle.md#type-readerror), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).



## extends `WriteError`

More functions for [`WriteError`](file_handle.md#type-writeerror), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).



## extends `MessageError.MessageError`

More functions for [`MessageError.MessageError`](process.md#), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).



## extends `Crash`

More functions for [`Crash`](process.md#record-crash), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).



## extends `Format.PatternError`

More functions for [`Format.PatternError`](format.md#), added by this module.

Implements [`Errorable`](#trait-errorable-errorable).

### `message` (from Errorable)

```kex
message -> String
```

Returns the error's `message` field, the text for a person to read.

**Returns**: the message
