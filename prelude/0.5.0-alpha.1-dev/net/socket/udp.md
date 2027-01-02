---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/socket/udp.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`



## module `Net.Socket.UDP`

### `bind` (foul)

```kex
bind(endpoint: Endpoint) -> Result<Socket, NetError>
bind(endpoint: Endpoint, options: BindOptions) -> Result<Socket, NetError>
bind(endpoint: String) -> Result<Socket, NetError>
bind(endpoint: String, options: (Socket -> A)) -> Result<A, NetError>
```

Opens a datagram socket bound to an endpoint.

With port 0 the operating system picks a free port. Without options, each `receiveFrom` waits up to 30 seconds.

**Examples**

_A local UDP echo test_

```kex
let socket = UDP.bind(UDP.Endpoint.loopback(Port.from(0).try)).try
let endpoint = socket.localAddress.try
```

### `sendTo` (foul)

```kex
sendTo(socket: Socket, endpoint: Endpoint, data: Binary) -> Result<Integer, NetError>
```

Sends `data` as one datagram and returns the number of bytes sent.

The receiver gets it as one datagram from one `receiveFrom`, if the network delivers it at all.

**Examples**

_Sending a StatsD-style counter_

```kex
socket.sendTo(collector, "orders:1|c".to(Binary).try).try
```

### `receiveFrom` (foul)

```kex
receiveFrom(socket: Socket, limit: Integer) -> Result<Datagram, NetError>
```

Receives one datagram of at most `limit` bytes.

A larger datagram is a `Limit` error; it is never cut short.

**Examples**

_Receiving and replying to one packet_

```kex
let packet = socket.receiveFrom(4096).try
socket.sendTo(packet.source, packet.data).try
```

### `closed?` (foul)

```kex
closed?(socket: Socket) -> Bool
```

Returns `true` once the socket is closed.

**Returns**: `true` when the socket's owner process has stopped

### `localAddress` (foul)

```kex
localAddress(socket: Socket) -> Result<Endpoint, NetError>
```

Returns the local endpoint, including a port the operating system picked.

### `joinMulticast` (foul)

```kex
joinMulticast(socket: Socket, group: Net.IP.Address, interface: Net.IP.Address) -> Result<Void, NetError>
```

Joins an IPv4 multicast group on a local interface.

`group` must be a multicast address, and `interface` the IPv4 address of the local interface.

### `leaveMulticast` (foul)

```kex
leaveMulticast(socket: Socket, group: Net.IP.Address, interface: Net.IP.Address) -> Result<Void, NetError>
```

Leaves a multicast group joined earlier with the same `group` and `interface`.

## type `Socket`

Datagram sockets. Each `sendTo` sends one datagram, and each `receiveFrom` receives one whole datagram or an error.

```kex
let socket = UDP.bind(UDP.Endpoint.loopback(Port.from(0).try)).try
let address = socket.localAddress.try
socket.sendTo(address, "hello".to(Binary).try).try
let packet = socket.receiveFrom(1024).try
socket.close
```

A bound datagram socket.



## record `Endpoint`

A host name or numeric address, and a port.

**Fields**

  - `host` : [String](../../string.md#make-string)
  - `port` : Net.Port



## record `Datagram`

A received datagram and the endpoint it came from.

UDP has no connections, so `source` is the only record of who sent it. Send a reply there.

**Fields**

  - `source` : Endpoint
  - `data` : [Binary](../../binary.md#type-binary)



## record `BindOptions`

Options for `UDP.bind`.

Broadcast is off unless `broadcast?` is set. `receiveTimeout` applies to each `receiveFrom`, and `multicastTtl` must be a valid IP hop limit.

**Fields**

  - `broadcast?` : [Bool](../../bool.md#make-bool) (optional)
  - `multicastTtl` : [Integer](../../integer.md#make-integer) (optional)
  - `multicastLoopback?` : [Bool](../../bool.md#make-bool) (optional)
  - `receiveTimeout` : Duration (optional)



## module `Net.Socket.UDP.Endpoint`

### `host`

```kex
host(name: String, port: Net.Port) -> Endpoint
```

Builds an endpoint from a host name or numeric address and a port.

**Returns**: the endpoint, with `name` kept as given

**Examples**

_Addressing a local metrics collector_

```kex
UDP.Endpoint.host("metrics.internal", Port.from(8125).try)
```

### `any`

```kex
any(port: Net.Port) -> Endpoint
```

Builds an endpoint for receiving on every local IPv4 interface (`0.0.0.0`).

**Returns**: the IPv4 wildcard endpoint

**Examples**

_Receiving discovery packets on port 9999_

```kex
UDP.Endpoint.any(Port.from(9999).try)
```

### `loopback`

```kex
loopback(port: Net.Port) -> Endpoint
```

Builds an endpoint on the IPv4 loopback address, `127.0.0.1`, which only this machine can reach.

**Returns**: the loopback endpoint

**Examples**

_Allocating a free UDP port for a test_

```kex
UDP.Endpoint.loopback(Port.from(0).try)
```

### `parse` (foul)

```kex
parse(address: String) -> Result<Endpoint, NetError>
```

Parses a `"host:port"` address into an endpoint.

An unknown host is reported when it is used, as a `Resolve` error. Write an IPv6 address in brackets, `"[::1]:8080"`; the endpoint's host is then `::1`. Without them, the port is whatever follows the last colon.

**Returns**: the endpoint, or a `Parse` error

**Examples**

_Binding without a Port value in hand_

```kex
UDP.bind(UDP.Endpoint.parse("127.0.0.1:9000").try).try
```

## type `Net.Socket.UDP.Socket`

Implements [`Closeable`](../../file_handle.md#trait-closeable), [`Linkable`](../../process.md#trait-linkable).

### `close` (foul) (from Closeable)

```kex
close -> Void
```

Closes the socket. Closing it again does nothing.

### `process` (from Linkable)

```kex
process -> Process<Any>
```

The process holding the socket. It belongs to the process that bound it, and closes the socket when that process ends.

### From [`Linkable`](../../process.md#trait-linkable)

  - [`link`](../../process.md#linkable-link) — Links the calling process to this value's process: if either exits abnormally, the other exits too.
  - [`unlink`](../../process.md#linkable-unlink) — Removes the link between the calling process and this value's process.
  - [`monitor`](../../process.md#linkable-monitor) — Starts monitoring this value's process; the caller is told when it exits.
  - [`alive?`](../../process.md#linkable-alive?) — Returns `true` while this value's process is running.

## type `Net.Socket.UDP.Endpoint`

Implements [`Showable`](../../showable.md#trait-showable).

### `showValue` (from Showable)

```kex
showValue -> String
```

Writes the endpoint as `host:port`, which is what interpolation and `IO.printLine` show. An IPv6 host is put in brackets, as `UDP.Endpoint.parse` reads it. `IO.inspect` still shows the record.

**Returns**: the address, such as `"127.0.0.1:8125"` or `"[::1]:8125"`

**Examples**

```kex
"sending to ${UDP.Endpoint.loopback(Port.from(8125).try)}"
# => "sending to 127.0.0.1:8125"
```

### From [`Showable`](../../showable.md#trait-showable)

  - [`to`](../../showable.md#showable-to) — 
