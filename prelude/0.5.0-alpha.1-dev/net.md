---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net.kex
title: Net
entities:
  - { kind: module, name: "Net" }
---

# Net

## module `Net`

Networking values shared by the network modules: ports and the error type they all return. Whether a transport works here is its module's question: `Net.Socket.TLS.module.supported?`.

```kex
using Net

let https = Port.from(443).try
if Net.Socket.TLS.module.supported? then https.string else "TLS unavailable" end
```



## record `Port`

A TCP or UDP port number, checked to be in `0..65535`.

Build one with `Port.from`. Port zero asks the operating system for a free port where a listening API allows it; after binding, ask the server or socket which port it got.

**Fields**

  - `value` : [Integer](integer.md#make-integer)

Implements [`Showable`](showable.md#trait-showable).

### Functions

#### `string`

```kex
string -> String
```

Returns the port number as decimal text, with no host or scheme.

**Returns**: the port number, such as `"443"`

**Examples**

_Building an address for display_

```kex
IO.printLine("listening on 127.0.0.1:${port.string}")
```

#### `showValue` (from Showable)

```kex
showValue -> String
```

Writes the port as its number, which is what interpolation and `IO.printLine` show. `IO.inspect` still shows the record.

**Returns**: the port number, such as `"443"`

**Examples**

```kex
"port ${Port.from(443).try}"   # => "port 443"
```

### From [`Showable`](showable.md#trait-showable)

  - [`to`](showable.md#showable-to) — 

## module `Net.Port`

Construction of `Port` values.

### `from`

```kex
from(value: Integer) -> Result<Port, NetError>
```

Returns `value` as a `Port`, or a `Parse` error when it is outside `0..65535`.

**Parameters**

  - `value` — a number in `0..65535`

**Returns**: the port, or a `NetError` of kind `Parse`

**Examples**

_Reading a listen port from the environment_

```kex
let number = ENV.get("PORT").to(Integer).or(8080)
let port = Port.from(number).try
```

## type `NetOperation`

The subsystem or operation that produced a networking error. `IP` covers building addresses, networks and ports (`Net.IP`, `Port.from`).

**Variants**

  - `DNS`
  - `IP`
  - `TCP`
  - `UDP`
  - `Unix`
  - `TLS`
  - `HTTPClient`
  - `HTTPServer`
  - `WebSocketClient`
  - `WebSocketServer`



## type `NetErrorKind`

The category of a networking failure, the same on every backend.

**Variants**

  - `Parse`
  - `Resolve`
  - `Connect`
  - `Protocol`
  - `Timeout`
  - `Cancelled`
  - `Limit`
  - `Closed`
  - `ReadInProgress`
  - `UnsupportedBackend`
  - `UnsupportedOption`
  - `BrowserRestricted`
  - `OpaqueRedirect`
  - `MockEmpty`
  - `Backend`



## record `NetError`

The error every network module returns.

Branch on `kind`; it does not change between backends. `message` is text for a person and may differ by backend. `phase` names the protocol step that failed, such as a TLS handshake, and `progress` counts the bytes transferred before an operation failed partway.

**Fields**

  - `kind` : [NetErrorKind](#type-net-neterrorkind)
  - `operation` : [NetOperation](#type-net-netoperation)
  - `message` : [String](string.md#make-string)
  - `phase` : [String](string.md#make-string)?
  - `progress` : [Integer](integer.md#make-integer)?

Implements [`Errorable`](errorable.md#trait-errorable-errorable).

### Functions

#### `message` (from Errorable)

```kex
message -> String
```

Returns the error's `message` field, the text for a person to read.

**Returns**: the message
