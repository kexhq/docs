---
id: "guide-0-4-0-rc-7-strings"
title: "Strings and binary data"
description: "Inspect, cut, clean, split, format and match text, and keep bytes apart from it."
path: "/guide/0.4.0-rc.7/strings/"
draft: false
template: "page"
---
The [Values chapter](../values/) showed how to write strings: double quotes, interpolation with `${}`, and backtick strings. This chapter is about what you do with text once you have it. Most programs spend a surprising amount of time cleaning up, cutting apart and gluing together text, so the standard library ships with plenty of tools for it.

Throughout the chapter we will help a small coffee roaster with a webshop. Orders arrive as plain text, and halfway through we will turn them into a nicely formatted receipt; the later sections add patterns, templates and raw bytes.

## Characters, bytes and graphemes

A `String` holds [Unicode](https://en.wikipedia.org/wiki/Unicode) text, stored as [UTF-8](https://en.wikipedia.org/wiki/UTF-8). That means a single character can take more than one byte. Kex counts characters, not bytes, unless you specifically ask for bytes:

```kex filename="count.kex"
main do
  let coffee = "kávé"

  IO.printLine(coffee.count)     # characters
  IO.printLine(coffee.byteSize)  # bytes
  IO.printLine(coffee.chars)
  IO.printLine(coffee.bytes)
  IO.printLine("コーヒー".count)
  IO.printLine("コーヒー".byteSize)
end
```

```output filename="OUTPUT"
4
6
['k', 'á', 'v', 'é']
[107, 195, 161, 118, 195, 169]
4
12
```

`kávé`, Hungarian for coffee, has four characters, but `á` and `é` need two bytes each in UTF-8 (`195, 161` and `195, 169`), so the string takes six bytes. The Japanese `コーヒー` has four characters too, at three bytes each. `count` (and its alias `length`) always counts characters. You only need `byteSize` when something outside your program measures in bytes, like a network protocol or a database column.

What a person sees as one character might still be several Unicode characters, though. Flags and accented letters can be built from multiple [code points](https://en.wikipedia.org/wiki/Code_point):

```kex filename="graphemes.kex"
main do
  let flag = "🇧🇷"          # two "regional indicator" characters
  let accent = "e\u{301}"   # an "e" followed by a combining accent

  IO.printLine(flag.count)
  IO.printLine(flag.graphemeCount)
  IO.printLine(accent)
  IO.printLine(accent.count)
  IO.printLine(accent.graphemeCount)
end
```

```output filename="OUTPUT"
2
1
é
2
1
```

`graphemeCount` counts [grapheme clusters](https://en.wikipedia.org/wiki/Grapheme), the user-perceived characters. The `\u{...}` escape writes a character by its code point in hexadecimal.

> [!TIP]
> **Use `graphemeCount` when the number is shown to a human.** A "maximum 20 characters" limit on a nickname should count what the user sees, so a flag emoji counts as one. Use `count` for everything else.

## Looking inside a string

The simplest questions about text are yes-or-no questions. As usual in Kex, functions that return a `Bool` end with `?`:

```kex filename="order.kex"
main do
  let order = "3 bags of café, 12 bags of tea"

  IO.printLine(order.contains?("café"))
  IO.printLine(order.startsWith?("3"))
  IO.printLine(order.endsWith?("cake"))
  IO.printLine(order.occurrences("bags"))
  IO.printLine("   ".blank?)
end
```

```output filename="OUTPUT"
true
true
false
2
true
```

`occurrences` counts how often a piece of text appears. `empty?` tells whether a string has no characters at all, while `blank?` is also `true` for a string of only whitespace, like `"   "`. `present?` is the opposite of `blank?`.

Finding where something is might fail, since the thing might not be there at all. So `indexOf` returns an [`Optional`](../types/optional/), just like reading a single character with `first`, `last` or `get`:

```kex filename="order.kex"
main do
  let order = "3 bags of café, 12 bags of tea"

  IO.inspect(order.indexOf("bags"))
  IO.inspect(order.indexOf("cake"))
  IO.inspect(order.first)
  IO.inspect(order.get(-1))    # negative indexes count from the end
  IO.inspect(order.get(100))
  IO.inspect(order.get(100, '?'))
end
```

```output filename="OUTPUT"
Just(2) : Optional<Integer>
None : Optional
Just('3') : Optional<Char>
Just('a') : Optional<Char>
None : Optional
'?' : Char
```

The two-argument `get` takes a default for when the index is out of range, so it returns a plain `Char`.

Forgetting that a character is optional is one of the most common mistakes. This example won't compile:

```kex filename="capital.kex"
main do
  let name = "ada"
  IO.printLine(name.first.upperCase) # ERROR: `upperCase` expects argument 1 to be Char, but got Char?
end
```

`first` returns a `Char?`, since an empty string has no first character, and `upperCase` only works on a `Char` that is surely there. Either `map` over the optional and give a fallback, or reach for `capitalize`, which is shown below:

```kex filename="capital.kex"
main do
  let name = "ada"
  IO.printLine(name.first.map(&.upperCase).or('?'))
end
```

```output filename="OUTPUT"
A
```

## Cutting strings apart

`take` keeps the first `n` characters, while `drop` removes them. `slice` takes a start and a length, and indexing with a range works too:

```kex filename="cut.kex"
main do
  let order = "3 bags of café, 12 bags of tea"

  IO.printLine(order.take(6))
  IO.printLine(order.drop(10))
  IO.printLine(order.slice(10, 4))
  IO.printLine(order[10..13])       # both ends included
  IO.printLine(order.slice(-3, 3))  # the last three characters
  IO.printLine(order.rest)          # everything but the first character
end
```

```output filename="OUTPUT"
3 bags
café, 12 bags of tea
café
café
tea
 bags of café, 12 bags of tea
```

All of these count characters, so `é` never gets cut in half. None of them fail either: taking 100 characters of a short string just returns the whole string.

Strings also work with the same [higher-order functions](../functions/#higher-order-functions) as lists. They call the block with one `Char` at a time:

```kex filename="chars.kex"
main do
  let order = "3 bags of café, 12 bags of tea"

  IO.printLine(order.takeWhile(&.digit?))  # leading digits
  IO.printLine(order.filter(&.digit?))     # every digit
  IO.printLine(order.reject(&.space?))     # everything but whitespace
  IO.printLine("café".mapChars(&.upperCase))
  IO.printLine("café".map(&.upperCase))
end
```

```output filename="OUTPUT"
3
312
3bagsofcafé,12bagsoftea
CAFÉ
['C', 'A', 'F', 'É']
```

Notice the difference between the last two lines. `mapChars` puts the characters back into a `String`, while the general `map` builds a `[Char]` list, the same way it does for any collection. Use `mapChars` when you want text back.

The `Char` predicates used above are `digit?`, `letter?`, `alpha?`, `upper?`, `lower?` and `space?`. `c.in?('a'..'z')` checks a [range](../overview/compound-types/#ranges).

## Cleaning up text

Text typed by people (or exported by spreadsheets) is rarely tidy. Extra spaces and random capitalization are the usual suspects:

```kex filename="clean.kex"
main do
  let raw = "   éthiopie YIRGACHEFFE café   "

  IO.printLine("[${raw.trim}]")
  IO.printLine("[${raw.trimStart}]")
  IO.printLine("[${raw.trimEnd}]")

  let name = raw.trim
  IO.printLine(name.upperCase)
  IO.printLine(name.lowerCase)
  IO.printLine(name.capitalize)
end
```

```output filename="OUTPUT"
[éthiopie YIRGACHEFFE café]
[éthiopie YIRGACHEFFE café   ]
[   éthiopie YIRGACHEFFE café]
ÉTHIOPIE YIRGACHEFFE CAFÉ
éthiopie yirgacheffe café
Éthiopie yirgacheffe café
```

The square brackets only make the spaces visible. Case conversion understands accented letters, so `é` becomes `É`, not something broken. `capitalize` upper-cases the first character and lower-cases all the others.

`removePrefix` and `removeSuffix` cut something off only when it is there, so you don't have to check first. `enclose` and `repeat` go the other way and add text:

```kex filename="affix.kex"
main do
  IO.printLine("v1.2.3".removePrefix("v"))
  IO.printLine("report.txt".removeSuffix(".txt"))
  IO.printLine("report.txt".removeSuffix(".csv"))  # unchanged
  IO.printLine("café".enclose("*"))
  IO.printLine("café".enclose("(", ")"))
  IO.printLine("ab".repeat(3))
end
```

```output filename="OUTPUT"
1.2.3
report
report.txt
*café*
(café)
ababab
```

When you generate code, configuration or URLs you often have to convert names between conventions:

| Function | `"order count".x` | `"HTTPServer".x` |
| --- | --- | --- |
| `snakeCase` | `order_count` | `http_server` |
| `kebabCase` | `order-count` | `http-server` |
| `camelCase` | `orderCount` | `httpServer` |
| `pascalCase` | `OrderCount` | `HttpServer` |

They split words at spaces, `_`, `-` and changes of case, so they also convert from one convention to another (`"orderCount".snakeCase` is `order_count`).

## Splitting and joining

Now we can start working on the shop's orders. Each order line holds a product, an amount and a unit price, separated by commas. `split` cuts a string at every separator and `lines` cuts it into lines:

```kex filename="split.kex"
main do
  let orders = "Ethiopia Guji,2,4900\nKenya Nyeri,1,5500\r\nBrasil Cerrado,3,3900"

  IO.printLine(orders.lines)
  IO.printLine(orders.lines.count)
  IO.printLine(orders.lines.map { |line| line.split(",") })
end
```

```output filename="OUTPUT"
["Ethiopia Guji,2,4900", "Kenya Nyeri,1,5500", "Brasil Cerrado,3,3900"]
3
[["Ethiopia Guji", "2", "4900"], ["Kenya Nyeri", "1", "5500"], ["Brasil Cerrado", "3", "3900"]]
```

The second line ended with `\r\n` ([Windows-style](https://en.wikipedia.org/wiki/Newline#Representation)), but `lines` removes the `\r` for you, so files from any operating system split the same way.

`split` keeps empty pieces, since an empty field in a CSV file is still a field: `"a,,b".split(",")` is `["a", "", "b"]`. Without a separator, `split` cuts at runs of whitespace and drops the empty pieces, so `"  a  b ".split` is `["a", "b"]`. `split("")` cuts the string into one-character strings.

`join` is the opposite of `split`. It glues a list together, optionally with a separator between the pieces:

```kex filename="join.kex"
main do
  let origins = ["ethiopia", "kenya", "brasil"]

  IO.printLine(origins.join(", "))
  IO.printLine(origins.join)
  IO.printLine(['h', 'i'].join)
end
```

```output filename="OUTPUT"
ethiopia, kenya, brasil
ethiopiakenyabrasil
hi
```

## Replacing

`replace` replaces every occurrence of a text, while `replaceFirst` only replaces the first one. Both are literal: no characters have special meaning in them.

```kex filename="replace.kex"
main do
  IO.printLine("2 bags of decaf".replace("decaf", "espresso"))
  IO.printLine("a-b-c".replace("-", "+"))
  IO.printLine("a-b-c".replaceFirst("-", "+"))
end
```

```output filename="OUTPUT"
2 bags of espresso
a+b+c
a+b-c
```

`substitute` does several replacements at once from a map, which works as a tiny template system:

```kex filename="substitute.kex"
main do
  let message = "Dear NAME, your order ORDER has shipped."
  IO.printLine(message.substitute({ "NAME": "Ada", "ORDER": "#1042" }))
end
```

```output filename="OUTPUT"
Dear Ada, your order #1042 has shipped.
```

For anything bigger than this, use a real [template](#templates).

## Converting to and from text

The `+` operator only joins strings with strings. Kex won't silently turn a number into text, so this example won't compile:

```kex filename="plus.kex"
main do
  IO.printLine("Bags: " + 5)  # ERROR: cannot add String and Integer
end
```

Interpolation is almost always the nicer fix, since it turns any value into text. When you need the string itself, `to(String)` converts a value:

```kex filename="convert.kex"
main do
  IO.printLine("Bags: ${5}")
  IO.printLine("Bags: " + 5.to(String).or(""))

  IO.inspect("42".to(Integer))
  IO.inspect("4x2".to(Integer))
  IO.inspect(Integer.parse("4x2"))
end
```

```output filename="OUTPUT"
Bags: 5
Bags: 5
Just(42) : Optional<Integer>
None : Optional
Error(Trailing(4, "x2")) : Result<?, NumberParseError>
```

Conversions with `to` return an `Optional`, because they can fail. `Integer.parse` returns a [`Result`](../types/result/) instead, so on a failure it can also tell you where and why the input went wrong. The `?` in its inspected type stands for the success type, which an `Error` doesn't carry.

Now we can turn an order line into real values. The function returns `None` when a line is malformed, and `.try` makes the whole function give up as soon as one step fails:

```kex filename="parse_order.kex"
parseOrder : String -> (String, Integer, Integer)?
let parseOrder(line) do
  let fields = line.split(",").map(&.trim)
  let product = fields.at(0).try
  let amount = fields.at(1).try.to(Integer).try
  let price = fields.at(2).try.to(Integer).try

  Just((product, amount, price))
end

main do
  IO.inspect(parseOrder("Ethiopia Guji, 2, 4900"))
  IO.inspect(parseOrder("Kenya Nyeri, lots, 5500"))
end
```

```output filename="OUTPUT"
Just(("Ethiopia Guji", 2, 4900)) : Optional<Tuple>
None : Optional
```

`IO.inspect` shortens the tuple's type to `Tuple`.

## Formatting output

Receipts and reports are usually laid out in columns. The padding functions fill a string up to a given width:

```kex filename="pad.kex"
main do
  IO.printLine("café".padLeft(10) + "|")
  IO.printLine("café".padRight(10) + "|")
  IO.printLine("café".center(12, "*"))
  IO.printLine("42".padLeft(6, "0"))
  IO.printLine("too long for this".padLeft(4))  # never cut
end
```

```output filename="OUTPUT"
      café|
café      |
****café****
000042
too long for this
```

Since widths are counted in characters, `café` lines up with plain ASCII words.

For numbers, `Number.format` builds a format from a digit pattern: `0` is a digit that is always written, `#` is one that is only written when needed, `,` separates groups of thousands, and `.` starts the decimals:

```kex filename="number_format.kex"
main do
  let average = 4500 / 7.0

  IO.printLine(average)
  IO.printLine(average.to(String, Number.format`#.00`))
  IO.printLine(2.0.to(String, Number.format`#.##`))
  IO.printLine(7.to(String, Number.format`000`))
  IO.printLine(1234567.to(String, Number.format`#,##0`))
end
```

```output filename="OUTPUT"
642.8571428571429
642.86
2
007
1,234,567
```

`` Number.format`...` `` is a [tagged literal](#tagged-literals), so the pattern is checked while the program compiles. This won't compile, because a required decimal can't follow an optional one:

```kex filename="bad_format.kex"
main do
  IO.printLine(1234.5.to(String, Number.format`#.#0`))
  # ERROR: a required decimal cannot follow an optional one; write `.0#`
end
```

### Printing the receipt

Putting everything together, we can print the shop's receipt. Somebody also ordered "lots" of tea, which `parseOrder` can't read, so that line is skipped:

```kex filename="receipt.kex"
parseOrder : String -> (String, Integer, Integer)?
let parseOrder(line) do
  let fields = line.split(",").map(&.trim)
  let product = fields.at(0).try
  let amount = fields.at(1).try.to(Integer).try
  let price = fields.at(2).try.to(Integer).try

  Just((product, amount, price))
end

lineTotal : (String, Integer, Integer) -> Integer
let lineTotal((_, amount, price)) = amount * price

receiptLine : (String, Integer, Integer) -> String
let receiptLine(order) do
  let (product, amount, _) = order
  let left = "${amount} x ${product}".padRight(22, ".")
  let right = "${lineTotal(order)} JPY".padLeft(11, ".")
  left + right
end

main do
  let orders = "Ethiopia Guji, 2, 4900\nKenya Nyeri, 1, 5500\nMatcha, lots, 2900\nBrasil Cerrado, 3, 3900"
  let parsed = orders.lines.map(~parseOrder)
  let total = parsed.map { |o| o.map(~lineTotal).or(0) }.sum

  IO.printLine("RECEIPT".padLeft(20))
  parsed.each do |order|
    if let Just(o) = order
      IO.printLine(receiptLine(o))
    end
  end
  IO.printLine("-".repeat(33))
  IO.printLine("Total:" + "${total} JPY".padLeft(27))
end
```

```output filename="OUTPUT"
             RECEIPT
2 x Ethiopia Guji........9800 JPY
1 x Kenya Nyeri..........5500 JPY
3 x Brasil Cerrado......11700 JPY
---------------------------------
Total:                  27000 JPY
```

`parsed` is a list of optionals: one `Just` for every line we could read and a `None` for the tea. `if let` prints only the readable ones, while `o.map(~lineTotal).or(0)` counts the unreadable line as zero.

## Regular expressions

Literal `split` and `replace` only get you so far. When you need to describe the *shape* of text, like "some digits followed by a word", you need [regular expressions](https://en.wikipedia.org/wiki/Regular_expression).

Regular expressions live in the `Regex` module, outside the prelude. You can always call a `Regex` function by its full name, like `Regex.splitLimit`, but the `regex` tag and string functions like `matches?` only work after `using Regex`, and forgetting it is an easy mistake. This example won't compile:

```kex filename="no_using.kex"
main do
  IO.printLine("42".matches?(regex`\d+`))
  # ERROR: undefined tag: `regex`
  # ERROR: undefined function `matches?` for `String`
end
```

With `using Regex` at the top of the file everything works:

```kex filename="find_numbers.kex"
using Regex

main do
  let order = "3 bags of café, 12 bags of tea"
  let number = regex`\d+`

  IO.printLine(order.matches?(number))
  IO.printLine("no numbers here".matches?(number))
  IO.printLine(order.scan(number).map { |m| m.get(0, "") })
end
```

```output filename="OUTPUT"
true
false
["3", "12"]
```

`` regex`\d+` `` creates a `Regex` from a backtick string. Since backtick strings are raw, you can write `\d` instead of `"\\d"`. `matches?` checks whether the pattern occurs anywhere in the text, and `scan` returns every match from left to right.

The patterns use the [PCRE](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions) syntax, the same one Ruby, PHP and most other languages use. Matching is not anchored, so use `^` and `$` when the whole string has to match.

### Captures

Each match is a `Match` value. Group `0` is the whole match, `1`, `2` and so on are the parenthesized groups, and `(?<name>...)` creates a named group you can read with an atom:

```kex filename="captures.kex"
using Regex

main do
  let order = "3 bags of café, 12 bags of tea"
  let item = regex`(?<amount>\d+) bags of (?<product>\w+)`

  if let Just(m) = order.matches(item)
    IO.printLine(m.get(0, ""))
    IO.printLine(m.get(1, ""))
    IO.printLine(m.get(:product, ""))
  end

  order.scan(item).each do |m|
    IO.printLine("${m.get(:product, "")}: ${m.get(:amount, "")}")
  end
end
```

```output filename="OUTPUT"
3 bags of café
3
café
café: 3
tea: 12
```

`matches` (without the `?`) returns the first match as a `Match?`, so it has to be unwrapped. `get` with a default returns a plain `String`; without one it returns a `String?`, because a group might not take part in a match at all. Also notice that `\w` matched `é`: patterns understand Unicode.

### Replacing and splitting with patterns

`replace` and `split` also accept a `Regex`. The replacement can be a fixed string, or a block that receives each `Match` and computes its replacement:

```kex filename="regex_replace.kex"
using Regex

main do
  let order = "3 bags of café, 12 bags of tea"
  let number = regex`\d+`

  IO.printLine(order.replace(number, "N"))
  IO.printLine(order.replaceFirst(number, "N"))
  IO.printLine(order.replace(number) { |m| "${Integer.parse(m.get(0, "")).or(0) * 2}" })

  IO.printLine("a, b ,c".split(regex`\s*,\s*`))
  IO.printLine(Regex.splitLimit("a,b,c", regex`,`, 2))
end
```

```output filename="OUTPUT"
N bags of café, N bags of tea
N bags of café, 12 bags of tea
6 bags of café, 24 bags of tea
["a", "b", "c"]
["a", "b,c"]
```

The third line doubles every amount. `splitLimit` caps how many pieces you get; the rest stays in the last one.

> [!NOTE]
> A string replacement is inserted as it is. Unlike in Ruby or JavaScript, `$1` or `\1` have no special meaning in it. Use the block form to reuse captured groups.

### Checked patterns

Since the pattern of `` regex`...` `` is known while compiling, the compiler checks it. A broken pattern won't compile:

```kex filename="broken_regex.kex"
using Regex

main do
  let broken = regex`(\d+`  # ERROR: missing closing parenthesis
end
```

Sometimes the pattern only arrives while the program runs, say from a configuration file. The function form `regex(...)` compiles a normal string and returns a `Result`, so you have to handle a bad pattern:

```kex filename="runtime_regex.kex"
using Regex

describePattern : String -> String
let describePattern(pattern) do
  match regex(pattern) do
    Ok(r)    => "compiled: ${r.source}"
    Error(e) => "bad pattern at ${e.position}: ${e.message}"
  end
end

main do
  IO.printLine(describePattern("\\d+"))
  IO.printLine(describePattern("(\\d+"))
end
```

```output filename="OUTPUT"
compiled: \d+
bad pattern at 4: missing closing parenthesis
```

Here the patterns are ordinary double-quoted strings, so the backslash has to be escaped as `\\`.

### Interpolating into patterns

Building a pattern out of user input is dangerous: a `.` or `+` in the input would suddenly mean something. With `` regex$`...` `` interpolated values are always escaped, so they only ever match themselves:

```kex filename="regex_interpolate.kex"
using Regex

main do
  let input = "1+1"

  IO.printLine("1+1=2".matches?(regex$`^${input}=`))
  IO.printLine("11=2".matches?(regex$`^${input}=`))
  IO.printLine(Regex.quote(input))
end
```

```output filename="OUTPUT"
true
false
1\+1
```

Without escaping, `1+1` would mean "one or more `1`s followed by a `1`" and would match `11=2` as well. `Regex.quote` does the same escaping when you need the escaped text itself.

> [!CAUTION]
> Only the raw `` regex`...` `` form is checked while compiling. An interpolated `` regex$`...` `` is built while the program runs, and a broken one stops the program with a runtime error, so test those patterns.

## Tagged literals

`` regex`...` `` and `` Number.format`...` `` are both tagged literals. There is nothing magical about them: a lowercase name written directly before a backtick string calls the function with that name. You can write your own.

The tag function receives the literal's text pieces and the interpolated values as two lists. The second one stays empty unless the literal starts with `$`, which we'll get to below:

```kex filename="shout.kex"
shout : [String] -> [Any] -> String
let shout(parts, values) = parts.first.or("").upperCase + "!"

main do
  IO.printLine(shout`sale`)
end
```

```output filename="OUTPUT"
SALE!
```

The name and the backtick must touch: `` shout `sale` `` with a space is a syntax error, since the compiler takes the string for an argument without its parentheses.

Define a pure function named `validate` plus the tag's capitalized name (`validateShout` for `shout`), and the compiler runs it on every such literal while compiling. It returns a list of issues, and a fatal issue stops the build:

```kex filename="shout_checked.kex"
shout : [String] -> [Any] -> String
let shout(parts, values) = parts.first.or("").upperCase + "!"

let validateShout(source: String) -> [TaggedValidation.Issue] do
  return [TaggedValidation.fatal("there is nothing to shout")] if source.blank?
  []
end

main do
  IO.printLine(shout`  `)  # ERROR: there is nothing to shout
end
```

This is how `regex` reports broken patterns and how `Number.format` refused `#.#0` earlier. `TaggedValidation.warn` reports a problem without stopping the build.

With a `$` in front of the backtick, the tag also receives the interpolated values, in their original types. The tag decides what to do with them: escape them, bind them as SQL parameters, or reject them. This one upper-cases only the inserted values:

```kex filename="loud.kex"
loud : [String] -> [Any] -> String
let loud(parts, values) do
  var out = ""
  parts.eachIndexed do |part, i|
    out = out + part
    if let Just(v) = values.at(i)
      out = out + v.to(String).or("").upperCase
    end
  end
  out
end

main do
  let product = "café"
  let n = 3
  IO.printLine(loud$`${n} bags of ${product}, please`)
end
```

```output filename="OUTPUT"
3 bags of CAFÉ, please
```

`parts` holds one more piece than `values`: the text before, between and after the holes.

## Templates

The receipt we built with `padLeft` works, but an e-mail to the customer deserves its own file. Interpolated strings are great for a line or two; for a whole e-mail or HTML page, Kex has templates. They use the `.ket` extension (usually after the extension of what they produce, like `receipt.txt.ket` or `page.html.ket`) and an [ERB](https://en.wikipedia.org/wiki/ERuby)-like syntax:

| Spelling | Meaning |
| --- | --- |
| `<%= expr %>` | Inserts the value of `expr` (escaped in HTML templates) |
| `<%== expr %>` | Inserts the value without escaping |
| `<% ... %>` | Kex code, like `if` or a block, which emits nothing itself |
| `<%# ... %>` | A comment |

A template can declare its parameters in a frontmatter block:

```text filename="templates/receipt.txt.ket"
---
params: [customer: String, items: [String], total: Integer]
---
Thank you, <%= customer %>!

<% items.map do |item| %>
- <%= item %>
<% end %>

Total: <%= total %> JPY
<% if total > 10000 %>
Free shipping included.
<% end %>
```

`Kex.embed` reads the file while compiling, and `Template.text` turns it into an ordinary, type-checked function taking the parameters in order:

```kex filename="receipt_template.kex"
main do
  let receipt = Template.text(Kex.embed("templates/receipt.txt.ket"))
  IO.printLine(receipt("Ada", ["Ethiopia Guji", "Kenya Nyeri"], 12500))
end
```

```output filename="OUTPUT"
Thank you, Ada!

- Ethiopia Guji
- Kenya Nyeri

Total: 12500 JPY
Free shipping included.
```

A tag standing alone on its line, like `<% end %>`, takes its whole line with it, so there are no blank lines where the control code was. Since the template becomes real Kex code, passing a `String` where `total` should be an `Integer` is a compile error, not a broken e-mail. `Template.html` works the same way, but it escapes every `<%= %>` hole for HTML.

> [!NOTE]
> Use a `map` block to repeat part of a template, not `each`: the template collects the text each block call produces, and `each` doesn't produce anything.

When the template itself only arrives while the program runs, `Template.render` fills it from a map of strings. It escapes for HTML and only supports holes, no control code, and it returns a `Result`:

```kex filename="render.kex"
main do
  let page = "Hello, <%= name %>! Your <%= item %> has shipped."
  IO.printLine(Template.render(page, { "name": "Ada", "item": "<café>" }))
  IO.inspect(Template.render(page, {}))
end
```

```output filename="OUTPUT"
Hello, Ada! Your &lt;café&gt; has shipped.
Error(UndefinedVariable("name")) : Result<?, TemplateError>
```

A missing value is an error, not an empty hole.

## Bytes and `Binary`

Not every sequence of bytes is text. Files, network messages, images and hashes are bytes, and Kex keeps them in the separate `Binary` type. A `Binary` never turns into a `String` by accident; converting is always explicit. Both directions return an `Optional`, even though only turning bytes into text can really fail:

```kex filename="binary_data.kex"
main do
  let data = "café".to(Binary).or(Binary.empty)

  IO.printLine(data)
  IO.printLine(data.length)
  IO.printLine(data.hex)
  IO.printLine(data.base64)
  IO.printLine(data.to(String).or("<not text>"))

  let garbage = Binary.fromBytes([255, 254])
  IO.printLine(garbage.to(String).or("<not text>"))
end
```

```output filename="OUTPUT"
#Binary<5 bytes>
5
636166c3a9
Y2Fmw6k=
café
<not text>
```

Printing a `Binary` only shows its size. It never tries to decode its content, so printing it can't fail or leak secrets into a log. Use `hex`, `base64` or `to(String)` when you really want to see the bytes. The bytes `255, 254` are not valid UTF-8, so the conversion to `String` returns `None`.

`String.fromBytes` and `String.fromCodepoint` build text from raw numbers. Both can be handed numbers that aren't text, but they say so differently. `fromBytes` returns a `Result` that tells you *where* the bytes went wrong, while `fromCodepoint` only has one way to fail, so an `Optional` is enough:

```kex filename="from_bytes.kex"
main do
  IO.inspect(String.fromBytes([107, 195, 161]))
  IO.inspect(String.fromBytes([107, 195]))   # cut in the middle of "á"
  IO.inspect(String.fromCodepoint(0x2615))
  IO.inspect('á'.codepoint)
end
```

```output filename="OUTPUT"
Ok("ká") : Result<String, ?>
Error(InvalidUtf8(1)) : Result<?, ReadError>
Just("☕") : Optional<String>
225 : Integer
```

`InvalidUtf8(1)` points at byte 1, where the unfinished `á` starts. That's usually enough to find the broken spot in a big file.

> [!TIP]
> **Convert bytes to text once, at the edge of your program.** Decode what you read from a file or socket as soon as it arrives, handle the failure there, and work with `String` everywhere else.

Continue with [Time and units](../time/).
