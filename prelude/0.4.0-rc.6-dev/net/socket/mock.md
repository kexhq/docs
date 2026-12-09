---
package: prelude
version: "0.4.0-rc.6-dev"
source: net/socket/mock.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`



## module `Net.Socket.Mock`

Stand-ins for the socket capabilities, for testing how code handles a failure.

They are `Net.Socket.Mock`, beside the capabilities they replace, not part of `Mock` in mock.kex.



## record `TCP`

A stand-in for the `Net.Socket.TCP` capability.

Every function that would open a connection or listener returns `failure` when it is set, so a test can force a refused connection or a timeout. Otherwise they, and every function on a connection, return a `MockEmpty` error. The mock cannot make a working connection; test that path against a loopback listener (see `spec/net_socket_text_beam.kex`).

```kex
with Net.Socket.TCP = Mock.TCP {} do
  TCP.connectTo("127.0.0.1:9")
end
```

**Fields**

  - `failure` : [NetError](../../net.md#record-net-neterror)? (optional)

Implements `Net.Socket.TCP`.

### Functions

#### `connect` (foul)

```kex
connect(endpoint, options)
```

#### `connectTo` (foul)

```kex
connectTo(address, block)
```

#### `listen` (foul)

```kex
listen(endpoint, options)
```

#### `bind` (foul)

```kex
bind(address, block)
```

#### `accept` (foul)

```kex
accept(listener, timeout)
```

#### `sendAll` (foul)

```kex
sendAll(connection, data)
```

#### `put` (foul)

```kex
put(connection, content)
```

#### `write` (foul)

```kex
write(connection, content)
```

#### `writeLine` (foul)

```kex
writeLine(connection, content)
```

#### `print` (foul)

```kex
print(connection, content)
```

#### `printLine` (foul)

```kex
printLine(connection, content)
```

#### `readLine` (foul)

```kex
readLine(connection)
```

#### `receiveChunk` (foul)

```kex
receiveChunk(connection, limit, timeout)
```

#### `receiveExactly` (foul)

```kex
receiveExactly(connection, count, timeout)
```

#### `receiveUntil` (foul)

```kex
receiveUntil(connection, delimiter, limit, timeout)
```

#### `receiveLine` (foul)

```kex
receiveLine(connection, limit, timeout)
```

#### `shutdownWrite` (foul)

```kex
shutdownWrite(connection)
```

#### `closed?` (foul)

```kex
closed?(handle)
```

#### `localAddress` (foul)

```kex
localAddress(handle)
```

#### `peerAddress` (foul)

```kex
peerAddress(connection)
```

## record `UDP`

A stand-in for the `Net.Socket.UDP` capability. It fails the same way as `Mock.TCP`: with `failure` when it is set, and with `MockEmpty` otherwise.

```kex
with Net.Socket.UDP = Mock.UDP {} do
  UDP.bindTo("127.0.0.1:0")
end
```

**Fields**

  - `failure` : [NetError](../../net.md#record-net-neterror)? (optional)

Implements `Net.Socket.UDP`.

### Functions

#### `bind` (foul)

```kex
bind(endpoint, options)
```

#### `bindTo` (foul)

```kex
bindTo(address, block)
```

#### `sendTo` (foul)

```kex
sendTo(socket, endpoint, data)
```

#### `receiveFrom` (foul)

```kex
receiveFrom(socket, limit)
```

#### `closed?` (foul)

```kex
closed?(socket)
```

#### `localAddress` (foul)

```kex
localAddress(socket)
```

#### `joinMulticast` (foul)

```kex
joinMulticast(socket, group, interface)
```

#### `leaveMulticast` (foul)

```kex
leaveMulticast(socket, group, interface)
```

## record `Unix`

A stand-in for the `Net.Socket.Unix` capability. It fails the same way as `Mock.TCP`: with `failure` when it is set, and with `MockEmpty` otherwise.

```kex
with Net.Socket.Unix = Mock.Unix {} do
  Unix.connectTo("/tmp/app.sock")
end
```

**Fields**

  - `failure` : [NetError](../../net.md#record-net-neterror)? (optional)

Implements `Net.Socket.Unix`.

### Functions

#### `connect` (foul)

```kex
connect(address, options)
```

#### `listen` (foul)

```kex
listen(address, options)
```

#### `connectTo` (foul)

```kex
connectTo(path, block)
```

#### `bind` (foul)

```kex
bind(path, block)
```

#### `accept` (foul)

```kex
accept(listener)
```

#### `sendAll` (foul)

```kex
sendAll(connection, data)
```

#### `put` (foul)

```kex
put(connection, content)
```

#### `write` (foul)

```kex
write(connection, content)
```

#### `writeLine` (foul)

```kex
writeLine(connection, content)
```

#### `print` (foul)

```kex
print(connection, content)
```

#### `printLine` (foul)

```kex
printLine(connection, content)
```

#### `readLine` (foul)

```kex
readLine(connection)
```

#### `receiveChunk` (foul)

```kex
receiveChunk(connection, limit)
```

#### `receiveExactly` (foul)

```kex
receiveExactly(connection, count)
```

#### `receiveUntil` (foul)

```kex
receiveUntil(connection, delimiter, limit)
```

#### `receiveLine` (foul)

```kex
receiveLine(connection, limit)
```

#### `shutdownWrite` (foul)

```kex
shutdownWrite(connection)
```

#### `closed?` (foul)

```kex
closed?(handle)
```

## record `TLS`

A stand-in for the `Net.Socket.TLS` capability. It fails the same way as `Mock.TCP`: with `failure` when it is set, and with `MockEmpty` otherwise.

```kex
with Net.Socket.TLS = Mock.TLS {} do
  TLS.connect(endpoint, config)
end
```

**Fields**

  - `failure` : [NetError](../../net.md#record-net-neterror)? (optional)

Implements `Net.Socket.TLS`.

### Functions

#### `connect` (foul)

```kex
connect(endpoint, config)
```

#### `sendAll` (foul)

```kex
sendAll(connection, data)
```

#### `put` (foul)

```kex
put(connection, content)
```

#### `write` (foul)

```kex
write(connection, content)
```

#### `writeLine` (foul)

```kex
writeLine(connection, content)
```

#### `print` (foul)

```kex
print(connection, content)
```

#### `printLine` (foul)

```kex
printLine(connection, content)
```

#### `receiveChunk` (foul)

```kex
receiveChunk(connection, limit)
```

#### `closed?` (foul)

```kex
closed?(connection)
```
