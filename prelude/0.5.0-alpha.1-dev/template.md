---
package: prelude
version: "0.5.0-alpha.1-dev"
source: template.kex
title: Template
entities:
  - { kind: module, name: "Template" }
---

# Template

## module `Template`

ERB-style templates: scanning template text into nodes, compiling templates into functions, and rendering templates chosen at run time.

Nothing here is in scope until `using Template`.

`Template.scan` turns template text into its frontmatter and a flat list of +Node+s: plain text and the four kinds of `<% %>` region. It does not run anything or parse Kex; the text inside a tag is kept as written.

A template known while compiling is compiled into a function, with `Template.html(Kex.embed(path))` or `Template.text(Kex.embed(path))`: its tags are Kex, type-checked with the program. A template chosen at run time, such as a theme read from a user's directory, is rendered by `Template.render` from a map of +JSON.Value+s. Its tags are a small part of Kex: names and fields, literals, comparisons, `if`, loops and `let` (see `Template.render`).

```kex
using Template

let source = "---\ntitle: Welcome\nparams: [name, library: Bool]\n---\nHi <%= name %>!"
let parsed = Template.scan(source).try
parsed.frontmatter.get("title")    # => Just(Scalar("Welcome"))
parsed.parameters.map { |p| (p.name, p.type) }
# => [("name", ""), ("library", "Bool")]
parsed.nodes                       # => [Text("Hi "), Interpolate("name"), Text("!")]
```

A template file's name puts the extension of what it produces before `.ket`, such as `README.md.ket` or `profile.html.ket`, so an editor can highlight it:

```kex
---
params: [name, library: Bool, dependencies: [Dependency]]
---
# <%= name %>

<% if library %>
A Kex library.
<% else %>
A Kex application.
<% end %>

<% dependencies.map do |dep| %>
- `<%= dep.name %>` ~> <%= dep.version %>
<% end %>
```

## Syntax

```kex
<%= expr %>     inserts the value, HTML-escaped by Template.html and
                Template.render
<%== expr %>    inserts the value without escaping
<% ... %>       Kex control code: if and match arms, block bodies, let
<%# ... %>      a comment, which produces nothing
<%- ... -%>     trims the indentation before the tag and the newline
                after it (see Whitespace below)
<%%             a literal <%, for a template that writes ERB itself
```

## Layouts

A layout is a template that takes the page as a block. The two templates do not refer to each other; the Kex code that calls them puts them together. Insert the block's result with `<%== %>`, since it is already rendered, and already escaped if it came from `Template.html`.

```kex
---
params: [title: String, content: Block<String>]
---
<title><%= title %></title>
<main><%== content() %></main>

let frame = Template.html(Kex.embed("views/layouts/auth.html.ket"))
let form = Template.html(Kex.embed("views/signin.html.ket"))

let signin(email: String) -> String = frame("Sign in") { form(email) }
```

## Whitespace

A `<% %>` or `<%# %>` tag that is alone on its line, with only whitespace around it, removes the whole line from the output, its indentation and newline included. So the template reads the way its output does:

```kex
<% if dependencies.count > 0 %>
## Dependencies
<% end %>

# => "## Dependencies\n", with no blank lines where the tags were
```

The `<%-` and `-%>` markers are for a tag that shares its line with other content, where only the author knows what should be trimmed:

```kex
Total: <%= total %> <%- if pending > 0 %>(<%= pending %> pending)<% end %>
```

An interpolation is never trimmed, even alone on its line. It stands for content, so the whitespace around it is content too:

```kex
<%= greeting %>
<%= name %>

# => "Hi\nAda\n", with both newlines kept
```

## Frontmatter

A template may start with a `---` line, then `key: value` lines, then a closing `---` line before the body. The keys are for whatever reads the template, such as a title or a list of tags, and the scanner reads every key the same way. A value is a plain string or a `[a, b, c]` list.

```kex
---
title: Release notes
tags: [changelog, public]
---
# <%= title %>
```

By convention, a template declares its parameters under `params`, as a list of names, each with an optional `: Type`:

```kex
---
params: [name, library: Bool, dependencies: [Dependency]]
---
# <%= name %>
```

`Parsed.parameters` reads that list and splits each entry at its first colon into a `TemplateParam`. The type stays text: `[Dependency]` is the string `"[Dependency]"`, not a resolved Kex type.

### `scan`

```kex
scan(source: String) -> Result<Parsed, TemplateError>
```

Scans template text into its frontmatter and nodes.

**Parameters**

  - `source` — the template's full text

**Returns**: the scanned template, or what is wrong with it

**Examples**

```kex
Template.scan("Hi <%= name %>!").map(~nodes)
# => Ok([Text("Hi "), Interpolate("name"), Text("!")])
```

_A control tag alone on its line leaves no blank line behind_

```kex
Template.scan("<% if admin %>\nWelcome back.\n<% end %>\n").try.nodes
# => [Control("if admin"), Text("Welcome back.\n"), Control("end")]
```

_An unclosed tag, reported at its position_

```kex
Template.scan("Hi <%= name")
# => Error(UnterminatedTag(6))
```

### `escapeHtml`

```kex
escapeHtml(text: String) -> String
```

Escapes `&`, `<`, `>`, double quotes and single quotes, so the text is safe in HTML content and in quoted attribute values.

`Template.html` escapes `<%= %>` tags this way. It does not make text safe inside a URL, a script or a style sheet.

**Parameters**

  - `text` — the text to escape

**Returns**: the escaped text

**Examples**

```kex
Template.escapeHtml("<b>Tom & Jerry</b>")
# => "&lt;b&gt;Tom &amp; Jerry&lt;/b&gt;"
```

### `renderParsed`

```kex
renderParsed(parsed: Parsed, context: {String: JSON.Value}) -> Result<String, TemplateError>
```

Renders a scanned template with the values in `context`, as `Template.render` does.

**Parameters**

  - `parsed` — a template scanned by `Template.scan`
  - `context` — the values the template's names read

**Returns**: the rendered text, or why it could not be rendered

**Examples**

```kex
let parsed = Template.scan("Hi <%= name %>!").try
Template.renderParsed(parsed, { "name": "<Ada>" })
# => Ok("Hi &lt;Ada&gt;!")
```

_A name that +context+ has no value for_

```kex
Template.renderParsed(Template.scan("<%= missing %>").try, {})
# => Error(UndefinedVariable("missing"))
```

### `render`

```kex
render(source: String, context: {String: JSON.Value}) -> Result<String, TemplateError>
```

Renders a template chosen at run time, with the values in `context`.

A template known while compiling is better compiled, with `Template.html` or `Template.text`: its tags are then any Kex, checked with the program. This one reads its tags at run time, so they are a small part of Kex, and a mistake in one is an error when rendering.

`<%= %>` inserts a value HTML-escaped, and `<%== %>` inserts it as is. A string is inserted as it is, a number or a `Bool` as written, `JSON.Null` as nothing, and a list or a map as JSON.

Inside a tag:

- a name, read from `context` or bound by a loop or a `let`: `title`
- a field of a map: `post.author.name`
- `count` and `empty?` of a list, a map or a string, `first` and `last` of
  a list, and `length` of a string: `posts.count`. A map's own field of
  the same name comes first.
- a string in double quotes, a number, `true` and `false`
- `==`, `!=`, `<`, `>`, `<=` and `>=`, ordering two numbers or two strings
- `&&`, `||`, `!` on +Bool+s, and parentheses

The control tags:

- `if` and `elif` with a condition that is a `Bool`, then `else` and `end`
- `list.each do |item|` (or `map`) repeats its body for each item of a
  list, up to `end`. Over a map, `do |key, value|` binds each entry, in
  key order.
- `let name = value` binds a name for the rest of the template, or of the
  body it is in

Any other control tag is an `UnsupportedControl` error.

**Parameters**

  - `source` — the template's full text
  - `context` — the values the template's names read

**Returns**: the rendered text, or why it could not be scanned or rendered

**Examples**

```kex
Template.render("Hi <%= name %>!", { "name": "Ada" })
# => Ok("Hi Ada!")
```

_Control flow, from a map of JSON values_

```kex
let page = "<% posts.each do |p| %><%= p.title %><% if p.draft %> (draft)<% end %>;<% end %>"
let context: {String: JSON.Value} = {
  "posts": [{ "title": "One", "draft": false }, { "title": "Two", "draft": true }]
}
Template.render(page, context)
# => Ok("One;Two (draft);")
```

_A condition that is no Bool_

```kex
Template.render("<% if count %>some<% end %>", { "count": 2 })
# => Error(UnexpectedValue("2", "Bool"))
```

### `html`

```kex
html(source: String) -> Any
```

Compiles a template into a function that renders HTML, escaping every `<%= %>` value with `Template.escapeHtml`.

The compiler does the work: `source` must be known while compiling, almost always `Kex.embed(path)` or a string literal, and the call is replaced by a reference to a new function generated from the template. The function takes the template's `params`, in the order the frontmatter lists them, and returns a `String`; a `Block<String>` parameter is passed as a block. Its control tags are real Kex, type-checked with the rest of the program. Call it as `Template.html(...)`, with the module written out.

**Parameters**

  - `source` — the template's full text, known at compile time

**Returns**: the generated function, taking the template's parameters

**Examples**

_With views/greet.html.ket holding a one-parameter template_

```kex
#   ---
#   params: [name]
#   ---
#   Hi <%= name %>!
let greet = Template.html(Kex.embed("views/greet.html.ket"))
greet("<Ada>")   # => "Hi &lt;Ada&gt;!"
```

### `text`

```kex
text(source: String) -> Any
```

Compiles a template into a function that renders plain text, inserting every `<%= %>` value as is.

It works as `Template.html` does, for output that is not HTML, such as Markdown or a configuration file: `source` must be known while compiling, and the call is replaced by the function generated from the template.

**Parameters**

  - `source` — the template's full text, known at compile time

**Returns**: the generated function, taking the template's parameters

**Examples**

_With greet.md.ket holding a one-parameter template_

```kex
#   ---
#   params: [name]
#   ---
#   Hi <%= name %>!
let greet = Template.text(Kex.embed("greet.md.ket"))
greet("<Ada>")   # => "Hi <Ada>!"
```

## type `Node`

One piece of a scanned template: plain text, or one kind of tag with the text inside it.

The text inside a tag is the Kex source between the delimiters, with the surrounding whitespace trimmed. It is not parsed.

**Variants**

  - `Text(String)`
  - `Interpolate(String)`
  - `InterpolateRaw(String)`
  - `Control(String)`
  - `Comment(String)`



## type `Tag`

A frontmatter value: a plain string, or a `[a, b, c]` list.

**Variants**

  - `Scalar(String)`
  - `Tags([String])`



## type `TemplateError`

The reason a template could not be scanned or rendered.

`UnterminatedTag` carries the character position of the tag that is not closed. `MalformedFrontmatterLine` carries the offending line.

The rest come from `Template.render` and `Template.renderParsed`:

- `UndefinedVariable`: a name the context does not hold, or a field its
  value does not have. It carries the name.
- `UnsupportedControl`: a control tag that is not `if`, `elif`, `else`,
  `end`, `let` or a loop. It carries the tag's text.
- `InvalidExpression`: a tag whose text does not parse. It carries the text.
- `UnexpectedValue`: a value of the wrong kind, such as a condition that is
  no `Bool`. It carries the value as shown and the kind expected.
- `UnmatchedControl`: an `end`, `else` or `elif` with nothing open.
- `UnclosedControl`: an `if` or a loop with no `end`.

**Variants**

  - `UnterminatedTag(Integer)`
  - `UnterminatedFrontmatter`
  - `MalformedFrontmatterLine(String)`
  - `UndefinedVariable(String)`
  - `UnsupportedControl(String)`
  - `InvalidExpression(String)`
  - `UnexpectedValue(String, String)`
  - `UnmatchedControl(String)`
  - `UnclosedControl(String)`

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
Template.render("<%= name", {}).mapError(~message)
# => Error("unterminated tag at 3")
```

## record `TemplateParam`

One entry of a `params: [...]` frontmatter list: a name and its type.

`type` is the text after the colon, or `""` for a bare name. It is not resolved to a Kex type.

**Fields**

  - `name` : [String](string.md#make-string)
  - `type` : [String](string.md#make-string)



## record `TagScan`

One scanned `<% ... %>` tag and the whitespace trims its delimiters ask for. Used inside the scanner only.

It is declared outside `private do` because a record nested there loses its field names on BEAM.

**Fields**

  - `node` : Node
  - `leftTrim?` : [Bool](bool.md#make-bool)
  - `rightTrim?` : [Bool](bool.md#make-bool)



## record `Parsed`

A scanned template: its frontmatter, and its body as a list of nodes.

**Fields**

  - `frontmatter` : {[String](string.md#make-string): [Tag](#type-template-tag)}
  - `nodes` : [Node]

### Functions

#### `parameters`

```kex
parameters -> [TemplateParam]
```

Returns the parameters declared under the template's `params` key, in the order written.

Returns `[]` when there is no `params` key, or when its value is not a list.

**Returns**: the declared parameters

**Examples**

```kex
Template.scan("---\nparams: [name, library: Bool]\n---\n").try
  .parameters.map { |p| (p.name, p.type) }
# => [("name", ""), ("library", "Bool")]
```
