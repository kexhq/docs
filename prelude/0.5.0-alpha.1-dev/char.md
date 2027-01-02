---
package: prelude
version: "0.5.0-alpha.1-dev"
source: char.kex
title: Char
entities:
  - { kind: make, name: "Char" }
---

# Char

## type `Char`

Implements [`Comparable`](comparable.md#trait-comparable), [`Discrete`](range.md#trait-discrete).

A single Unicode character.

Character literals use single quotes (`'a'`), and `'a'` is a different type from the one-character string `"a"`. The predicates `digit?`, `alpha?`, `space?` and the rest classify a character; `codepoint` and `String.fromCodepoint` convert to and from Unicode values.

```kex
"hello world".chars.count(~alpha?)   # => 10
'a'.upperCase                        # => 'A'
'a'.string                           # => "a"
```

### `string`

```kex
string -> String
```

Returns this character as a one-character `String`.

`to(String)` also works but returns `String?`, like every `to` conversion; `string` cannot fail, so it returns the `String` directly.

**Returns**: the character as text

**Examples**

```kex
'a'.string                 # => "a"
'a'.to(String)             # => Just("a")
"hi".chars.map(&.string)   # => ["h", "i"]
```

### `upperCase`

```kex
upperCase -> Char
```

Returns the upper-case form of this character, still as a `Char`.

Characters with no upper-case form (digits, punctuation) are returned unchanged.

**Returns**: the upper-case character

**Examples**

```kex
'a'.upperCase   # => 'A'
'1'.upperCase   # => '1'
```

### `lowerCase`

```kex
lowerCase -> Char
```

Returns the lower-case form of this character, still as a `Char`.

Characters with no lower-case form are returned unchanged.

**Returns**: the lower-case character

**Examples**

```kex
'A'.lowerCase   # => 'a'
'!'.lowerCase   # => '!'
```

### `digit?`

```kex
digit? -> Bool
```

Returns `true` when the character is a decimal digit, `'0'` through `'9'`.

**Returns**: `true` for a decimal digit

**Examples**

```kex
'3'.digit?   # => true
'a'.digit?   # => false
```

_Validating that a field is all digits_

```kex
"12345".chars.all?(~digit?)   # => true
```

### `alpha?`

```kex
alpha? -> Bool
```

Returns `true` when the character is a Unicode letter.

**Returns**: `true` for a letter

**Examples**

```kex
'a'.alpha?   # => true
'1'.alpha?   # => false
' '.alpha?   # => false
```

_Keeping only letters_

```kex
"Hello, World!".filter(~alpha?)   # => "HelloWorld"
```

### `letter?`

```kex
letter? -> Bool
```

Returns `true` when the character is a Unicode letter. The same as `alpha?`.

**Returns**: `true` for a letter

**Examples**

```kex
'z'.letter?   # => true
'-'.letter?   # => false
```

### `upper?`

```kex
upper? -> Bool
```

Returns `true` when the character is upper case.

Characters without case, such as digits and punctuation, return `false`.

**Returns**: `true` for an upper-case letter

**Examples**

```kex
'A'.upper?   # => true
'a'.upper?   # => false
'1'.upper?   # => false
```

_Finding the first capital_

```kex
"camelCaseName".findIndex(~upper?)   # => Just(5)
```

### `lower?`

```kex
lower? -> Bool
```

Returns `true` when the character is lower case.

**Returns**: `true` for a lower-case letter

**Examples**

```kex
'a'.lower?   # => true
'A'.lower?   # => false
```

### `space?`

```kex
space? -> Bool
```

Returns `true` when the character is Unicode whitespace, such as a space, tab, newline or no-break space.

**Returns**: `true` for whitespace

**Examples**

```kex
' '.space?    # => true
'\t'.space?   # => true
'a'.space?    # => false
```

_Counting the spaces on a line_

```kex
"one two  three".chars.count(~space?)   # => 3
```

### `codepoint`

```kex
codepoint -> Integer
```

Returns the character's Unicode codepoint.

`String.fromCodepoint` is the inverse.

**Returns**: the codepoint

**Examples**

```kex
'A'.codepoint   # => 65
'é'.codepoint   # => 233
```

_Converting a digit character to its value_

```kex
'7'.codepoint - '0'.codepoint   # => 7
```

### `in?`

```kex
in?(range: Range<Char>) -> Bool
```

Returns `true` when the character falls inside `range`, endpoints included.

**Parameters**

  - `range` — the inclusive character range

**Returns**: `true` when the character is in range

**Examples**

```kex
'b'.in?('a'..'z')   # => true
'B'.in?('a'..'z')   # => false
```

_A hexadecimal-digit test_

```kex
let hex?(c: Char) -> Bool = c.digit? || c.lowerCase.in?('a'..'f')
```

### From [`Comparable`](comparable.md#trait-comparable)

  - [`max`](comparable.md#comparable-max) — Returns the larger of this value and `other`, or this value when they are equal.
  - [`min`](comparable.md#comparable-min) — Returns the smaller of this value and `other`, or this value when they are equal.
  - [`clamp`](comparable.md#comparable-clamp) — Returns this value limited to `low`..`high`: `low` when it is below, `high` when it is above, and the value itself otherwise.
  - [`<`](comparable.md#comparable-op-lt) — Returns `true` when this value orders before `other`.
  - [`==`](comparable.md#comparable-op-eq-eq) — Returns `true` when this value compares `Equal` to `other`.
  - [`>`](comparable.md#comparable-op-gt) — Returns `true` when this value orders after `other`.
  - [`<=`](comparable.md#comparable-op-lt-eq) — Returns `true` when this value orders before `other` or equal to it.
  - [`>=`](comparable.md#comparable-op-gt-eq) — Returns `true` when this value orders after `other` or equal to it.

### Defined in other modules

  - [Comparable](comparable.md#make-char): [`compare`](comparable.md#char-compare)
