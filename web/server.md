# A web server

A function from a request to a response: run it, read forms and cookies, test it, and build it as one file.

## Hello

A server is a function from a request to a response:

Each request is one call of `handle`

1. Browser (`GET /greet/Ada`)
2. `Request` to `handle(req)` (your function)
3. `Response` to Browser (`hello, Ada`)

```vyrn
import { Request, Response } from "std/http"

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
```

1. `fn handle` `vyrn serve` calls it for each request.
2. `"hello, ` The status, the content type and the body.
3. `404` The answer for every other path.

Start it on `http://localhost:8080`, or on another port with `--port 3000`:

```sh
vyrn serve site/guide/webhello.vyrn
```

```console
$ curl localhost:8080/greet/Ada
hello, Ada
```

## The request

`handle` reads the request through these members:

| Expression | Value |
| --- | --- |
| `req.method` | `"GET"`, `"POST"` and so on |
| `req.path` | the path, `/search` for `/search?q=tea` |
| `req.query` | the text after the `?`, here `q=tea`, or `""` if there is none |
| `req.header("accept")` | a header as an `Option<String>` |
| `req.body` | the body as bytes |
| `req.bodyText()` | the body as text, or `None` if it is not UTF-8 |

A path arrives in one spelling, and the routers of `std/web` match it exactly:

- `/%61dmin` arrives as `/admin`.
- `/admin/` and `//admin` are other paths than `/admin`. A router with the page `/admin` answers 404 for them.

This check protects a page and the pages below it:

```vyrn
import { pages } from "std/web/pages"
import { route } from pages("./pages")
import { Request, Response } from "std/http"

fn handle(req: Request) -> Response {
    if req.path == "/admin" || req.path.startsWith("/admin/") {
        return Response.text(403, "text/plain", "forbidden")
    }
    return route(req)
}
```

## The response

A response has a status, a content type and a body. `with` adds a header, for example to send the browser to another address:

```vyrn
import { Request, Response } from "std/http"

fn handle(req: Request) -> Response {
    if req.path == "/" {
        return Response.text(200, "text/plain", "hello")
    }
    if req.path.startsWith("/greet/") {
        let name = req.path.substring(7, req.path.byteLength)
        return Response.text(200, "text/plain", "hello, \{name}")
    }
    if req.path == "/old" {
        return Response.text(301, "text/plain", "moved").with("Location", "/")
    }
    return Response.text(404, "text/plain", "no page at \{req.path}")
}
```

1. `.with(` The response with one more header.

`Response.bytes(200, "image/png", data)` creates a response from bytes, such as an image.

A header value that contains a line break is refused, because it could add headers of its own.

## JSON in and out

A type describes the JSON a request may contain:

```vyrn
import { Request, Response } from "std/http"

type NewNote = { text: String where 0 < value.byteLength <= 80 }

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
```

1. `where 0 < value.byteLength <= 80` The rule for the text: 1 to 80 bytes.
2. `let mut notes` A variable of the module. It keeps its value between requests and is lost when the server stops.
3. `fromJson<NewNote>` Reads the body and checks the rule.
4. `Invalid(issues)` The client receives the list of problems.

```console
$ curl localhost:8080/notes -d '{"text":"buy milk"}'
{"id":1,"text":"buy milk"}
$ curl localhost:8080/notes -d '{"text":""}'
[{"path":"text","rule":"NewNote.text","values":{"minLength":1,"maxLength":80}}]
```

## Forms and uploads

`formOf` from [std/web/forms](https://vyrn-lang.github.io/docs/std/web/forms.html) reads the fields and files of an HTML form:

```vyrn
import { Form, formOf } from "std/web/forms"
import { Request, Response } from "std/http"

fn upload(form: Form) -> Response {
    let Some(photo) = form.file("photo") else {
        return Response.text(400, "text/plain", "choose a photo")
    }
    let title = form.field("title") ?? "untitled"
    return Response.text(200, "text/plain", "\{title}: \{photo.content.length} bytes")
}

fn handle(req: Request) -> Response {
    return match formOf(req) {
        Ok(form) => upload(form),
        Err(e) => Response.text(e.status, "text/plain", e.why),
    }
}
```

1. `form.file(` An `Option`, because a client can leave any field out.
2. `form.field(` A text field.
3. `e.status` The status that fits the problem.

```console
$ curl -F title=Hello -F photo=@site/guide/first.vyrn localhost:8080/
Hello: 117 bytes
```

`photo.fileName` is text from the client. It can contain `../`, and is not safe to use as a path.

## Cookies

This handler counts the visits of each browser:

```vyrn
import { Duration } from "std/time/duration"
import { cookie, cookies } from "std/web/cookies"
import { Request, Response } from "std/http"

fn handle(req: Request) -> Response {
    let sent = cookies(req)
    let seen = Int64.parse(sent["visits"] ?? "0") ?? 0
    let next = cookie("visits", "\{seen + 1}").lasting(Duration.hours(1))
    return Response.text(200, "text/plain", "visit \{seen + 1}").with("Set-Cookie", next.line())
}
```

1. `cookies(req)` The cookies the browser sent.
2. `lasting(Duration.hours(1))` The browser deletes the cookie after an hour.

The response contains this header:

```http
Set-Cookie: visits=1; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
```

The last three are defaults, and [std/web/cookies](https://vyrn-lang.github.io/docs/std/web/cookies.html) lists the fields that change them:

- `HttpOnly`: scripts cannot read the cookie.
- `Secure`: the cookie is sent over HTTPS only.
- `SameSite=Lax`: POST requests from other sites do not carry it.

A visitor can edit a cookie. Store a random [token](https://vyrn-lang.github.io/howto/passwords.html#tokens) in it, and keep the data on the server.

## Requests from other sites

A page of another site can send a form to your server, and the browser may add the visitor's cookies. The server answers such a request with 403 before `handle` runs. This covers:

- each method except `GET`, `HEAD` and `OPTIONS`
- a WebSocket, which starts as a `GET`

The server reads `Sec-Fetch-Site` and `Origin`, two headers that the browser writes and a page cannot change. A client that sends neither, such as curl, is not affected.

A handler that changes data on a `GET` is not protected.

To accept requests from another site, name it in a `main`:

```vyrn
import { Request, Response } from "std/http"
import { serveArgs } from "std/web/server"

fn handle(req: Request) -> Response {
    return Response.text(200, "text/plain", "signed in")
}

fn main() -> Int64 {
    return await serveArgs(handle, (req, origin) -> origin == "https://login.example")
}
```

The function receives the request as well. For an API that every site may call, it can compare `req.path`.

## Waiting

A handler can wait for another server with `await`. Other requests are handled in the meantime:

```vyrn
import { fetchText } from "std/fetch"
import { Request, Response } from "std/http"

fn handle(req: Request) -> Response {
    return match await fetchText("https://example.com/") {
        Ok(page) => Response.text(200, "text/html", page),
        Err(_) => Response.text(502, "text/plain", "no answer"),
    }
}
```

Another request can change a module variable during the wait. Read the variable again after an `await`. See [Waiting and tasks](https://vyrn-lang.github.io/guide/tasks.html).

If a handler panics, the client gets status 500, and the server continues with the next request.

## Ship it

`vyrn build app.vyrn -o app` creates an executable that contains the server:

```sh
./app --port 8080 --host 0.0.0.0
```

- **Address:** without `--host`, it accepts connections from the same machine only.
- **Stopping:** after Ctrl+C or a SIGTERM, it finishes the requests it has, for up to 10 seconds.
- **HTTPS:** the server speaks HTTP/1.1 without encryption. Put a proxy such as Caddy or nginx in front of it. If the proxy sends another `Host` than the browser did, add the address of your site to the [trusted origins](#other-sites).

| For | Use |
| --- | --- |
| smaller responses | `compressed` from [std/web/compressed](https://vyrn-lang.github.io/docs/std/web/compressed.html) |
| request counts for Prometheus | [std/metrics](https://vyrn-lang.github.io/docs/std/metrics.html) |
| a server started from your own `main` | [std/web/server](https://vyrn-lang.github.io/docs/std/web/server.html) |

---

From https://vyrn-lang.github.io/web/server.html — generated by `site/export.vyrn` from the Vyrn repository.
