---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/socket/tls.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`



## module `Net.Socket.TLS`

### `connect` (foul)

```kex
connect(endpoint: Net.Socket.TCP.Endpoint, config: ClientConfig) -> Result<TLSConnection, NetError>
```

Connects to `endpoint` and performs the TLS handshake.

The certificate is checked against `serverName`, which is also sent as SNI. Give the host name from the URL, not an address it resolved to.

**Returns**: the connection, or why it failed

**Examples**

_Opening a verified connection to an HTTPS origin_

```kex
let endpoint = TCP.Endpoint.host("example.com", Port.from(443).try)
let connection = TLS.connect(endpoint, TLS.ClientConfig {
  serverName: "example.com",
  alpn: ["http/1.1"]
}).try
```

### `sendAll` (foul)

```kex
sendAll(connection: TLSConnection, data: Binary) -> Result<Integer, NetError>
```

Encrypts and sends all of `data`, and returns the number of bytes sent.

### `put` (foul)

```kex
put(connection: TLSConnection, content: Binary) -> Result<Void, NetError>
```

Sends `content` as it is, with nothing added.

**Examples**

_Echoing a received chunk verbatim_

```kex
connection.put(chunk).try
```

### `write` (foul)

```kex
write(connection: TLSConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, without a newline.

**Examples**

_Sending a prompt without a newline_

```kex
connection.write("name? ").try
```

### `writeLine` (foul)

```kex
writeLine(connection: TLSConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, followed by a newline.

**Examples**

_Answering a line-oriented peer_

```kex
connection.writeLine("hello").try
```

### `print` (foul)

```kex
print(connection: TLSConnection, content: Showable) -> Void
```

Sends `content` as text, without a newline, and ignores a failure. Use `write` to find out about one.

**Examples**

_Sending a prompt without a newline_

```kex
connection.print("name? ")
```

### `printLine` (foul)

```kex
printLine(connection: TLSConnection, content: Showable) -> Void
```

Sends `content` as text, followed by a newline, and ignores a failure. Use `writeLine` to find out about one.

**Examples**

_Answering a line-oriented peer_

```kex
connection.printLine("hello")
```

### `receiveChunk` (foul)

```kex
receiveChunk(connection: TLSConnection, limit: Integer) -> Result<Binary, NetError>
```

Receives and decrypts whatever bytes are available, at most `limit` of them.

### `closed?` (foul)

```kex
closed?(connection: TLSConnection) -> Bool
```

Returns `true` once the connection is closed.

**Returns**: `true` when the connection's owner process has stopped

## type `TLSConnection`

TLS client connections. The server's certificate and host name are checked unless `verify?` is set to `false`.

```kex
let endpoint = TCP.Endpoint.host("example.test", Port.from(443).try)
let tls = TLS.connect(endpoint, TLS.ClientConfig {
  serverName: "example.test"
}).try
tls.close
```

A TLS connection.



## record `ClientConfig`

Options for `TLS.connect`: the server name to check and to send (SNI), whether to verify the certificate, and the ALPN protocols to offer. TLS 1.2 and 1.3 are allowed.

**Fields**

  - `serverName` : [String](../../string.md#make-string)
  - `verify?` : [Bool](../../bool.md#make-bool) (optional)
  - `alpn` : [[String](../../string.md#make-string)] (optional)



## type `Net.Socket.TLS.TLSConnection`

Implements [`Closeable`](../../file_handle.md#trait-closeable), [`Linkable`](../../process.md#trait-linkable).

### `close` (foul) (from Closeable)

```kex
close -> Void
```

Closes the TLS connection. Closing it again does nothing.

### `process` (from Linkable)

```kex
process -> Process<Any>
```

The process holding the connection. It belongs to the process that connected, and closes the connection when that process ends.

### From [`Linkable`](../../process.md#trait-linkable)

  - [`link`](../../process.md#linkable-link) — Links the calling process to this value's process: if either exits abnormally, the other exits too.
  - [`unlink`](../../process.md#linkable-unlink) — Removes the link between the calling process and this value's process.
  - [`monitor`](../../process.md#linkable-monitor) — Starts monitoring this value's process; the caller is told when it exits.
  - [`alive?`](../../process.md#linkable-alive?) — Returns `true` while this value's process is running.
