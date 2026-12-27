---
id: "guide-0-4-0-rc-8-networking"
title: "Networking"
description: "Parse URLs and IP addresses, make HTTP requests, and talk over TCP, UDP and WebSockets on the BEAM backend."
path: "/guide/0.4.0-rc.8/networking/"
draft: false
template: "page"
guide-backend: "beam"
---
The [previous chapter](../servers/) built an HTTP server. This one looks at the other side of the wire: making requests, opening sockets, and the values that describe where to connect, such as URLs, IP addresses and ports.

Networking is not part of the prelude: each protocol lives in its own module. You can always write the full name, like `Net.HTTP.get`, or bring the names in with `using` and write just `HTTP.get`:

| Module | Purpose |
| --- | --- |
| `URI` | Parsing, building and resolving URIs and URLs, query strings and forms |
| `Net` | Ports, `NetError`, and which network features are available |
| `Net.IP` | IP addresses and CIDR networks |
| `Net.DNS` | Looking up host names |
| `Net.Socket` | TCP, UDP and Unix-domain sockets, and TLS client connections |
| `Net.HTTP` | HTTP requests, responses, headers, clients and the server |
| `Net.HTTP.WebSocket` | WebSocket clients and server upgrades |

> [!NOTE]
> Real network traffic needs the BEAM backend. The interpreter (`kex -R`) can still parse URLs, addresses and headers, but every actual connection returns a `NetError` of the kind `UnsupportedBackend`.

## URLs

Most network calls start with an address. A URL is text, but a lot of text that looks like a URL isn't one. `URL.parse` checks it and returns a `Result`:

```kex filename="url.kex"
using URI

main do
  let url = URL.parse("https://Orchard.EXAMPLE:443/fruit/../plum?kg=5&ripe").try

  IO.printLine(url)
  IO.printLine(url.scheme)
  IO.printLine(url.host.ascii)
  IO.printLine(url.normalize)
end
```

```output filename="OUTPUT"
https://Orchard.EXAMPLE:443/fruit/../plum?kg=5&ripe
https
orchard.example
https://orchard.example/plum?kg=5&ripe
```

Parsing keeps the text exactly as it was written. `normalize` is a separate step: it lowercases the scheme and the host, drops the default port `443` of `https`, and resolves the `..`. Two URLs that differ only in spelling normalize to the same text, so `equivalent?` compares them that way, while `==` compares them as written:

```kex filename="equivalent.kex"
using URI

main do
  let a = URL.parse("HTTPS://Orchard.Example:443/a/./b").try
  let b = URL.parse("https://orchard.example/a/b").try

  IO.printLine(a == b)
  IO.printLine(a.equivalent?(b))
end
```

```output filename="OUTPUT"
false
true
```

### Invalid URLs

The parser is strict on purpose. A URL that sneaks through as "probably fine" is a classic source of security bugs, so anything that isn't a valid absolute URL is an `Error`:

```kex filename="invalid_url.kex"
using URI

foul check(text: String) do
  match URL.parse(text) do
    Ok(url)      => IO.printLine("ok: ${url}")
    Error(error) => IO.printLine("${text} -> ${error.kind}: ${error.message}")
  end
end

main do
  check("https://orchard.example/")
  check("/fruit/plum")
  check("mailto:ada@example.com")
  check("https://kávé.example/")
end
```

```output filename="OUTPUT"
ok: https://orchard.example/
/fruit/plum -> NotAbsolute: URL requires a scheme
mailto:ada@example.com -> MissingAuthority: URL requires an authority
https://kávé.example/ -> NonASCII: URI contains non-ASCII text
```

The last check failed because URLs may only contain ASCII. Text with other characters, called an [IRI](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier), has to cross an explicit boundary. `URI.fromIRI` converts the host to [Punycode](https://en.wikipedia.org/wiki/Punycode) and escapes the rest:

```kex filename="iri.kex"
using URI

main do
  let iri = URI.fromIRI("https://kávé.example/menü").try
  IO.printLine(iri)
end
```

```output filename="OUTPUT"
https://xn--kv-mia7a.example/men%C3%BC
```

The second check, `/fruit/plum`, is a perfectly good URI *reference*, just not a URL, since it doesn't say where to connect. `URI.parse` accepts references like that, and `resolve` combines one with a base URL, the same way a browser follows a relative link:

```kex filename="resolve.kex"
using URI

main do
  let base = URL.parse("https://orchard.example/fruit/stone/").try

  IO.printLine(base.resolve(URI.parse("../apple?kg=5").try).try)
  IO.printLine(base.resolve(URI.parse("/shop").try).try)
end
```

```output filename="OUTPUT"
https://orchard.example/fruit/apple?kg=5
https://orchard.example/shop
```

### Query strings and forms

Building a query string by gluing strings together breaks as soon as a value contains `&`, `=` or a space. `URI.Query` escapes the values for you, and keeps the order of the entries and any duplicates:

```kex filename="query.kex"
using URI

main do
  let query = URI.Query.from([("fruit", Just("plum & pear")), ("ripe", None)])
  IO.printLine(query.encode)

  let url = URL.build("https", "orchard.example", ["shop", "plum jam"], query).try
  IO.printLine(url)

  let form = URI.Form.from([("name", "Ada Lovelace"), ("fruit", "açaí")])
  IO.printLine(form.encode)
end
```

```output filename="OUTPUT"
fruit=plum%20%26%20pear&ripe
https://orchard.example/shop/plum%20jam?fruit=plum%20%26%20pear&ripe
name=Ada+Lovelace&fruit=a%C3%A7a%C3%AD
```

A query entry's value is an `Optional`, since `?ripe` is a key without any value. HTML forms use a slightly different encoding, where a space becomes `+` instead of `%20`, so they have their own `URI.Form` type.

## IP addresses and ports

`Net.IP` has two types: `Address` for a single IPv4 or IPv6 address, and `Network` for a [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) range of them:

```kex filename="ip.kex"
using Net.IP

main do
  let home = Address.parse("127.0.0.1").try
  let office = Address.parse("10.20.30.40").try
  let v6 = Address.parse("2001:0db8:0000:0000:0000:0000:0000:0042").try

  IO.printLine("${v6.string} is IPv${v6.version}")
  IO.printLine("${home.string} loopback? ${home.loopback?}")
  IO.printLine("${office.string} private? ${office.private?}")

  let network = Network.parse("10.20.30.99/24").try
  IO.printLine(network.string)
  IO.printLine("${network.first.string} .. ${network.last.string}")
  IO.printLine(network.contains?(office))
  IO.printLine(network.contains?(home))
end
```

```output filename="OUTPUT"
2001:db8::42 is IPv6
127.0.0.1 loopback? true
10.20.30.40 private? true
10.20.30.0/24
10.20.30.0 .. 10.20.30.255
true
false
```

Addresses are stored in their canonical form, so the long IPv6 spelling became `2001:db8::42`, and the network forgot the `.99` host part. Two spellings of the same address are therefore equal.

> [!CAUTION]
> `private?` only says that an address belongs to a range reserved for private networks. It doesn't prove that the machine behind it can be trusted.

A port is a number between `0` and `65535`, and `Net.Port.from` checks that:

```kex filename="port.kex"
main do
  IO.inspect(Net.Port.from(48213))
  IO.inspect(Net.Port.from(70000))
end
```

```output filename="OUTPUT"
Ok(Net.Port { value: 48213 }) : Result<Net.Port, ?>
Error(Net.NetError { kind: Parse, operation: IP, message: "port must be between 0 and 65535", phase: None, progress: None }) : Result<?, Net.NetError>
```

### Network errors

The `Error` above holds a `NetError`, the error type that every network module returns. Its `kind` is the part to `match` on, since it is the same on every backend. In a pattern, write the kinds as `Net.Timeout`, or add `using Net` to write them bare. `message` is meant for people, and its wording might change.

The kinds you will meet most are `Parse`, `Connect`, `Timeout`, `Limit` and `Closed`. The [standard library](/prelude/) lists the rest.

## HTTP requests

`HTTP.get` sends a single request and reads the whole response. To keep the examples of this chapter self-contained, each one starts a tiny local server first, with `HTTP.start` from the [previous chapter](../servers/#starting-and-stopping-from-code). Port `0` lets the system pick a free port, so the examples never clash with anything else on your machine, and `server.url` says where the server ended up:

```kex filename="get.kex"
using Net.HTTP

foul hello(request: Request<Binary>, context: Context) -> Response<Binary> do
  Response.text(200, "Good day!")
end

main do
  let router = Router.build.get("/hello", ~hello)
  let server = HTTP.start("http://127.0.0.1:0", router).try
  let base = server.url

  match HTTP.get("${base}/hello") do
    Ok(response) => do
      IO.printLine(response.status.code)
      IO.printLine(response.headers.get("Content-Type"))
      IO.printLine(response.body.to(String).or("(not text)"))
    end
    Error(error) => IO.printLine("Request failed: ${error.message}")
  end

  match HTTP.get("${base}/nothing-here") do
    Ok(response) => IO.printLine("${response.status.code} success? ${response.status.success?}")
    Error(error) => IO.printLine("Request failed: ${error.message}")
  end

  server.stop
end
```

```output filename="OUTPUT"
200
text/plain; charset=utf-8
Good day!
404 success? false
```

Header names are case-insensitive, so `headers.get("content-type")` would have worked too. The body is `Binary`, because a server can send anything, from text to images. `to(String)` decodes it as UTF-8 and returns an `Optional`, which is `None` when the bytes aren't valid text.

A request to the rest of the world looks exactly the same. Only the URL differs:

```kex
using Net.HTTP

main do
  let response = HTTP.get("https://example.com/")
end
```

### Two kinds of failure

Look at the second request again: the page didn't exist, yet the result was `Ok`. The request itself worked fine. The server answered, and its answer happened to be `404 Not Found`. An `Error` means that no answer arrived at all:

```kex filename="failures.kex"
using Net.HTTP

main do
  match HTTP.get("http://127.0.0.1:48219/") do
    Ok(response) => IO.printLine(response.status.code)
    Error(error) => IO.printLine("${error.kind} during ${error.operation}")
  end
end
```

```output filename="OUTPUT"
Connect during HTTPClient
```

Nothing listens on port `48219`, so the connection was refused.

| Result | Meaning | Example |
| --- | --- | --- |
| `Ok(response)` with `status.success?` | It worked | `200 OK` |
| `Ok(response)` with an error status | The server answered, but refused | `404 Not Found`, `503 Service Unavailable` |
| `Error(netError)` | No answer at all | Refused connection, timeout, invalid response |

> [!IMPORTANT]
> **Check both layers.** `Ok` only means that an HTTP answer arrived. Look at `response.status` before you trust the body.

Besides `status.success?` for `2xx` codes, `Status` has `redirect?`, `clientError?` and `serverError?`. The client never follows redirects on its own: a `301` comes back as a response, and you decide whether to follow it.

### A client of your own

`HTTP.get` opens a fresh client and closes it again for every request, which suits scripts. A program that makes many requests should open a `Client` once, so that it can reuse its connections. A `Client` has a function for every common HTTP method: `get`, `post`, `put`, `patch`, `delete`, `head` and `options`.

Let's revisit the ticket office from [Typed servers](../servers/#a-ticket-office-on-the-web), this time with a client that buys the tickets:

```kex filename="office_client.kex"
using Net.HTTP

record BoxOffice do
  tickets : Integer = 100
end

serving BoxOffice do
  slot remaining -> Integer = @tickets

  slot sell(n: Integer) -> Integer do
    new.tickets = @tickets - n
    new.tickets
  end
end

howMany : Binary -> Integer
let howMany(body) = body.to(String).into { |text| text.to(Integer) }.or(1)

foul startOfficeServer(office: Server<BoxOffice>) -> Server.Running or! Net.NetError do
  let router = Router.build
    .get("/tickets", do |request, context|
      Response.text(200, "${office.remaining.or(0)}")
    end)
    .post("/tickets/buy", do |request, context|
      Response.text(200, "${office.sell(howMany(request.body)).or(0)}")
    end)

  HTTP.start("http://127.0.0.1:0", router)
end

main do
  let server = startOfficeServer(Process.spawn(BoxOffice {})).try
  let base = server.url

  let client = Client.open.try

  let before = client.get("${base}/tickets").try
  IO.printLine("Before: ${before.body.to(String).or("?")}")

  let bought = client.post("${base}/tickets/buy", "3".to(Binary).or(Binary.empty)).try
  IO.printLine("After buying 3: ${bought.body.to(String).or("?")}")

  let stats = client.statistics
  IO.printLine("${stats.requests} requests, ${stats.reusedConnections} reused a connection")

  client.close
  server.stop
end
```

```output filename="OUTPUT"
Before: 100
After buying 3: 97
2 requests, 1 reused a connection
```

The second request went over the connection that the first one opened. `client.close` releases the connections when you're done, and closing a client twice is harmless.

A request body is `Binary` too, so `"3".to(Binary)` converts the text first. On the server side, `howMany` turns the body back into a number, and falls back to one ticket if it can't.

### Headers and timeouts

`client.request` gives you full control: the method, the URL, the headers, the body, and optionally a `RequestOptions` record with limits. `Headers.add` returns a `Result`, because it refuses names and values that could smuggle extra header lines into the request:

```kex filename="headers_timeout.kex"
using Net.HTTP

foul slowCheckout(request: Request<Binary>, context: Context) -> Response<Binary> do
  Task.sleep(1.second)
  let who = request.headers.get("X-Customer").or("stranger")
  Response.text(200, "Here you go, ${who}")
end

main do
  let router = Router.build.get("/slow", ~slowCheckout)
  let server = HTTP.start("http://127.0.0.1:0", router).try
  let url = "${server.url}/slow"

  let client = Client.open.try
  let headers = Headers.empty.add("X-Customer", "Ada").try

  let impatient = RequestOptions { timeout: 200.millisecond }
  match client.request("GET", url, headers, Binary.empty, impatient) do
    Ok(response) => IO.printLine(response.body.to(String).or("?"))
    Error(error) => IO.printLine("Gave up: ${error.kind}")
  end

  match client.request("GET", url, headers, Binary.empty) do
    Ok(response) => IO.printLine(response.body.to(String).or("?"))
    Error(error) => IO.printLine("Gave up: ${error.kind}")
  end

  client.close
  server.stop
end
```

```output filename="OUTPUT"
Gave up: Timeout
Here you go, Ada
```

The impatient request gave up after 200 milliseconds, while the second one used the defaults and waited for the slow checkout.

| `RequestOptions` field | Default | Limits |
| --- | --- | --- |
| `connectTimeout` | `10.second` | Connecting to the server |
| `timeout` | `30.second` | The whole exchange, up to the last byte of the body |
| `maximumBodyBytes` | 16 MiB | The size of the response body |
| `maximumHeaderBytes` | 64 KiB | The size of the response headers |

> [!TIP]
> **Requests and sockets are limited by default.** They don't wait forever or read without bound, so a slow or hostile server can't hang your program or fill its memory. The one exception is waiting for a [WebSocket](#websockets) message, where silence is normal.

HTTPS works out of the box, and certificates are verified by default. The client reads the whole response into memory before you get it. It doesn't support streaming bodies, cookies or compression yet.

## Sockets

HTTP is built on top of lower-level connections, and `Net.Socket` lets you use them directly when you need your own protocol.

### TCP

A [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) connection is a reliable, ordered stream of bytes between two programs. One side listens and accepts connections, the other one connects. The clerk in this example serves a single customer in a [task](../processes/#tasks), while `main` plays the customer:

```kex filename="tcp.kex"
using Net.Socket

main do
  let listener = TCP.bind("127.0.0.1:0").try
  let address = listener.localAddress.try

  let clerk = Task.start do
    let customer = listener.accept(2.second).try
    let name = customer.readLine.try.or("nobody")
    IO.printLine("Clerk heard: ${name}")
    customer.printLine("One ticket for ${name}, enjoy the show!")
    customer.close
    Ok(())
  end

  let answer = TCP.connect("${address}") do |conn|
    conn.printLine("Yuki")
    conn.readLine
  end

  match answer do
    Ok(Ok(Just(line))) => IO.printLine("Customer heard: ${line}")
    Ok(Ok(None))       => IO.printLine("The clerk hung up")
    _                  => IO.printLine("Something broke")
  end

  clerk.await(1000)
  listener.close
end
```

```output filename="OUTPUT"
Clerk heard: Yuki
Customer heard: One ticket for Yuki, enjoy the show!
```

`TCP.bind` starts listening, and `accept` waits for the next connection, here for at most two seconds. `TCP.connect` with a block connects, runs the block with the connection, closes it, and returns the block's value in an `Ok`. On both sides, `printLine` sends one line of text and `readLine` receives one, just like on the console.

Reading can fail, so `readLine` returns a `Result`. Inside it is an `Optional`, which is `None` when the other side closed the connection without sending another line. Together with the `Ok` of `connect`, the customer ends up with three layers, and the `match` takes them apart in one go. The clerk is less careful: `.try` gives up on a broken connection, and `or` writes the ticket for `nobody` when the customer hung up. Because `.try` can end the task with an `Error`, the block finishes with `Ok(())`, a success with nothing to say.

When nobody shows up or nobody listens, you get the usual `NetError`:

```kex filename="tcp_errors.kex"
using Net.Socket

main do
  let listener = TCP.bind("127.0.0.1:0").try
  match listener.accept(200.millisecond) do
    Ok(_)        => IO.printLine("Somebody came in")
    Error(error) => IO.printLine("accept: ${error.kind}")
  end
  listener.close

  match TCP.connect("127.0.0.1:1") do
    Ok(_)        => IO.printLine("Connected?!")
    Error(error) => IO.printLine("connect: ${error.kind}")
  end
end
```

```output filename="OUTPUT"
accept: Timeout
connect: Connect
```

### Reading bytes

TCP is a stream, not a sequence of messages. If the other side sends two lines, they may arrive in one piece, or one line may arrive in three pieces. Your protocol has to decide where a message ends, and the reading functions help you find that boundary within a size limit:

```kex filename="bounded_reads.kex"
using Net.Socket

main do
  let listener = TCP.bind("127.0.0.1:0").try
  let address = listener.localAddress.try

  let sender = Task.start do
    let peer = listener.accept(2.second).try
    peer.sendAll("HELLO\nthis line is far too long for the limit\n".to(Binary).or(Binary.empty)).try
    Task.sleep(200.millisecond)
    peer.close
    Ok(())
  end

  let conn = TCP.connect("${address}").try
  IO.inspect(conn.receiveLine(64, 1.second).map { |b| b.to(String) })
  IO.inspect(conn.receiveLine(10, 1.second).map { |b| b.to(String) })
  IO.inspect(conn.receiveExactly(4, 1.second).map { |b| b.to(String) })

  conn.close
  sender.await(1000)
  listener.close
end
```

```output filename="OUTPUT"
Ok(Just("HELLO\n")) : Result<Optional<String>, ?>
Error(Net.NetError { kind: Limit, operation: TCP, message: "line exceeds limit", phase: None, progress: Just(10) }) : Result<?, Net.NetError>
Ok(Just("this")) : Result<Optional<String>, ?>
```

The first line fit into 64 bytes, newline included. The second didn't fit into 10, so `receiveLine` refused it with a `Limit` error, but it kept the unread bytes: `receiveExactly(4)` still found `this` waiting.

| Function | Returns |
| --- | --- |
| `receiveChunk(limit)` | Whatever bytes are available, at most `limit` |
| `receiveExactly(count)` | Exactly `count` bytes |
| `receiveLine(limit)` | Bytes up to and including the next newline |
| `receiveUntil(delimiter, limit)` | Bytes up to and including `delimiter` |
| `sendAll(bytes)` | Sends every byte, and returns how many were sent |

Each `receive` function also takes a timeout as its last argument. Without one, it gives up after 30 seconds, and so does `accept`.

### UDP

[UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) has no connections. Each datagram is sent on its own, carries its own destination, and arrives whole or not at all. A socket can even send to itself:

```kex filename="udp.kex"
using Net.Socket

main do
  let socket = UDP.bind("127.0.0.1:0").try
  let here = socket.localAddress.try

  UDP.sendTo(socket, here, "hello".to(Binary).try).try
  UDP.sendTo(socket, here, "enjoy the show".to(Binary).try).try

  let first = UDP.receiveFrom(socket, 64).try
  IO.printLine(first.data.to(String).or("?"))

  match UDP.receiveFrom(socket, 8) do
    Ok(datagram) => IO.printLine(datagram.data.to(String).or("?"))
    Error(error) => IO.printLine("${error.kind}: ${error.message}")
  end

  socket.close
end
```

```output filename="OUTPUT"
hello
Limit: datagram exceeds receive limit
```

The second datagram is longer than the limit of 8 bytes. Instead of silently cutting it short, `receiveFrom` reports a `Limit` error.

`Net.Socket` also has `Unix` for Unix-domain sockets, which work like TCP over a file path, and `TLS` for encrypted client connections. See the [standard library](/prelude/) for their options.

## Host names

Connecting to a host name first needs its IP addresses. The HTTP client looks them up for you, but `Net.DNS` lets you do it yourself:

```kex filename="dns.kex"
using Net.DNS

main do
  match DNS.addresses(Name.parse("localhost").try) do
    Ok(addresses) => IO.printLine(addresses.map(&.string))
    Error(error)  => IO.printLine("${error.kind}: ${error.message}")
  end
end
```

```output filename="OUTPUT"
["::1", "127.0.0.1"]
```

The answer depends on your system's configuration, so you might see only one of these addresses. `Name.parse` validates the name first, the same way `URL.parse` validates URLs. For many lookups, `Resolver.system` creates a resolver with its own bounded cache, and `Resolver.custom` one that asks the name servers you choose.

A resolver is a [typed server](../servers/), a `Server<Resolver>`, so a supervisor can keep one running with `Supervisor.register(Resolver)`, and any process can find it with `Server.of(Resolver)` (see [Named servers](../servers/#named-servers)). It stops when the process that opened it ends.

## WebSockets

A [WebSocket](https://en.wikipedia.org/wiki/WebSocket) starts as an HTTP request and turns into a two-way connection, where both sides can send messages at any time. That's how chat rooms and live dashboards work in the browser. On the server, a route answers with `WebSocket.upgrade`, and the handler gets the connection in a process of its own:

```kex filename="websocket.kex"
using Net.HTTP.WebSocket
using Net.HTTP, except: [ClientOptions]

foul echoBack(socket: Connection) -> Void do
  match socket.receiveMessage do
    Ok(TextMessage(text)) => do
      socket.send(TextMessage("You said: ${text}"))
      echoBack(socket)
    end
    _ => socket.close
  end
end

foul socketRoute(request: Request<Binary>, context: Context) -> Response<Binary> = WebSocket.upgrade(request) do |handshake|
  Accept(~echoBack, Headers.empty, None)
end

foul hear(socket: Connection) do
  match socket.receiveMessage(timeout: Just(300.millisecond)) do
    Ok(TextMessage(text)) => IO.printLine(text)
    Ok(_)                 => IO.printLine("Something that isn't text")
    Error(error)          => IO.printLine("${error.kind}: ${error.message}")
  end
end

main do
  let router = Router.build.get("/socket", ~socketRoute)
  let server = HTTP.start("http://127.0.0.1:0", router).try
  let url = "ws://${server.localAddress}/socket"

  let socket = WebSocket.connect(url).try
  socket.send(TextMessage("Hello!")).try
  hear(socket)
  socket.send(TextMessage("How many tickets are left?")).try
  hear(socket)
  hear(socket)

  socket.close
  server.stop
end
```

```output filename="OUTPUT"
You said: Hello!
You said: How many tickets are left?
Timeout: WebSocket operation timed out
```

The `echoBack` handler answers every text message and calls itself to wait for the next one, just like the long-running processes in [Processes and tasks](../processes/#long-running-processes). The third `hear` waited 300 milliseconds and got a `Timeout`, because the client had nothing left to say.

A few details are worth knowing:

- `WebSocket.upgrade` hands the block the client's `handshake`, so you can look at the subprotocols it offers before you decide. `Accept` takes the connection handler, extra response headers, and the subprotocol to agree on (`None` here).
- The function is called `receiveMessage`, since `receive` is the keyword for a process's mailbox.
- A message is a `TextMessage`, a `BinaryMessage` or a `CloseMessage`, which carries the peer's status code and reason.
- Without a timeout, `receiveMessage` waits as long as the connection stays open. A quiet WebSocket is normal, and not an error. A `Timeout` means that nothing arrived in time, while `Closed` means that the connection is gone.
- `Net.HTTP` and `Net.HTTP.WebSocket` both have a `ClientOptions` record. Importing both needs `except:` to keep the name unambiguous.
- `Reject(response)` instead of `Accept` turns the handshake down, for example when the client asks for a subprotocol you don't support.

## Retrying

Networks fail all the time, and often only for a moment. Kex never retries anything behind your back, but `Control.Retry` makes it easy to retry on purpose:

```kex filename="retry.kex"
using Control.Retry
using Net.HTTP

main do
  let result = Retry.run(attempts: 3, delay: 100.millisecond, jitter: 0.0, onRetry: { |info|
    IO.printLine("Attempt ${info.attempt} failed, retrying in ${info.delay.wholeMilliseconds} ms")
  }) do
    HTTP.get("http://127.0.0.1:48219/")
  end

  match result do
    Ok(response) => IO.printLine(response.status.code)
    Error(error) => IO.printLine("Giving up: ${error.kind}")
  end
end
```

```output filename="OUTPUT"
Attempt 1 failed, retrying in 100 ms
Attempt 2 failed, retrying in 200 ms
Giving up: Connect
```

`Retry.run` calls the block, returns the first `Ok`, and retries an `Error` after a wait. The wait doubles after every attempt, which is called [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff). `jitter` adds some randomness to the waits, so that many clients don't all retry at the same moment. It is turned off here only to make the output predictable. When the attempts run out, you get the last error.

A `503 Service Unavailable` arrives as `Ok(response)`, so `Retry.run` wouldn't retry it. To decide yourself, return `Retry.again(result)` or `Retry.done(result)` from every path of the block instead of the plain result. `Retry.run` then returns that decision, so you `match` on `Retry.Done(result)`, or on `Retry.Again(result)` when the attempts ran out.

> [!CAUTION]
> **Only retry what is safe to repeat.** Checking how many tickets are left twice is harmless, buying a ticket twice is not. Just like with [timed-out server calls](../servers/#timeouts), a failed request may still have reached the server.

Continue with [Compile-time programming](../compiled/).
