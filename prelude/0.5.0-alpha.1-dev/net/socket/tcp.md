---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/socket/tcp.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`



## module `Net.Socket.TCP`

### `connect` (foul)

```kex
connect(endpoint: Endpoint) -> Result<TCPConnection, NetError>
connect(endpoint: Endpoint, options: ConnectOptions) -> Result<TCPConnection, NetError>
connect(endpoint: String) -> Result<TCPConnection, NetError>
connect(endpoint: String, options: (TCPConnection -> A)) -> Result<A, NetError>
```

Connects to a TCP endpoint.

Without options, the connect timeout is 10 seconds; `ConnectOptions` sets it and the socket settings.

**Returns**: the connection, or a `Connect` or `Timeout` error

**Examples**

_Connecting to a line-oriented local service_

```kex
let endpoint = TCP.Endpoint.host("127.0.0.1", Port.from(9000).try)
let connection = TCP.connect(endpoint).try
```

### `bind` (foul)

```kex
bind(endpoint: Endpoint) -> Result<TCPListener, NetError>
bind(endpoint: Endpoint, options: ListenOptions) -> Result<TCPListener, NetError>
bind(endpoint: String) -> Result<TCPListener, NetError>
bind(endpoint: String, options: (TCPListener -> A)) -> Result<A, NetError>
```

Starts listening on an endpoint, which must have a numeric address.

With port 0 the operating system picks a free port.

**Returns**: the listener, or a `Connect` error

**Examples**

_Giving each integration test its own free port_

```kex
let listener = TCP.bind(TCP.Endpoint.loopback(Port.from(0).try)).try
let port = listener.localAddress.try.port
```

### `sendAll` (foul)

```kex
sendAll(connection: TCPConnection, data: Binary) -> Result<Integer, NetError>
```

Sends all of `data` and returns the number of bytes sent.

On failure, `NetError.progress` says how many bytes were sent before the error, so retrying the whole payload could send part of it twice.

**Examples**

_Sending one newline-delimited request_

```kex
connection.sendAll("status\n".to(Binary).try).try
```

### `put` (foul)

```kex
put(connection: TCPConnection, content: Binary) -> Result<Void, NetError>
```

Sends `content` as it is, with nothing added.

**Examples**

_Echoing a received chunk verbatim_

```kex
connection.put(chunk).try
```

### `write` (foul)

```kex
write(connection: TCPConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, without a newline.

**Examples**

_Sending a prompt without a newline_

```kex
connection.write("name? ").try
```

### `writeLine` (foul)

```kex
writeLine(connection: TCPConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, followed by a newline.

**Examples**

_Answering a line-oriented peer_

```kex
connection.writeLine("hello").try
```

### `print` (foul)

```kex
print(connection: TCPConnection, content: Showable) -> Void
```

Sends `content` as text, without a newline, and ignores a failure. Use `write` to find out about one.

**Examples**

_Sending a prompt without a newline_

```kex
connection.print("name? ")
```

### `printLine` (foul)

```kex
printLine(connection: TCPConnection, content: Showable) -> Void
```

Sends `content` as text, followed by a newline, and ignores a failure. Use `writeLine` to find out about one.

**Examples**

_Answering a line-oriented peer_

```kex
connection.printLine("hello")
```

### `readLine` (foul)

```kex
readLine(connection: TCPConnection, limit: Integer) -> Result<String?, NetError>
```

Reads the next line as text, without its line ending.

Returns `Ok(None)` at the end of the input, as `FileHandle.readLine` does. A last line without a newline is still returned, and the end of the input comes on the next call. A line longer than `limit` bytes (64 KiB unless given) is a `Limit` error, and one that is not valid UTF-8 is a `Parse` error.

**Examples**

_Echoing one line back to its sender_

```kex
match connection.readLine.try do
  Just(line) => connection.printLine(line)
  None => connection.close
end
```

_Accepting longer lines from a peer that sends them_

```kex
let record = connection.readLine(1024 * 1024).try
```

### `receiveChunk` (foul)

```kex
receiveChunk(connection: TCPConnection, limit: Integer, timeout: Duration) -> Result<Binary, NetError>
```

Receives whatever bytes are available, at most `limit` of them.

The chunk need not be a whole message. When the protocol marks where a message ends, use `receiveExactly`, `receiveUntil` or `receiveLine`. The end of the stream is a `Closed` error.

**Examples**

_Reading up to 16 KiB from a streaming response_

```kex
let chunk = connection.receiveChunk(16 * 1024).try
```

### `receiveExactly` (foul)

```kex
receiveExactly(connection: TCPConnection, count: Integer, timeout: Duration) -> Result<Binary, NetError>
```

Receives exactly `count` bytes.

Use it once a header has said how long the payload is. The stream ending first is a `Closed` error, and running out of time a `Timeout` error.

**Examples**

_Reading a four-byte frame header_

```kex
let header = connection.receiveExactly(4).try
```

### `receiveUntil` (foul)

```kex
receiveUntil(connection: TCPConnection, delimiter: Binary, limit: Integer, timeout: Duration) -> Result<Binary, NetError>
```

Receives bytes up to and including the first `delimiter`, reading at most `limit` bytes.

An empty delimiter is a `Parse` error, and reaching `limit` first is a `Limit` error.

**Examples**

_Reading to the end of an HTTP header section_

```kex
connection.receiveUntil("\r\n\r\n".to(Binary).try, 65536).try
```

### `receiveLine` (foul)

```kex
receiveLine(connection: TCPConnection, limit: Integer, timeout: Duration) -> Result<Binary, NetError>
```

Receives bytes up to and including a newline, reading at most `limit` bytes.

The newline is kept. `readLine` returns the line as text instead. When the stream ends after a last line without a newline, that line is returned without one, and the next call is a `Closed` error.

**Examples**

_Reading a response line of at most 8 KiB_

```kex
let line = connection.receiveLine(8192).try.to(String).try.trim
```

### `shutdownWrite` (foul)

```kex
shutdownWrite(connection: TCPConnection) -> Result<Void, NetError>
```

Closes the sending side of the connection, so the peer sees the end of the stream, while receiving still works.

### `accept` (foul)

```kex
accept(listener: TCPListener, timeout: Duration) -> Result<TCPConnection, NetError>
```

Waits for the next incoming connection and returns it.

The timeout covers only this wait. It does not carry over to reads on the connection.

**Examples**

_Accepting one client in a small test server_

```kex
let client = listener.accept(5.second).try
```

### `closed?` (foul)

```kex
closed?(connection: TCPConnection) -> Bool
```

Returns `true` once the connection is closed.

**Returns**: `true` when the connection's owner process has stopped

### `localAddress` (foul)

```kex
localAddress(connection: TCPConnection) -> Result<Endpoint, NetError>
```

Returns the local endpoint, including a port the operating system picked.

### `peerAddress` (foul)

```kex
peerAddress(connection: TCPConnection) -> Result<Endpoint, NetError>
```

Returns the remote endpoint of a connected stream.

**Examples**

_Recording the peer in an access log_

```kex
let peer = connection.peerAddress.try
IO.printLine("accepted ${peer.host}:${peer.port.string}")
```

## type `Plain`

Marks a stream as unencrypted.



## type `TCPConnection`

A connected TCP stream.



## type `TCPListener`

A TCP socket listening for connections.



## record `Endpoint`

A host name or numeric address, and a port.

**Fields**

  - `host` : [String](../../string.md#make-string)
  - `port` : Net.Port



## record `ConnectOptions`

Options for `TCP.connect`: the connect timeout and socket settings.

A buffer size of 0 leaves the size to the operating system. `noDelay?` turns off Nagle's algorithm, which suits request and response traffic; bulk transfers may do better with it on, sending fewer, larger packets.

**Fields**

  - `connectTimeout` : Duration (optional)
  - `noDelay?` : [Bool](../../bool.md#make-bool) (optional)
  - `keepAlive?` : [Bool](../../bool.md#make-bool) (optional)
  - `sendBuffer` : [Integer](../../integer.md#make-integer) (optional)
  - `receiveBuffer` : [Integer](../../integer.md#make-integer) (optional)



## record `ListenOptions`

Options for `TCP.bind`: the size of the queue of waiting connections, and socket settings that accepted connections inherit.

`backlog` limits how many connections can wait for `accept`. A buffer size of 0 keeps the operating system's default.

**Fields**

  - `backlog` : [Integer](../../integer.md#make-integer) (optional)
  - `reuseAddress?` : [Bool](../../bool.md#make-bool) (optional)
  - `noDelay?` : [Bool](../../bool.md#make-bool) (optional)
  - `keepAlive?` : [Bool](../../bool.md#make-bool) (optional)
  - `sendBuffer` : [Integer](../../integer.md#make-integer) (optional)
  - `receiveBuffer` : [Integer](../../integer.md#make-integer) (optional)



## module `Net.Socket.TCP.Endpoint`

### `host`

```kex
host(name: String, port: Net.Port) -> Endpoint
```

Builds an endpoint from a host name or numeric address and a port.

The name is kept as given and looked up only when connecting. To listen, give a numeric address.

**Returns**: the endpoint

**Examples**

_Connecting by hostname_

```kex
TCP.Endpoint.host("cache.internal", Port.from(6379).try)
```

### `any`

```kex
any(port: Net.Port) -> Endpoint
```

Builds an endpoint for listening on every local IPv4 interface (`0.0.0.0`).

Unlike `loopback`, it can make the service reachable from other machines on the network.

**Returns**: the IPv4 wildcard endpoint

**Examples**

_Serving on port 8080_

```kex
TCP.Endpoint.any(Port.from(8080).try)
```

### `loopback`

```kex
loopback(port: Net.Port) -> Endpoint
```

Builds an endpoint on the IPv4 loopback address, `127.0.0.1`, which only this machine can reach.

With port 0 the operating system picks a free port, which suits tests; `localAddress` tells you which one it picked.

**Returns**: the loopback endpoint

**Examples**

_Starting an isolated test listener_

```kex
TCP.Endpoint.loopback(Port.from(0).try)
```

### `parse` (foul)

```kex
parse(address: String) -> Result<Endpoint, NetError>
```

Parses a `"host:port"` address into an endpoint.

An unknown host is reported when it is used, as a `Resolve` error. Write an IPv6 address in brackets, `"[::1]:8080"`; the endpoint's host is then `::1`. Without them, the port is whatever follows the last colon.

**Returns**: the endpoint, or a `Parse` error

**Examples**

_Connecting without a Port value in hand_

```kex
TCP.connect(TCP.Endpoint.parse("127.0.0.1:9000").try).try
```

## type `Net.Socket.TCP.TCPConnection`

Implements [`Closeable`](../../file_handle.md#trait-closeable), [`Linkable`](../../process.md#trait-linkable).

### `close` (foul) (from Closeable)

```kex
close -> Void
```

Closes the connection. Closing it again does nothing.

### `process` (from Linkable)

```kex
process -> Process<Any>
```

The process holding the connection. It belongs to the process that connected, or that accepted it, and closes the connection when that process ends.

### From [`Linkable`](../../process.md#trait-linkable)

  - [`link`](../../process.md#linkable-link) — Links the calling process to this value's process: if either exits abnormally, the other exits too.
  - [`unlink`](../../process.md#linkable-unlink) — Removes the link between the calling process and this value's process.
  - [`monitor`](../../process.md#linkable-monitor) — Starts monitoring this value's process; the caller is told when it exits.
  - [`alive?`](../../process.md#linkable-alive?) — Returns `true` while this value's process is running.

## type `Net.Socket.TCP.TCPListener`

Implements [`Closeable`](../../file_handle.md#trait-closeable), [`Linkable`](../../process.md#trait-linkable).

### `close` (foul) (from Closeable)

```kex
close -> Void
```

Closes the listener and frees its port. Closing it again does nothing.

### `process` (from Linkable)

```kex
process -> Process<Any>
```

The process holding the listener. It belongs to the process that listened, and closes the listener when that process ends.

### From [`Linkable`](../../process.md#trait-linkable)

  - [`link`](../../process.md#linkable-link) — Links the calling process to this value's process: if either exits abnormally, the other exits too.
  - [`unlink`](../../process.md#linkable-unlink) — Removes the link between the calling process and this value's process.
  - [`monitor`](../../process.md#linkable-monitor) — Starts monitoring this value's process; the caller is told when it exits.
  - [`alive?`](../../process.md#linkable-alive?) — Returns `true` while this value's process is running.

## type `Net.Socket.TCP.Endpoint`

Implements [`Showable`](../../showable.md#trait-showable).

### `showValue` (from Showable)

```kex
showValue -> String
```

Writes the endpoint as `host:port`, which is what interpolation and `IO.printLine` show. An IPv6 host is put in brackets, as `TCP.Endpoint.parse` reads it. `IO.inspect` still shows the record.

**Returns**: the address, such as `"127.0.0.1:8080"` or `"[::1]:8080"`

**Examples**

```kex
"listening on ${TCP.Endpoint.loopback(Port.from(8080).try)}"
# => "listening on 127.0.0.1:8080"
```

### From [`Showable`](../../showable.md#trait-showable)

  - [`to`](../../showable.md#showable-to) — 
