# APIs

Write plain functions once, and offer them as typed calls, REST, GraphQL and OpenAPI.

## Procedures

An API starts as a module of ordinary functions. Each takes one record or nothing.

```vyrn
// The procedures of a small library. Nothing here knows about HTTP.

/// A book's number.
export type BookId = Int64 where value > 0

export type Title = String where value.byteLength > 0 && value.byteLength <= 60

export type Book = { export id: BookId, export title: Title }

export type Shelf = { export books: Array<Book> }

export type ByIdReq = { export id: BookId }

export type AddReq = { export title: Title }

export type Found = Result<Book, String>

let mut shelf: Array<Book> = [Book { id: 1, title: "Dune" }, Book { id: 2, title: "Emma" }]

/// Every book.
export fn list() -> Shelf {
    return Shelf { books: shelf.copy() }
}

/// One book.
export fn byId(req: ByIdReq) -> Found {
    for b in shelf {
        if b.id == req.id {
            return Ok(b.copy())
        }
    }
    return Err("no such book")
}

/// Puts a book on the shelf. `mut` says that it changes something.
export mut fn add(req: AddReq) -> Book {
    let book = Book { id: shelf.length + 1, title: req.title.copy() }
    shelf.push(book.copy())
    return book
}
```

The sections below make four kinds of API from this one file. In each, a request is checked against the types first, so a bad one never reaches your function.

## Typed calls

[std/rpc](https://vyrn-lang.github.io/docs/std/rpc.html) writes both ends of a call. The browser calls a function, and the server runs it.

```vyrn
// The same call as a browser would make it, run in this process.
import { print } from "std/io"
import { rpcInProcess } from "std/rpc"
import { byId, RpcReply, Done, Rejected, Failed } from rpcInProcess("./booksapi")
import { ByIdReq, Found } from "./booksapi"

fn show(reply: RpcReply<Found>) {
    print(match reply {
        Done(found) => match found {
            Ok(book) => "book \{book.id}: \{book.title}",
            Err(why) => why.copy(),
        },
        Rejected(issues) => "refused: \{toJson(issues)}",
        Failed(why) => "no answer: \{why}",
    })
}

fn main() -> Int64 {
    byId(ByIdReq { id: 1 }, show)
    byId(ByIdReq { id: 9 }, show)
    return 0
}
```

```
$ vyrn run site/guide/booksrpc.vyrn
book 1: Dune
no such book
```

An answer is one of three. `Done` holds the result, `Rejected` lists what was wrong with the request, and `Failed` says that no answer came.

This program uses `rpcInProcess`, which calls the function directly and suits tests. In a project:

- the server imports `rpcHandle` from `rpc("./server/api")`, which mounts every module of that directory.
- the browser imports the functions from `client("../server/api")`. It gets the types and the calls, and none of the server's code.

## REST

When other people call your API, you choose the addresses:

```vyrn
// REST addresses for the procedures of booksapi.vyrn.
import { print } from "std/io"
import { http, mount, Policy, Route, GET, POST } from "std/http"
import { Request, Response } from "std/message"
import { add, byId, list } from http("./booksapi")

fn routes() -> Array<Route> {
    return [
        GET(list("/")).cacheFor(10),
        GET(byId("/{id}")).notFoundWhen(why -> why == "no such book"),
        POST(add("/")).createdAt("/booksapi/{id}"),
    ]
}

fn handle(req: Request) -> Response {
    return mount(req, [routes()], [], []) ?? Response.text(404, "text/plain", "no such page")
}

fn send(method: String, path: String, body: String) {
    let r = handle(Request { method: method.copy(), path: path.copy(), headers: [:], body: bytes(body) })
    print("\{method} \{path} -> \{r.status} \{r.header("Location") ?? ""}\{r.bodyText() ?? ""}")
}

fn main() -> Int64 {
    send("GET", "/booksapi", "")
    send("GET", "/booksapi/2", "")
    send("GET", "/booksapi/9", "")
    send("GET", "/booksapi/zero", "")
    send("POST", "/booksapi", "{\"title\":\"Ulysses\"}")
    send("POST", "/booksapi", "{\"title\":\"\"}")
    return 0
}
```

```
$ vyrn run site/guide/booksrest.vyrn
GET /booksapi -> 200 {"books":[{"id":1,"title":"Dune"},{"id":2,"title":"Emma"}]}
GET /booksapi/2 -> 200 {"Ok":{"id":2,"title":"Emma"}}
GET /booksapi/9 -> 404 {"Err":"no such book"}
GET /booksapi/zero -> 422 {"issues":[{"key":"json.type","path":"id","message":"expected integer, found string"}]}
POST /booksapi -> 201 /booksapi/3{"id":3,"title":"Ulysses"}
POST /booksapi -> 422 {"issues":[{"key":"validate","path":"title","message":"validation failed for `Title`"}]}
```

The start of the address is the file's name. `{id}` must be a field of the request, so a misspelled one does not compile. `cacheFor`, `etag`, `createdAt` and `notFoundWhen` set the headers and the status. [std/http](https://vyrn-lang.github.io/docs/std/http.html) lists them all.

## GraphQL

```vyrn
// The same procedures as GraphQL: one query, then the schema.
import { print } from "std/io"
import { graphqlServer, sdl } from "std/graphql"
import { graphqlHandle } from graphqlServer("./booksapi")
import { sdlText } from sdl("./booksapi")
import { Request } from "std/message"

fn main() -> Int64 {
    let query = "{ list { books { title } } }"
    let r = graphqlHandle(Request { method: "POST", path: "/graphql", headers: [:], body: bytes(query) })
    if let Some(answer) = r {
        print(answer.bodyText() ?? "")
    }
    print(sdlText())
    return 0
}
```

```
$ vyrn run site/guide/booksgraphql.vyrn
{"data":{"list":{"books":[{"title":"Dune"},{"title":"Emma"}]}}}
...
type Query {
  list: Shelf
  byId(input: ByIdReqInput!): Found
}
type Mutation {
  add(input: AddReqInput!): Book
}
...
```

A `mut fn` becomes a mutation and every other function a query. The server and the schema come from the same types, so they agree.

## OpenAPI

`openapi("./booksapi")` from [std/openapi](https://vyrn-lang.github.io/docs/std/openapi.html) writes an OpenAPI 3.1 document for the typed calls, with every rule of the types in its schemas. Tools for other languages can read it.

```vyrn
import { print } from "std/io"
import { openapi } from "std/openapi"
import { openapiJson } from openapi("./booksapi")

fn main() -> Int64 {
    print(openapiJson())
    return 0
}
```

---

From https://vyrn-lang.github.io/web/api.html — generated by `site/export.vyrn` from the Vyrn repository.
