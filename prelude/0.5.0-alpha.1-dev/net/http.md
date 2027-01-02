---
package: prelude
version: "0.5.0-alpha.1-dev"
source: net/http.kex
title: Net.HTTP
entities:
  - { kind: module, name: "Net.HTTP" }
---

# Net.HTTP

## module `Net.HTTP`

Buffered HTTP clients and responses, and a small server whose router tries routes in the order they were declared. Requests never follow redirects or retry on their own.

```kex
using Net.HTTP

let response = HTTP.get("https://example.test/").try
response.status.success?   # => true
```

To reuse connections and read statistics, open a client. It is a process, a `Server<Client>`, that lends its connections to the processes sending requests through it, and stops with the process that opened it:

```kex
let client = Client.open.try          # Server<Client>
let response = client.get("https://example.test/").try
client.close.try
```

A server listens on a URL; port 0 picks a free port:

```kex
let router = Router.build.get("/status", do |request, context|
  Response.text(200, "ok")
end)
let server = HTTP.start("http://127.0.0.1:0", router).try
IO.printLine("Listening on ${server.url}")   # Listening on http://127.0.0.1:58761
```



## record `Headers`

HTTP header fields in insertion order. Names compare case-insensitively, and a name may appear more than once.

Headers are a list of pairs, not a map, because some fields must repeat: two cookies are two `Set-Cookie` fields and cannot be joined into one (RFC 6265). The order of fields sharing a name is significant (RFC 9110), so it is kept too.

**Fields**

  - `entries` : [([String](../string.md#make-string), [String](../string.md#make-string))]

Implements [`Showable`](../showable.md#trait-showable), [`Inspectable`](../showable.md#trait-inspectable).

### Functions

#### `add`

```kex
add(name: String, value: String) -> Result<Headers, NetError>
```

Appends a field, keeping existing fields of the same name.

Adding a name that is already there gives a second field, which is how two `Set-Cookie` fields are sent. To replace a field, `remove` it first.

An invalid name, or a value with a line break such as `"a\r\nX: y"`, is a `Parse` error, which stops header injection.

**Parameters**

  - `name` — the field name
  - `value` — the field value

**Returns**: the extended fields, or `Parse`

**Examples**

_Two cookies on one response_

```kex
Headers.empty
  .add("Set-Cookie", "session=abc; HttpOnly").try
  .add("Set-Cookie", "theme=dark").try
```

_Replacing a field_

```kex
headers.remove("Content-Type").add("Content-Type", "application/json").try
```

#### `remove`

```kex
remove(name: String) -> Headers
```

Removes every field named `name`, ignoring case.

**Parameters**

  - `name` — the field name

**Examples**

_Stripping hop-by-hop state before forwarding_

```kex
let forwarded = incoming.remove("Connection")
```

#### `get`

```kex
get(name: String) -> String?
```

Returns the value of the first field named `name`, ignoring case, or `None`.

**Parameters**

  - `name` — the field name

**Examples**

_Selecting a response decoder_

```kex
let contentType = response.headers.get("Content-Type").or("application/octet-stream")
```

#### `getAll`

```kex
getAll(name: String) -> [String]
```

Returns the values of every field named `name`, in insertion order.

**Parameters**

  - `name` — the field name

**Examples**

_Preserving every Set-Cookie field_

```kex
let cookies = response.headers.getAll("Set-Cookie")
```

#### `showValue` (from Showable)

```kex
showValue -> String
```

Renders the fields, with authorization and cookie values shown as `***`.

#### `inspectValue` (from Inspectable)

```kex
inspectValue(colors: Bool) -> String
```

Renders the fields as `showValue` does, with credentials hidden.

### From [`Showable`](../showable.md#trait-showable)

  - [`to`](../showable.md#showable-to) — 

## record `Status`

A validated HTTP status code in `100..599`.

**Fields**

  - `code` : [Integer](../integer.md#make-integer)

### Functions

#### `informational?`

```kex
informational? -> Bool
```

Returns `true` for a `1xx` status.

**Returns**: whether the status is in `100..199`

#### `success?`

```kex
success? -> Bool
```

Returns `true` for a `2xx` status.

**Returns**: whether the status is in `200..299`

#### `redirect?`

```kex
redirect? -> Bool
```

Returns `true` for a `3xx` status.

**Returns**: whether the status is in `300..399`

#### `clientError?`

```kex
clientError? -> Bool
```

Returns `true` for a `4xx` status.

**Returns**: whether the status is in `400..499`

#### `serverError?`

```kex
serverError? -> Bool
```

Returns `true` for a `5xx` status.

**Returns**: whether the status is in `500..599`

## record `Response<B>`

An HTTP response: status, headers and a body of type `B`.

The `Response` builders take any Integer status, but HTTP carries only `100..599`. When a handler returns a response whose status is outside that range, the server sends `500 Internal Server Error` in its place. It does the same for a response it cannot send as it is: a bare `101`, a malformed header, or a body on a status that must not have one.

The server writes `Content-Length` and `Connection` itself, and leaves out those a handler sets, as it does `Transfer-Encoding`.

**Fields**

  - `status` : [Status](#record-net-http-status)
  - `headers` : [Headers](#record-net-http-headers)
  - `body` : [B](../units/data.md#constant-units-data-b)



## record `Request<B>`

An HTTP request: method, target, headers and a body of type `B`.

**Fields**

  - `method` : [String](../string.md#make-string)
  - `target` : URI.URI
  - `headers` : [Headers](#record-net-http-headers)
  - `body` : [B](../units/data.md#constant-units-data-b)



## record `RouteContext`

The named and wildcard captures of the matched route, already decoded.

Being decoded, a capture may hold `/` and `..`: `/user/a%2Fb` gives a `:name` of `a/b`, and a `*rest` wildcard can be `../../etc/passwd`. Never join one onto a directory yourself; `FS.Directory.within` answers the file only when it stays inside that directory. A request whose decoded capture holds a NUL byte is answered `400 Bad Request` before any handler runs.

**Fields**

  - `parameters` : [Map](../map.md#type-map)<[String](../string.md#make-string), [String](../string.md#make-string)> (optional)

### Functions

#### `parameter`

```kex
parameter(name: String) -> Result<String, NetError>
```

Returns the decoded value of a named or wildcard route capture.

**Parameters**

  - `name` — the capture name declared in the route

**Returns**: the capture, or `Parse` when absent

**Examples**

_Reading +:id+ from a +/users/:id+ route_

```kex
let id = context.parameter("id").try
```

## record `Context`

Per-request server context.

**Fields**

  - `route` : [RouteContext](#record-net-http-routecontext)



## type `Handler`

A route handler: a `foul` function from a `Request<Binary>` and its `Context` to a `Response<Binary>`. Being `foul`, it may read files, query a database or send messages.



## type `StreamingHandler`

A route handler that reads the request body as it arrives: a `foul` function from a `Request<Feed<Binary>>` and its `Context` to a `Response<Binary>`. Each element of the feed is the next chunk of the body, in order; the feed ends after the last byte the request declared. A route declared with `streaming: true` takes one (`Router.post` and the rest).



## record `Route`

One declared route.

**Fields**

  - `method` : [String](../string.md#make-string)
  - `path` : [String](../string.md#make-string)
  - `handler` : [Handler](#type-net-http-handler)
  - `maximumBodyBytes` : [Integer](../integer.md#make-integer)? (optional)
  - `streamingHandler` : [StreamingHandler](#type-net-http-streaminghandler)? (optional)
  - `streaming` : [Bool](../bool.md#make-bool) (optional)



## record `Router`

An HTTP router. The first declared route that matches a request handles it.

**Fields**

  - `routes` : [[Route](#record-net-http-route)] (optional)

### Functions

#### `route`

```kex
route(method: String, path: String, handler: StreamingHandler, streaming: Bool, maximumBodyBytes: Integer) -> Router
```

Adds a route for any HTTP method. Routes declared earlier win.

Use it for a method that has no function of its own. Paths may include named or wildcard captures, which the handler reads from `RouteContext`.

**Examples**

_Adding a custom method_

```kex
router.route("PURGE", "/cache/:key", ~purge)
```

#### `get`

```kex
get(path: String, handler: Handler, maximumBodyBytes: Integer) -> Router
```

Adds a GET route, which also answers HEAD requests unless a HEAD route is declared.

#### `head`

```kex
head(path: String, handler: Handler) -> Router
```

Adds a HEAD route, used in place of the GET route's automatic HEAD answer.

#### `options`

```kex
options(path: String, handler: Handler) -> Router
```

Adds an OPTIONS route, used in place of the generated OPTIONS answer.

#### `post`

```kex
post(path: String, handler: StreamingHandler, streaming: Bool, maximumBodyBytes: Integer) -> Router
```

Adds a POST route.

#### `put`

```kex
put(path: String, handler: StreamingHandler, streaming: Bool, maximumBodyBytes: Integer) -> Router
```

Adds a PUT route.

#### `patch`

```kex
patch(path: String, handler: StreamingHandler, streaming: Bool, maximumBodyBytes: Integer) -> Router
```

Adds a PATCH route.

#### `delete`

```kex
delete(path: String, handler: Handler) -> Router
```

Adds a DELETE route.

#### `limited`

```kex
limited(method: String, path: String, handler: Handler, maximumBodyBytes: Integer?) -> Router
```

#### `streamed`

```kex
streamed(method: String, path: String, handler: StreamingHandler, streaming: Bool, maximumBodyBytes: Integer?) -> Router
```

A streaming route's `handler` is never called: the server calls its `streamingHandler`.

## record `ShutdownReport`

What a graceful server shutdown did: requests completed, failed and forced down, and how long it took.

**Fields**

  - `completed` : [Integer](../integer.md#make-integer)
  - `failed` : [Integer](../integer.md#make-integer)
  - `forced` : [Integer](../integer.md#make-integer)
  - `elapsed` : Duration



## record `ServerOptions`

Server limits: concurrent handlers, the accept backlog, the default grace period on shutdown, and the request body limit.

**Fields**

  - `maximumHandlers` : [Integer](../integer.md#make-integer) (optional)
  - `backlog` : [Integer](../integer.md#make-integer) (optional)
  - `gracefulShutdown` : Duration (optional)
  - `maximumBodyBytes` : [Integer](../integer.md#make-integer) (optional)
  - `headerTimeout` : Duration (optional)



## record `RequestOptions`

How long one client request may take, and how large a response it accepts.

A request over a size limit is a `Limit` error, and one over a time limit a `Timeout`.

**Examples**

_A link preview: a short deadline and a small answer_

```kex
RequestOptions { timeout: 2.second, maximumBodyBytes: 262144 }
```

**Fields**

  - `connectTimeout` : Duration (optional)
  - `timeout` : Duration (optional)
  - `maximumBodyBytes` : [Integer](../integer.md#make-integer) (optional)
  - `maximumHeaderBytes` : [Integer](../integer.md#make-integer) (optional)



## record `PoolOptions`

HTTP connection-pool bounds and idle lifetime.

**Fields**

  - `perOrigin` : [Integer](../integer.md#make-integer) (optional)
  - `total` : [Integer](../integer.md#make-integer) (optional)
  - `queuedRequests` : [Integer](../integer.md#make-integer) (optional)
  - `idleExpiry` : Duration (optional)



## record `ClientOptions`

Options owned by an explicit HTTP client.

**Fields**

  - `pool` : [PoolOptions](#record-net-http-pooloptions) (optional)
  - `request` : [RequestOptions](#record-net-http-requestoptions) (optional)



## record `ClientStatistics`

A client's open pooled connections, and how many requests it has made and how many reused a connection.

**Fields**

  - `openConnections` : [Integer](../integer.md#make-integer)
  - `requests` : [Integer](../integer.md#make-integer)
  - `reusedConnections` : [Integer](../integer.md#make-integer)



## record `ClientCloseReport`

Resources released by `Client.close`.

**Fields**

  - `closedConnections` : [Integer](../integer.md#make-integer)



## record `Client`

An HTTP client: a process holding a pool of open connections, which it lends to the requests sent through it. `Client.open` starts one and returns its `Server<Client>`.

A request runs in the process that sends it. The client lends that process an idle connection to the request's origin, or room to open a new one, and takes the connection back once the response has been read. Requests from several processes therefore run at the same time, up to `PoolOptions.perOrigin` connections to one origin and `PoolOptions.total` in all; past that a request waits for a connection, and past `PoolOptions.queuedRequests` waiting it fails with `Limit`.

The client is a `serving` server, started as `Process.spawn` starts one: linked to the process that opened it, and stopping when that process ends, so a client is never left running with nobody to use it. `link`, `monitor`, `alive?` and `watch` work on it as on any server, and a supervisor keeps one running under the name of its type:

```kex
Supervisor.start(restart: :only_crashed) do
  Supervisor.register(Client)   # a client with the default options
end
Server.of(Client).get("https://example.test/")
```

The fields are the pool's own bookkeeping: open a client with `Client.open`, and read it through `statistics`.

**Fields**

  - `options` : ClientOptions (optional)
  - `idle` : [[IdleConnection](#record-net-http-idleconnection)] (optional)
  - `loans` : [Map](../map.md#type-map)<[Integer](../integer.md#make-integer), [Loan](#record-net-http-loan)> (optional)
  - `waiting` : [[Borrower](#record-net-http-borrower)] (optional)
  - `lent` : [Integer](../integer.md#make-integer) (optional)
  - `requests` : [Integer](../integer.md#make-integer) (optional)
  - `reused` : [Integer](../integer.md#make-integer) (optional)

### Functions

#### `stopping` (foul)

```kex
stopping
```

A client stopping for any reason closes the connections it holds.

#### `lend` (foul)

```kex
lend(origin: String, sent: Integer, limits: RequestOptions?) -> Reply<Lease>
```

Lends a connection for a request to `origin`, at once or when one is free. `sent` is when the request was made, in monotonic milliseconds, and `limits` its own options, `None` for the client's.

#### `giveBack` (foul)

```kex
giveBack(loan: Integer, connection: PooledConnection?)
```

Takes back the connection of `loan`: `Just` the connection when it can serve another request, `None` when it was closed or never opened.

#### `expire` (foul)

```kex
expire
```

Answers the requests that waited past their deadline.

#### `poolStatistics`

```kex
poolStatistics -> ClientStatistics
```

The client's open connections and request counts.

#### `closePool` (foul)

```kex
closePool -> Reply<ClientCloseReport>
```

Closes the idle connections and stops the client.

#### `admit` (foul)

```kex
admit(server: Server<Client>) -> Client
```

Closes the idle connections past their lifetime, then lends what it can to the waiting requests, in order. A request past its deadline is answered `Late`.

#### `serve` (foul)

```kex
serve(server: Server<Client>, borrower: Borrower, now: Integer) -> Client
```

Lends `borrower` an idle connection to its origin, or room to open one, or keeps it waiting.

#### `lendTo` (foul)

```kex
lendTo(server: Server<Client>, borrower: Borrower, connection: PooledConnection?) -> Client
```

Lends `connection` (`None`: room to open one) to `borrower`, watching it so the loan comes back if the borrowing process ends first.

#### `idleLifetime`

```kex
idleLifetime -> Integer
```

How long a connection may stay idle, in milliseconds.

## type `PooledConnection`

An open connection of a client's pool. The client and the request it is lent to are the only ones that use it.



## record `IdleConnection`

A pooled connection no request is using: its origin, and since when, in monotonic milliseconds.

**Fields**

  - `origin` : [String](../string.md#make-string)
  - `connection` : [PooledConnection](#type-net-http-pooledconnection)
  - `since` : [Integer](../integer.md#make-integer)



## record `Loan`

A connection lent to a request: its origin, and the watch that gives it back when the borrowing process ends without returning it.

**Fields**

  - `origin` : [String](../string.md#make-string)
  - `watch` : [Watch](../process.md#type-watch)



## record `Borrower`

A request waiting for a connection to `origin` until `deadline`, in monotonic milliseconds.

**Fields**

  - `origin` : [String](../string.md#make-string)
  - `deadline` : [Integer](../integer.md#make-integer)
  - `options` : [RequestOptions](#record-net-http-requestoptions)
  - `sender` : [Sender](../process.md#type-sender)<[Lease](#type-net-http-lease)>



## record `Grant`

What a client lends a request: the loan to give back, the idle connection to use (`None`: open one), and the limits the request runs under.

**Fields**

  - `loan` : [Integer](../integer.md#make-integer)
  - `connection` : [PooledConnection](#type-net-http-pooledconnection)?
  - `options` : [RequestOptions](#record-net-http-requestoptions)



## type `Lease`

A client's answer to a request asking for a connection: one (`Granted`), none because too many requests are waiting already (`Overloaded`), or none before the request's deadline (`Late`).

**Variants**

  - `Granted(Grant)`
  - `Overloaded`
  - `Late`



## module `Net.HTTP.Headers`

Builds and parses validated `Headers`.

### `empty` (constant)

```kex
empty : Headers
```

Returns a field collection with no entries.

**Examples**

_Building request headers_

```kex
Headers.empty
  .add("Accept", "application/json").try
  .add("User-Agent", "inventory-sync/1.0").try
```



### `from`

```kex
from(entries: [(String, String)]) -> Result<Headers, NetError>
from(entries: Map<String, String>) -> Result<Headers, NetError>
```

Builds headers from name-value pairs, validating each one.

Repeated names stay as separate fields, in order. An invalid name, or a value containing a line break, is a `Parse` error, so a value cannot inject extra header lines.

**Parameters**

  - `entries` — the fields, in order

**Returns**: validated fields, or `Parse`

**Examples**

_Forwarding an explicitly selected set of request headers_

```kex
Headers.from([
  ("Accept", "application/json"),
  ("X-Request-ID", requestId)
]).try
```

### `parse`

```kex
parse(text: String) -> Result<Headers, NetError>
```

Parses CRLF- or LF-separated header fields.

Use it when headers arrive as text. To build headers in code, use `from` and `add`.

**Parameters**

  - `text` — the header block

**Returns**: fields in source order, or `Parse`

**Examples**

_Parsing headers captured from a diagnostic fixture_

```kex
Headers.parse("Content-Type: text/plain\r\nX-Trace: abc\r\n").try
```

## module `Net.HTTP.Status`

Builds a validated `Status` from a number.

### `of`

```kex
of(code: Integer) -> Result<Status, NetError>
```

Returns the status for `code`, or a `Parse` error outside `100..599`.

**Parameters**

  - `code` — a status in `100..599`

**Returns**: the status, or `Parse`

**Examples**

_Validating a configurable health-check success code_

```kex
let code = ENV.get("HEALTH_STATUS").to(Integer).or(204)
let expected = Status.of(code).try
```

## module `Net.HTTP.Response`

Builds the responses a route handler returns.

### `binary` (foul)

```kex
binary(status: Integer, body: Binary, headers: Headers) -> Response<Binary>
```

Builds a response with a binary body and the given headers.

**Examples**

_Returning a downloaded file without decoding it as text_

```kex
Response.binary(200, archive, Headers.empty.add("Content-Type", "application/zip").try)
```

### `text` (foul)

```kex
text(status: Integer, body: String) -> Response<Binary>
```

Builds a UTF-8 text response with a `text/plain` content type.

**Examples**

_A small health endpoint_

```kex
Response.text(200, "ok")
```

### `empty` (foul)

```kex
empty(status: Integer) -> Response<Binary>
```

Builds a response with an empty body.

**Examples**

_A successful DELETE endpoint_

```kex
Response.empty(204)
```

## module `Net.HTTP.Router`

Starts a route declaration chain.

### `build` (constant)

```kex
build : Router
```

Returns a router with no routes, to declare routes on.

**Examples**

_Build a health endpoint_

```kex
Router.build.get("/health", do |request, context|
  Response.text(200, "ok")
end)
```



## module `Net.HTTP.Server`

Starts, watches and stops HTTP servers.

### `start` (foul)

```kex
start(endpoint: Net.Socket.TCP.Endpoint, router: Router, options: ServerOptions) -> Result<Running, NetError>
```

Starts a server on a TCP endpoint with the default `ServerOptions` and returns at once.

The handle owns the listener and the running handlers. Use `start` when the process has other work to do, and `serve` when serving HTTP is all it does. `HTTP.start` does the same from a URL such as `"http://127.0.0.1:8080"`.

**Examples**

```kex
let router = Router.build.get("/health", do |request, context|
  Response.text(200, "ok")
end)
let endpoint = Net.Socket.TCP.Endpoint.loopback(Net.Port.from(0).try)
let server = Server.start(endpoint, router).try
Server.stop(server).try
```

### `serve` (foul)

```kex
serve(endpoint: Net.Socket.TCP.Endpoint, router: Router, options: ServerOptions) -> Result<Void, NetError>
```

Starts a server with the default options and blocks until it stops.

### `stop` (foul)

```kex
stop(server: Running, grace: Duration) -> Result<ShutdownReport, NetError>
```

Stops the server gracefully, with the grace period from its `ServerOptions`.

The server stops accepting requests, and handlers already running get the grace period to finish. The report counts what completed and what was forced down.

**Examples**

_Shutting down from an application lifecycle hook_

```kex
let report = Server.stop(server).try
IO.printLine("closed after ${report.completed} requests")
```

### `join` (foul)

```kex
join(server: Running) -> Result<Void, NetError>
```

Waits until the server stops.

### `running?` (foul)

```kex
running?(server: Running) -> Bool
```

Returns `true` while the server is running.

**Returns**: whether the server is still running

### `localAddress` (foul)

```kex
localAddress(server: Running) -> Net.Socket.TCP.Endpoint
```

Returns the address the server is bound to, with the actual port when the operating system picked it.

**Returns**: the bound address

**Examples**

_Publishing the actual address of a test server_

```kex
IO.printLine("test server on ${server.localAddress}")   # test server on 127.0.0.1:58761
```

### `url` (foul)

```kex
url(server: Running) -> URI.URL
```

Returns the URL the server answers on: `http://`, the address it is bound to and the actual port when the operating system picked it. It has no path, so append one to make a request.

A server listening on every interface (`0.0.0.0`) answers on that address too; a client on this machine can reach it on `127.0.0.1`.

**Returns**: the server's URL, such as `http://127.0.0.1:58761`

**Examples**

_Printing where a server started on port 0 listens_

```kex
let server = HTTP.start("http://127.0.0.1:0", router).try
IO.printLine("Listening on ${server.url}")   # Listening on http://127.0.0.1:58761
```

_Requesting a route from the server_

```kex
HTTP.get("${server.url}/health").try
```

## type `Running`

A handle to a server running in the background. It is `Linkable`: its process belongs to the process that started it, and the server stops when that process ends.



## type `Net.HTTP.Server.Running`

Implements [`Linkable`](../process.md#trait-linkable).

### `process` (from Linkable)

```kex
process -> Process<Any>
```

The process running the server: it owns the listener and the handlers. It belongs to the process that started the server, and stops the server when that process ends.

### From [`Linkable`](../process.md#trait-linkable)

  - [`link`](../process.md#linkable-link) — Links the calling process to this value's process: if either exits abnormally, the other exits too.
  - [`unlink`](../process.md#linkable-unlink) — Removes the link between the calling process and this value's process.
  - [`monitor`](../process.md#linkable-monitor) — Starts monitoring this value's process; the caller is told when it exits.
  - [`alive?`](../process.md#linkable-alive?) — Returns `true` while this value's process is running.

## module `Net.HTTP.Client`

Starts HTTP clients.

### `open` (foul)

```kex
open -> Result<Server<Client>, NetError>
open(options: ClientOptions) -> Result<Server<Client>, NetError>
```

Starts a client with the default `ClientOptions`.

The client is a process linked to the caller, and it stops when the caller ends. Send related requests through one client so they reuse its connections, from as many processes as need it.

**Examples**

_Fetching several pages through one connection pool_

```kex
let client = Client.open.try
let first = client.get("https://api.example.com/items?page=1").try
let second = client.get("https://api.example.com/items?page=2").try
client.close.try
```

## extends `Server<Client>`

More functions for [`Server`](../process.md#record-server), added by this module.

### `request` (foul)

```kex
request(method: String, url: String, headers: Headers, body: Binary, options: RequestOptions) -> Result<Response<Binary>, NetError>
```

Sends a request and reads the whole response.

The request runs in the calling process, on a connection the client lends it, so requests from several processes run at the same time. Redirects are not followed and failures are not retried; a redirect comes back as a `3xx` response for you to act on.

**Examples**

_Sending JSON with an idempotency key_

```kex
let headers = Headers.empty
  .add("Content-Type", "application/json").try
  .add("Idempotency-Key", requestId).try
client.request("POST", url, headers, JSON.stringify(order).to(Binary).try)
```

### `get` (foul)

```kex
get(url: String) -> Result<Response<Binary>, NetError>
```

Sends a GET request.

### `post` (foul)

```kex
post(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a POST request with a binary body.

### `put` (foul)

```kex
put(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a PUT request with a binary body.

### `patch` (foul)

```kex
patch(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a PATCH request with a binary body.

### `delete` (foul)

```kex
delete(url: String) -> Result<Response<Binary>, NetError>
```

Sends a DELETE request with an empty body.

### `head` (foul)

```kex
head(url: String) -> Result<Response<Binary>, NetError>
```

Sends a HEAD request; the returned body is empty.

### `options` (foul)

```kex
options(url: String) -> Result<Response<Binary>, NetError>
```

Sends an OPTIONS request.

### `statistics` (foul)

```kex
statistics -> ClientStatistics
```

Returns the client's open connections, idle and lent, and its request counts. A client that has stopped answers zeros.

**Returns**: current pool and lifetime request counters

**Examples**

_Emitting client-pool diagnostics_

```kex
let stats = client.statistics
IO.printLine("HTTP reuse: ${stats.reusedConnections}/${stats.requests}")
```

### `close` (foul)

```kex
close -> Result<ClientCloseReport, NetError>
```

Closes the client's idle connections and stops it.

Requests still running finish, and their connections close after them. Later requests fail with `Closed`. Closing twice is not an error.

## module `Net.HTTP.HTTP`

One-off HTTP requests, each through its own short-lived client, and servers started from a URL. Use `Client` for a service that makes repeated calls.

### `start` (foul)

```kex
start(url: String, router: Router, options: ServerOptions) -> Result<Server.Running, NetError>
```

Starts a server on `url` with the default `ServerOptions` and returns at once.

The URL names where to listen: `http://`, a numeric address or `localhost`, and a port. Port 0 asks the operating system for a free port; `url` on the running server tells which one it got. Anything else in the URL is a `Parse` error: another scheme, a missing host or port, a user name, a path other than `/`, a query or a fragment. Use `start` when the process has other work to do, and `serve` when serving HTTP is all it does.

**Parameters**

  - `url` — where to listen, such as `"http://127.0.0.1:8080"`
  - `router` — the routes to answer

**Returns**: the running server, or why it could not start

**Examples**

_A server on a free port, for a test_

```kex
let router = Router.build.get("/status", do |request, context|
  Response.text(200, "ok")
end)
let server = HTTP.start("http://127.0.0.1:0", router).try
IO.printLine("Listening on ${server.url}")   # Listening on http://127.0.0.1:58761
server.stop.try
```

### `serve` (foul)

```kex
serve(url: String, router: Router, options: ServerOptions) -> Result<Void, NetError>
```

Starts a server on `url` with the default `ServerOptions` and blocks until it stops.

The URL is read as `start` reads it.

**Examples**

_A service whose only work is answering HTTP_

```kex
HTTP.serve("http://0.0.0.0:8080", router).try
```

### `request` (foul)

```kex
request(method: String, url: String, headers: Headers = …, body: Binary = …) -> Result<Response<Binary>, NetError>
request(method: String, url: String, headers: Headers, body: Binary, options: RequestOptions) -> Result<Response<Binary>, NetError>
```

Sends a request and reads the whole response, without following redirects or retrying.

Each call opens and closes its own client, which suits scripts and occasional requests. A service making repeated calls should use `Client`.

**Parameters**

  - `method` — the HTTP method, such as `"GET"`
  - `url` — the URL to request
  - `headers` — the request headers, empty by default
  - `body` — the request body, empty by default

**Examples**

_A one-off authenticated request in a command-line tool_

```kex
let headers = Headers.empty.add("Authorization", "Bearer ${token}").try
HTTP.request("GET", url, headers).try
```

### `get` (foul)

```kex
get(url: String) -> Result<Response<Binary>, NetError>
```

Sends a one-off GET request.

**Examples**

```kex
HTTP.get("https://example.test/").try
```

### `delete` (foul)

```kex
delete(url: String) -> Result<Response<Binary>, NetError>
```

Sends a one-off DELETE request with an empty body.

### `head` (foul)

```kex
head(url: String) -> Result<Response<Binary>, NetError>
```

Sends a one-off HEAD request; the response body is empty.

### `options` (foul)

```kex
options(url: String) -> Result<Response<Binary>, NetError>
```

Sends a one-off OPTIONS request.

### `post` (foul)

```kex
post(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a one-off POST request with a binary body.

### `put` (foul)

```kex
put(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a one-off PUT request with a binary body.

### `patch` (foul)

```kex
patch(url: String, body: Binary) -> Result<Response<Binary>, NetError>
```

Sends a one-off PATCH request with a binary body.
