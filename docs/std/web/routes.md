# std/web/routes

The REST projection: hand-written routes over the same
procedures the derived RPC surface reflects on. A projection is opt-in,
because a path like `GET /pastes/{id}` is API design that reflection cannot
derive:

```vyrn
// pastes.http.vyrn
import { http, Route, GET, POST } from "std/web/routes"
import { recent, byId, create } from http("./pastes")

export fn routes() -> Array<Route> {
    return [GET(recent("/")), GET(byId("/{id}")), POST(create("/"))]
}
```

The chain is value-level: every call takes a `Route` and returns a `Route`,
so the type never widens. The pattern sits in the procedure's own parameter
slot, whose generated type admits only the placeholders the input record has
fields for, so `byId("/{ID}")` is a checker error at the call site. A generic
`GET(pattern, proc)` could not do that: a type parameter cannot name a type to
`fromJson`.

## Handler

`type`, at line 50.

```vyrn
type Handler = fn(Request, Map<String, String>) -> Option<Response>
```

What a mounted route runs: the request and the placeholder bindings. `None`
declines, and `mount` tries the next group.

## Surface

`type`, at line 54.

```vyrn
type Surface = fn(Request) -> Option<Response>
```

A whole mounted subsystem, such as `rpcHandle` or a page router. A prefix
binds no placeholders, so it takes only the request.

## IsMissing

`type`, at line 58.

```vyrn
type IsMissing = fn(String) -> Bool
```

Whether an `Err` payload is the absence this resource is named after. A
`String`, because `Route` erases the procedure's error type.

## Route

`type`, at line 68.

```vyrn
type Route = {
    method: String,
    pattern: String,
    prefix: Bool,
    run: Handler,
    whole: Surface,
    derived: String,
    // `Cache-Control: max-age=N` (`cacheFor`). Here and below, `None` leaves the
    // handler's answer as it is.
    maxAge: Option<Duration>,
    // Whether to compute an `ETag` and answer conditionals with it (`etag`).
    validator: Bool,
    // The response field carrying epoch millis for `Last-Modified`.
    modified: Option<String>,
    // The `Vary` header this route forces.
    varyOn: Option<String>,
    // A success status that replaces the handler's (`status`).
    ok: Option<Int64>,
    // A `Location` template like `/pastes/{id}` (`createdAt`).
    location: Option<String>,
    // Which `Err` payloads mean 404 (`notFoundWhen`).
    missing: IsMissing,
}
```

One route: a method, a full path pattern (base + sub-path), what runs, and
the `derived` policy line the diagnostics quote. `prefix` marks a subsystem
mounted under `pattern` and selects whether `mount` calls `run` or `whole`.
`method` is `""` until a method constructor sets it; `mount` traps on that.

Two fn fields, not one plus an adapting closure: an adapter would allocate a
capture block per subsystem and add a dispatch per request. The policy fields
are flat rather than a nested record, so no `fn` value sits one record deeper.

## GET

`fn`, at line 143.

```vyrn
fn GET(r: consume Route) -> Route
```

Sets the route's method; `POST`, `PUT`, `PATCH` and `DELETE` are the same
with their verb. Uppercase, because the five verbs are HTTP's own spelling.

## POST

`fn`, at line 147.

```vyrn
fn POST(r: consume Route) -> Route
```

## PUT

`fn`, at line 151.

```vyrn
fn PUT(r: consume Route) -> Route
```

## PATCH

`fn`, at line 155.

```vyrn
fn PATCH(r: consume Route) -> Route
```

## DELETE

`fn`, at line 159.

```vyrn
fn DELETE(r: consume Route) -> Route
```

## surface

`fn`, at line 172.

```vyrn
fn surface(prefix: String, run: consume Surface) -> Route
```

A whole subsystem mounted under `prefix`, such as the RPC surface or a page
router, in the `handle` shape.

## Route.cacheFor

`fn`, at line 190.

```vyrn
fn cacheFor(consume self, time: Duration) -> Route
```

`Cache-Control: max-age=N` on a successful answer. Neither `public`, which
would let a shared cache store a credentialed response (RFC 9111 section
3.5), nor `private`, which would stop a CDN caching the anonymous GET.

## Route.etag

`fn`, at line 201.

```vyrn
fn etag(consume self) -> Route
```

A strong `ETag`, and `If-None-Match` answered with 304. The tag is
`FNV-1a-64(contentType + "\n" + body)` in hex: the representation, so two
`Vary` variants differ, and content only, so every process emits the same
tag. A 64-bit collision serves a 304 for content the client lacks.

## Route.lastModified

`fn`, at line 210.

```vyrn
fn lastModified(consume self, field: String) -> Route
```

`Last-Modified` from the named epoch-millis field, and `If-Modified-Since`
answered with 304. A missing field writes no header rather than trapping.

## Route.vary

`fn`, at line 218.

```vyrn
fn vary(consume self, headers: String) -> Route
```

The `Vary` header, in place of the handler's.

## Route.status

`fn`, at line 227.

```vyrn
fn status(consume self, code: Int64) -> Route
```

The status a successful answer carries, such as 202. An error keeps its
own status.

## Route.createdAt

`fn`, at line 238.

```vyrn
fn createdAt(consume self, template: String) -> Route
```

`201 Created` with a `Location` built from the response: `"/pastes/{id}"`
takes `{id}` from the created object's `id` field. A template, because a
closure over the output type would make `Route` generic. An unknown
`{name}` stays verbatim in the URL.

## Route.notFoundWhen

`fn`, at line 247.

```vyrn
fn notFoundWhen(consume self, isMissing: IsMissing) -> Route
```

Which `Err` payloads are an absence: `.notFoundWhen(|why| why == "no such
paste")` makes that error a 404, and every other `Err` stays a 200.

## Opens

`type`, at line 258.

```vyrn
type Opens = fn(Request, Map<String, String>, Int64)
```

Opens the stream a mounted feed answers with, and hands it to the server.
`std/web/live-routes` makes one of a feed, so a program that streams nothing loads no
module that does.

## Live

`type`, at line 263.

```vyrn
type Live = {
    pattern: String,
    opens: Opens,
    // `retry: N`, written before the first frame (`retryAfter`).
    retry: Option<Duration>,
    // Whether `Last-Event-ID` seeds the producer (`resumable`).
    resume: Bool,
    export derived: String,
}
```

A mounted event stream. Not a `Route`: each policy of a `Route` describes a
response that exists all at once, and one meaningless to a transport is
absent from it.

## httpEvents

`fn`, at line 276.

```vyrn
fn httpEvents(pattern: String, opens: consume Opens) -> Live
```

An event stream at `pattern`, which `opens` starts; `std/web/live-routes`'s `sse` is the
one to call. The pattern is an argument: a feed takes the request, not a
record, so there are no fields to check the placeholders against.

## Live.retryAfter

`fn`, at line 292.

```vyrn
fn retryAfter(consume self, time: Duration) -> Live
```

`retry: N` before the first frame. A producer cannot say "nothing yet",
so a feed that catches up ends and the client returns `time` later: this is
the poll interval.

## Live.resumable

`fn`, at line 302.

```vyrn
fn resumable(consume self) -> Live
```

`Last-Event-ID` becomes the producer's seed, so the feed resumes where the
client left off. Write the cursor as each frame's `id`. Without
it the seed is `0`.

## event

`fn`, at line 315.

```vyrn
fn event(id: String, name: String, data: String) -> String
```

One SSE frame: `id:`, `event:`, the `data:` lines and the closing blank line.
An empty `id` or `name` writes no field. CR, LF and CRLF all end a line, so no
argument may end one: `data` splits at every break into further `data:`
lines, and `id` and `name` lose their CR, LF and NUL bytes, so an untrusted id
cannot inject an event, and a browser keeps the id: it drops one that holds a NUL.

## SocketRoute

`type`, at line 342.

```vyrn
type SocketRoute = {
    pattern: String,
    opens: Opens,
    // The close code the server sends when the function returns (`closeCode`); 1000 is
    // normal closure.
    closing: CloseCode,
    // Echoed as `Sec-WebSocket-Protocol` only when the client offered it
    // (`subprotocol`).
    subproto: Option<String>,
    // The largest payload per frame; longer ones fragment (`maxFrame`).
    fragment: Option<Int64>,
    export derived: String,
}
```

A mounted WebSocket; not a `Route`. `std/web/server` asks a client that is silent
for 30 seconds for a sign of life.

## httpSocket

`fn`, at line 358.

```vyrn
fn httpSocket(pattern: String, opens: consume Opens) -> SocketRoute
```

A WebSocket at `pattern`, which `opens` starts; `std/web/live-routes`'s `ws` is the one
to call.

## SocketRoute.closeCode

`fn`, at line 371.

```vyrn
fn closeCode(consume self, code: CloseCode) -> SocketRoute
```

## SocketRoute.subprotocol

`fn`, at line 378.

```vyrn
fn subprotocol(consume self, name: String) -> SocketRoute
```

## SocketRoute.maxFrame

`fn`, at line 385.

```vyrn
fn maxFrame(consume self, size: Int64 where value > 0) -> SocketRoute
```

## mount

`fn`, at line 492.

```vyrn
fn mount(
    req: Request,
    groups: Array<Array<Route>>,
    live: Array<Live>,
    sockets: Array<SocketRoute>,
) -> Option<Response>
```

Resolves `req` against the mounted groups, in order; the first match wins.
A route that an earlier group, stream or socket already answers traps.
The audit runs once per process, so `vyrn serve` reports it at startup; an
app that changes its groups between requests is outside it. Streams and
sockets are separate lists, because Vyrn has no sum over two record types.

## http

`fn`, at line 1218.

```vyrn
gen fn http(module: String) -> Code
```

The REST projection of one procedure module: a placeholder-checked
constructor per procedure, under the base path its stem derives.

## mountedRows

`fn`, at line 1355.

```vyrn
fn mountedRows(
    groups: Array<Array<Route>>,
    live: Array<Live>,
    sockets: Array<SocketRoute>,
) -> String
```

Every `derived` row a `mount(..)` argument list carries, one per line, for
`vyrn routes`. The first word is the kind: `SSE`, `WS`, `*` for a subsystem,
or the HTTP method of a route, whose third word is its procedure.

---

From https://vyrn-lang.github.io/docs/std/web/routes.html — generated by `site/export.vyrn` from the Vyrn repository.
