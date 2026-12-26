# std/ui

File-based routing as a generator: `pages(dir)` scans a directory of page modules at generation time and returns a router module.

```vyrn
import { pages } from "std/ui"
import { route } from pages("./pages")
fn handle(req: Request) -> Response { return route(req) }

```

```vyrn
pages/index.vyrn        -> GET /
pages/items/index.vyrn  -> GET /items
pages/items/[id].vyrn   -> GET /items/:id

```

A page module exports what the `Page` contract below allows. A page with `[bracket]` segments exports `type Params`, whose field names must equal the segments; a segment that does not parse as its type is a 404 before user code runs. The router module exports `route(req: Request) -> Response`, `type RoutePath` (the regex of every route), and a typed URL helper per route. A Params mismatch, an unsupported param type or a route collision fails the load with a report at the page module.

## PageError

`type`, at line 34.

```vyrn
type PageError = { status: Int64, message: String }
```

A page-load failure. The router renders the nearest `error.vyx`, or a built-in error body, at `status`.

## pageError

`fn`, at line 36.

```vyrn
fn pageError(status: Int64, message: String) -> PageError
```

## notFound

`fn`, at line 40.

```vyrn
fn notFound(message: String) -> PageError
```

## badRequest

`fn`, at line 44.

```vyrn
fn badRequest(message: String) -> PageError
```

## Loading

`type`, at line 48.

```vyrn
type Loading = {}
```

## Ready

`type`, at line 50.

```vyrn
type Ready<T> = { export value: T }
```

## PageData

`type`, at line 55.

```vyrn
type PageData<T> = Loading | Ready<T>
```

A lazy page's view data. `Loading` exists only on a client soft nav; the server always renders `Ready`. Defined once here, because each constructor may register only once.

## Head

`type`, at line 66.

```vyrn
type Head = {
    export title: Option<String>,
    export root: Array<Attr>,
    export nodes: Array<Html>,
}
```

What a page or a layout contributes to the document: its title, attributes of the `html` element, and the nodes of its `<head>` in order.

```vyrn
export fn head() -> Head {
    return Head { title: Some("Home"), root: [], nodes: [moduleScript("/app.js")] }
}

```

## noHead

`fn`, at line 72.

```vyrn
fn noHead() -> Head
```

## withTitle

`fn`, at line 76.

```vyrn
fn withTitle(h: consume Head, title: String) -> Head
```

## stylesheet

`fn`, at line 81.

```vyrn
fn stylesheet(href: String) -> Html
```

`<link rel="stylesheet" href=..>`.

## moduleScript

`fn`, at line 129.

```vyrn
fn moduleScript(src: String) -> Html
```

`<script type="module" src=..>`.

## meta

`fn`, at line 134.

```vyrn
fn meta(name: String, content: String) -> Html
```

`<meta name=.. content=..>`.

## PageAt

`type`, at line 140.

```vyrn
type PageAt = { export path: String, export head: Head }
```

The page a layout wraps: the path of its URL, and the head built so far, the page's own under those of the layouts inside this one.

## Query

`type`, at line 180.

```vyrn
type Query<T> = { run: fn() -> T }
```

A page's data, produced by a deferred call. The page blocks until the data lands; return a [`Lazy`](#e-Lazy) to render first and fill in later.

```vyrn
export fn data() -> Query<Array<Paste>> {
    return query(|| listPastes().pastes)
}

```

## Lazy

`type`, at line 186.

```vyrn
type Lazy<T> = { run: fn() -> T }
```

A page's data when the page renders lazily: on a client soft nav the shell paints first and the data region fills in. A distinct type, not a flag, because laziness decides the view's type (`PageData<T>`), and the generator reads types, not function bodies.

## ParamQuery

`type`, at line 194.

```vyrn
type ParamQuery<P, T> = { run: fn(P) -> T }
```

A page's data when it depends on the route parameters. `P` is the page's own `Params`, which `std/ui` cannot name.

```vyrn
export fn data() -> ParamQuery<Params, Result<Paste, PageError>> {
    return paramQuery(|p: Params| fetch(p.id))
}

```

## ParamLazy

`type`, at line 196.

```vyrn
type ParamLazy<P, T> = { run: fn(P) -> T }
```

## query

`fn`, at line 198.

```vyrn
fn query<T>(run: consume fn() -> T) -> Query<T>
```

## lazy

`fn`, at line 203.

```vyrn
fn lazy<T>(q: consume Query<T>) -> Lazy<T>
```

The server always has the data, so SSR is unaffected.

## paramQuery

`fn`, at line 207.

```vyrn
fn paramQuery<P, T>(run: consume fn(P) -> T) -> ParamQuery<P, T>
```

## paramLazy

`fn`, at line 211.

```vyrn
fn paramLazy<P, T>(q: consume ParamQuery<P, T>) -> ParamLazy<P, T>
```

## noQuery

`fn`, at line 237.

```vyrn
fn noQuery() -> Query<Unit>
```

The default `data` for a page that declares none.

## noPaths

`fn`, at line 245.

```vyrn
fn noPaths() -> Array<Unit>
```

The default `paths` for a page that declares none.

## pagesStatic

`fn`, at line 2248.

```vyrn
gen fn pagesStatic(dir: String) -> Code
```

The router of [`pages`](#e-pages) for a site written to files, with `pagePaths()`: the path of every page, a dynamic page's from its `paths()`. A dynamic page without one is refused.

## pagesStaticWith

`fn`, at line 2253.

```vyrn
gen fn pagesStaticWith(dir: String, own: String, kit: String) -> Code
```

[`pagesStatic`](#e-pagesStatic) with shared components, as [`pagesWith`](#e-pagesWith) takes them.

## pages

`fn`, at line 2304.

```vyrn
gen fn pages(dir: String) -> Code
```

Scans `dir` for `.vyrn` and `.vyx` pages and returns the router module.

## pagesWith

`fn`, at line 2311.

```vyrn
gen fn pagesWith(dir: String, own: String, kit: String) -> Code
```

[`pages`](#e-pages), where a `.vyx` page, layout or error page may also call the components of the folder `own`, then those of the folder `kit`, which the ones in `own` may call too. `own` is `""` for none. A `theme.json` in the kit checks the classes of them all.

## pagesClient

`fn`, at line 2582.

```vyrn
gen fn pagesClient(dir: String) -> Code
```

The client page bundle for `dir`.

## pagesClientWith

`fn`, at line 2587.

```vyrn
gen fn pagesClientWith(dir: String, own: String, kit: String) -> Code
```

[`pagesClient`](#e-pagesClient) with shared components; the server side is [`pagesWith`](#e-pagesWith).

---

From https://vyrn-lang.github.io/docs/std/ui.html — generated by `site/export.vyrn` from the Vyrn repository.
