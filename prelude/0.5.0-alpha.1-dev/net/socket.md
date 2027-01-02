---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/socket.kex
title: Net.Socket
entities:
  - { kind: module, name: "Net.Socket" }
---

# Net.Socket

## module `Net.Socket`

TCP, UDP and Unix-domain sockets, and TLS client connections.

Every socket is owned by a process of its own. Functions that can fail return a `NetError`, and closing a socket twice is harmless. Without a timeout argument, accepting and receiving give up after 30 seconds with a `Timeout` error.

Sockets work on BEAM only. On the tree-walking interpreter every operation returns an `UnsupportedBackend` error unless the capability is replaced with a mock such as `Mock.TCP`.

```kex
using Net
using Net.Socket

let listener = TCP.bind(TCP.Endpoint.loopback(Port.from(0).try)).try
let address = listener.localAddress.try
let client = TCP.connect(address).try
client.sendAll("ping".to(Binary).try).try
listener.close
```


