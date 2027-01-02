---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/socket/unix.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`



## module `Net.Socket.Unix`

### `connect` (foul)

```kex
connect(address: Address) -> Result<UnixConnection, NetError>
connect(address: Address, options: ConnectOptions) -> Result<UnixConnection, NetError>
connect(address: String) -> Result<UnixConnection, NetError>
connect(address: String, options: (UnixConnection -> A)) -> Result<A, NetError>
```

Connects to a Unix-domain listener.

A Unix socket needs no network port, which suits two processes on one machine, such as a command-line tool and its background daemon. Without options, connecting times out after 10 seconds and each receive after 30.

**Examples**

```kex
let daemon = Unix.connect(Unix.Address.path("/tmp/my-app.sock").try).try
```

### `bind` (foul)

```kex
bind(address: Address) -> Result<UnixListener, NetError>
bind(address: Address, options: ListenOptions) -> Result<UnixListener, NetError>
bind(address: String) -> Result<UnixListener, NetError>
bind(address: String, options: (UnixListener -> A)) -> Result<A, NetError>
```

Starts listening at a path where nothing exists yet.

Anything already at the path stays, and listening fails. That protects regular files and avoids taking over a socket a running service may still be using.

### `sendAll` (foul)

```kex
sendAll(connection: UnixConnection, data: Binary) -> Result<Integer, NetError>
```

Sends all of `data` and returns the number of bytes sent.

### `put` (foul)

```kex
put(connection: UnixConnection, content: Binary) -> Result<Void, NetError>
```

Sends `content` as it is, with nothing added.

**Examples**

_Echoing a received chunk verbatim_

```kex
connection.put(chunk).try
```

### `write` (foul)

```kex
write(connection: UnixConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, without a newline.

**Examples**

_Sending a prompt without a newline_

```kex
connection.write("name? ").try
```

### `writeLine` (foul)

```kex
writeLine(connection: UnixConnection, content: Showable) -> Result<Void, NetError>
```

Sends `content` as text, followed by a newline.

**Examples**

_Answering a line-oriented peer_

```kex
connection.writeLine("hello").try
```

### `print` (foul)

```kex
print(connection: UnixConnection, content: Showable) -> Void
```

Sends `content` as text, without a newline, and ignores a failure. Use `write` to find out about one.

**Examples**

_Sending a prompt without a newline_

```kex
connection.print("name? ")
```

### `printLine` (foul)

```kex
printLine(connection: UnixConnection, content: Showable) -> Void
```

Sends `content` as text, followed by a newline, and ignores a failure. Use `writeLine` to find out about one.

**Examples**

_Answering a line-oriented peer_

```kex
connection.printLine("hello")
```

### `readLine` (foul)

```kex
readLine(connection: UnixConnection, limit: Integer) -> Result<String?, NetError>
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
receiveChunk(connection: UnixConnection, limit: Integer) -> Result<Binary, NetError>
```

Receives whatever bytes are available, at most `limit` of them. The end of the stream is a `Closed` error.

### `receiveExactly` (foul)

```kex
receiveExactly(connection: UnixConnection, count: Integer) -> Result<Binary, NetError>
```

Receives exactly `count` bytes. The stream ending first is a `Closed` error, and running out of time a `Timeout` error.

### `receiveUntil` (foul)

```kex
receiveUntil(connection: UnixConnection, delimiter: Binary, limit: Integer) -> Result<Binary, NetError>
```

Receives bytes up to and including the first `delimiter`, reading at most `limit` bytes.

**Examples**

_Reading to the next newline_

```kex
connection.receiveUntil("\n".to(Binary).try, 4096).try
```

### `receiveLine` (foul)

```kex
receiveLine(connection: UnixConnection, limit: Integer) -> Result<Binary, NetError>
```

Receives bytes up to and including a newline, reading at most `limit` bytes.

When the stream ends after a last line without a newline, that line is returned without one, and the next call is a `Closed` error.

### `shutdownWrite` (foul)

```kex
shutdownWrite(connection: UnixConnection) -> Result<Void, NetError>
```

Closes the sending side of the connection, so the peer sees the end of the stream, while receiving still works.

### `accept` (foul)

```kex
accept(listener: UnixListener) -> Result<UnixConnection, NetError>
```

Waits for the next incoming connection and returns it.

### `closed?` (foul)

```kex
closed?(connection: UnixConnection) -> Bool
```

Returns `true` once the connection is closed.

**Returns**: `true` when the connection's owner process has stopped

## type `UnixConnection`

Unix-domain stream sockets, for talking to another process on the same machine. A listener removes its socket file when closed, and only a file it created.

```kex
let address = Unix.Address.path("/tmp/my-service.sock").try
let listener = Unix.bind(address).try
let client = Unix.connect(address).try
listener.close
```

A connected Unix-domain stream.



## type `UnixListener`

A Unix-domain socket listening for connections.



## record `Address`

The absolute path of a Unix-domain socket. Make one with `Unix.Address.path`.

**Fields**

  - `path` : [String](../../string.md#make-string)

### Defined in other modules

  - [Net.IP](../../net/ip.md#make-address): [`string`](../../net/ip.md#address-string), [`version`](../../net/ip.md#address-version), [`loopback?`](../../net/ip.md#address-loopback?), [`private?`](../../net/ip.md#address-private?), [`unspecified?`](../../net/ip.md#address-unspecified?), [`multicast?`](../../net/ip.md#address-multicast?)

## record `ConnectOptions`

Options for `Unix.connect`: the connect and receive timeouts.

**Fields**

  - `connectTimeout` : Duration (optional)
  - `receiveTimeout` : Duration (optional)



## record `ListenOptions`

Options for `Unix.bind`: the queue size, whether to remove a leftover socket file, and the accept and receive timeouts.

`removeStale?` removes only a socket file at the path, never a regular file or a directory.

**Fields**

  - `backlog` : [Integer](../../integer.md#make-integer) (optional)
  - `removeStale?` : [Bool](../../bool.md#make-bool) (optional)
  - `acceptTimeout` : Duration (optional)
  - `receiveTimeout` : Duration (optional)



## module `Net.Socket.Unix.Address`

### `path`

```kex
path(value: String) -> Result<Address, NetError>
```

Checks that `value` is an absolute path and makes it a socket address.

A relative path is a `Parse` error, so a listener always knows exactly which file to remove.

**Returns**: the address, or a `Parse` error

**Examples**

_Addressing a per-user background service_

```kex
Unix.Address.path("/tmp/my-app.sock").try
```

## type `Net.Socket.Unix.UnixConnection`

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

## type `Net.Socket.Unix.UnixListener`

Implements [`Closeable`](../../file_handle.md#trait-closeable), [`Linkable`](../../process.md#trait-linkable).

### `close` (foul) (from Closeable)

```kex
close -> Void
```

Closes the listener and removes its socket file, if this listener created it.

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
