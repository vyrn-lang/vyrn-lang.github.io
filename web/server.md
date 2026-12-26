# A web server

One function from a request to a response. Run it, test it without a network, and build it as one file.

## Hello

```vyrn
// A server is one function from a request to a response, so a test or `demo`
// can call it with no network.
import { Request, Response } from "std/message"

fn handle(req: Request) -> Response {
    if req.path == "/" {
        return Response.text(200, "text/plain", "hello")
    }
    if req.path.startsWith("/greet/") {
        let name = req.path.substring(7, req.path.byteLength)
        return Response.text(200, "text/plain", "hello, \{name}")
    }
    return Response.text(404, "text/plain", "no page at \{req.path}")
}

fn get(path: String) -> String {
    let r = handle(Request { method: "GET", path: path.copy(), headers: [:], body: [] })
    return "\{r.status} \{r.bodyText() ?? ""}"
}

export fn demo() -> String {
    return String.join([get("/"), get("/greet/Ada"), get("/nope")], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
200 hello
200 hello, Ada
404 no page at /nope
```

A file with a `handle` function is a server. Start it:

```
vyrn serve site/guide/webhello.vyrn
```

It listens on `http://localhost:8080`, and `--port 3000` changes that. `handle` is an ordinary function, so a test calls it with a `Request` and needs no network. `demo` above does that.

## The request

- `req.method` and `req.path` are text. The part after `?` belongs to the path.
- `req.headers["accept"]` reads a header. The names are in lower case.
- `req.body` is bytes, and `req.bodyText()` is `None` when they are not text.

## The response

`Response.text(status, type, body)` answers with text and `Response.bytes` with anything else. `.with(name, value)` adds a header. A header value that would break the response, such as one with a line end in it, is refused.

## JSON in and out

```vyrn
// A small JSON API. The body's type carries its rules, so a bad body is
// answered with every problem in it.
import { Request, Response } from "std/message"

type NewNote = { text: String where value.byteLength > 0 && value.byteLength <= 80 }

type Note = { id: Int64, text: String }

let mut notes: Array<Note> = []

fn add(body: String) -> Response {
    return match fromJson<NewNote>(body) {
        Valid(n) => stored(n.text),
        Invalid(issues) => Response.text(422, "application/json", toJson(issues)),
    }
}

fn stored(text: String) -> Response {
    let note = Note { id: notes.length + 1, text: text.copy() }
    let body = toJson(note)
    notes.push(note)
    return Response.text(201, "application/json", body)
}

fn handle(req: Request) -> Response {
    if req.path != "/notes" {
        return Response.text(404, "text/plain", "no such page")
    }
    if req.method == "POST" {
        return add(req.bodyText() ?? "")
    }
    return Response.text(200, "application/json", toJson(notes))
}

fn send(method: String, body: String) -> String {
    let r = handle(Request { method: method.copy(), path: "/notes", headers: [:], body: bytes(body) })
    return "\{method} \{r.status} \{r.bodyText() ?? ""}"
}

export fn demo() -> String {
    return String.join([send("POST", "{\"text\":\"buy milk\"}"), send("POST", "{\"text\":\"\"}"), send("GET", "")], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
POST 201 {"id":2,"text":"buy milk"}
POST 422 [{"key":"validate","path":"text","message":"validation failed for `NewNote.text`"}]
GET 200 [{"id":1,"text":"buy milk"},{"id":2,"text":"buy milk"}]
```

The rules are in the type of the body, and `fromJson` checks every one. A bad request gets status 422 and a list of problems with the field each belongs to.

`notes` is module state, which lives as long as the server. One instance answers every request, so it needs no lock.

## Cookies

```vyrn
// A cookie counts one visitor's visits.
import { cookie, cookies } from "std/cookies"
import { Request, Response } from "std/message"

fn handle(req: Request) -> Response {
    let sent = cookies(req)
    let seen = Int64.parse(sent["visits"] ?? "0") ?? 0
    let next = cookie("visits", "\{seen + 1}").lasting(3600)
    return Response.text(200, "text/plain", "visit \{seen + 1}").with("Set-Cookie", next.line())
}

export fn demo() -> String {
    let first = handle(Request { method: "GET", path: "/", headers: [:], body: [] })
    let again = handle(Request { method: "GET", path: "/", headers: ["cookie": "visits=1"], body: [] })
    return String.join([first.bodyText() ?? "", first.header("Set-Cookie") ?? "", again.bodyText() ?? ""], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
visit 1
visits=1; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
visit 2
```

`cookie` picks the safe settings: scripts cannot read it, and it is sent over HTTPS only. Change a field for anything else. The rest is in [std/cookies](https://vyrn-lang.github.io/docs/std/cookies.html).

## Waiting

A handler can wait for a timer or for another server with `await`, and other requests are answered meanwhile. Module state may change during the wait. [Waiting and tasks](https://vyrn-lang.github.io/guide/tasks.html) has the rules.

```vyrn
import { fetchText } from "std/fetch"

fn handle(req: Request) -> Response {
    return match await fetchText("https://example.com/") {
        Ok(page) => Response.text(200, "text/html", page),
        Err(_) => Response.text(502, "text/plain", "no answer"),
    }
}
```

If a handler traps, that request gets a 500 and the server runs on.

## Ship it

`vyrn build app.vyrn -o app` makes one native file, with nothing to install beside it. The server above is about 220 KB. Start it with the address it should listen on:

```
./app --port 8080 --host 0.0.0.0
```

Without `--host` it answers this machine only. To start the server from your own `main`, call `await serve(handle, Listen { host: "0.0.0.0", port: 8080 })` from [std/serve](https://vyrn-lang.github.io/docs/std/serve.html).

It speaks plain HTTP/1.1. Put a proxy such as Caddy or nginx in front for HTTPS.

---

From https://vyrn-lang.github.io/web/server.html — generated by `site/export.vyrn` from the Vyrn repository.
