# APIs

One module of functions as an RPC, REST, GraphQL and OpenAPI interface.

## Procedures

An API is a module of exported functions, each with one record as its parameter or with none:

```vyrn
/// A book's number.
export type BookId = Int64 where value > 0

export type Title = String where 0 < value.byteLength <= 60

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

1. `type BookId = Int64 where` A request with the number 0 is refused before `byId` runs.
2. `export fn list()` Reads. It takes no request.
3. `export mut fn add(` `mut` marks a function that changes something.

The sections below generate four kinds of API from this file. In all of them, a request is checked against the parameter's type before the function is called.

## Typed calls

[std/web/rpc](https://vyrn-lang.github.io/docs/std/web/rpc.html) generates a client function for each function of the module. The browser calls `byId`, and the server runs it:

```vyrn
import { print } from "std/io"
import { rpcInProcess } from "std/web/rpc"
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

1. `from rpcInProcess(` Generates `byId` for the caller.
2. `Done(found)` The function ran, and this is its result.
3. `Rejected(issues)` The request broke a rule of its type.
4. `Failed(why)` No response arrived.

```console
$ vyrn run site/guide/booksrpc.vyrn
book 1: Dune
no such book
```

The example runs in one process, for tests. In a project, each side has its own import, and the functions are those of a directory:

```vyrn
// The server.
import { rpcHandle } from rpc("./server/api")

// The browser program. It contains no code of the server.
import { byId } from client("../server/api")
```

## REST

For clients that expect ordinary HTTP addresses, `std/web/routes` assigns a method and a path to each function:

```vyrn
import { Duration } from "std/time/duration"
import { print } from "std/io"
import { http, mount, Route, GET, POST } from "std/web/routes"
import { Request, Response } from "std/http"
import { add, byId, list } from http("./booksapi")

fn routes() -> Array<Route> {
    return [
        GET(list("/")).cacheFor(Duration.seconds(10)),
        GET(byId("/{id}")).notFoundWhen(why -> why == "no such book"),
        POST(add("/")).createdAt("/booksapi/{id}"),
    ]
}

fn handle(req: Request) -> Response {
    return mount(req, [routes()], [], []) ?? Response.text(404, "text/plain", "no such page")
}

fn send(method: String, path: String, body: String) {
    let r = handle(Request {
        method: method.copy(),
        path: path.copy(),
        query: "",
        headers: [:],
        body: bytes(body),
    })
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

1. `GET(list("/")).cacheFor(Duration.seconds(10))` Paths start with the name of the module, here `/booksapi`. `cacheFor` sets a header.
2. `GET(byId("/{id}"))` `{id}` fills the field `id` of the request. A name that is not a field is a compile error.
3. `.createdAt(` Sets the status 201 and the address of the new book.

```console
$ vyrn run site/guide/booksrest.vyrn
GET /booksapi -> 200 {"books":[{"id":1,"title":"Dune"},{"id":2,"title":"Emma"}]}
GET /booksapi/2 -> 200 {"Ok":{"id":2,"title":"Emma"}}
GET /booksapi/9 -> 404 {"Err":"no such book"}
GET /booksapi/zero -> 422 {"issues":[{"path":"id","rule":"json.type","values":{},"text":"expected integer, found string"}]}
POST /booksapi -> 201 /booksapi/3{"id":3,"title":"Ulysses"}
POST /booksapi -> 422 {"issues":[{"path":"title","rule":"Title","values":{"minLength":1,"maxLength":60}}]}
```

[std/web/routes](https://vyrn-lang.github.io/docs/std/web/routes.html) lists the other settings of a route.

## GraphQL

```vyrn
import { print } from "std/io"
import { graphqlServer, sdl } from "std/web/graphql"
import { graphqlHandle } from graphqlServer("./booksapi")
import { sdlText } from sdl("./booksapi")
import { Request } from "std/http"

fn main() -> Int64 {
    let query = "{ list { books { title } } }"
    let r = graphqlHandle(Request {
        method: "POST",
        path: "/graphql",
        query: "",
        headers: [:],
        body: bytes(query),
    })
    if let Some(answer) = r {
        print(answer.bodyText() ?? "")
    }
    print(sdlText())
    return 0
}
```

1. `from graphqlServer(` Answers queries.
2. `from sdl(` Returns the schema, which is generated from the same types.

```console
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

A function declared with `mut` becomes a mutation, and the others become queries.

## OpenAPI

```vyrn
import { print } from "std/io"
import { openapi } from "std/web/openapi"
import { openapiJson } from openapi("./booksapi")

fn main() -> Int64 {
    print(openapiJson())
    return 0
}
```

The program prints an OpenAPI 3.1 document for the typed calls, with the rules of the types in its schemas. Tools for other languages can generate clients from it.

The document has the paths of the server that `rpc` or `rpcServer` generates from the same source:

| Source | Path of `add` |
| --- | --- |
| a directory, `openapi("./server/api")` | `/_/books/add` for `server/api/books.vyrn` |
| a module, `openapi("./booksapi")` | `/rpc/add` |

---

From https://vyrn-lang.github.io/web/api.html — generated by `site/export.vyrn` from the Vyrn repository.
