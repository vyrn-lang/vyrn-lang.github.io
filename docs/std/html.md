# std/html

The view tree and its string renderer. A view is a pure function
returning `Html`; the server renders it with `toHtmlString`, and in a browser
`std/web/dom` sends the `diff` (`std/html/diff`) of two to `web/vyrn-dom.js`, which patches the DOM.

```vyrn
import { cls, el, text, toHtmlString } from "std/html"

fn greeting(name: String) -> String {
    return toHtmlString(el("p", [cls("lead")], [text("Hello, \{name}")]))
}
```

## EventHandler

`type`, at line 20.

```vyrn
type EventHandler = { export run: fn(Array<String>) }
```

A handler: `run` takes the parts of the host's report of an event and reads from them
the fields its kind has. `std/html/events` makes one for each kind, so a program holds the
reader of a kind only when a view of it handles that kind.

## Cls

`type`, at line 22.

```vyrn
type Cls = { export value: String }
```

## Id

`type`, at line 24.

```vyrn
type Id = { export value: String }
```

## A

`type`, at line 26.

```vyrn
type A = { export name: String, export value: String }
```

## On

`type`, at line 28.

```vyrn
type On = { export event: String, export handler: EventHandler }
```

## Key

`type`, at line 30.

```vyrn
type Key = { export value: String }
```

## Attr

`type`, at line 35.

```vyrn
type Attr = Cls | Id | A | On | Key
```

An attribute on an element. `On(event, handler)` runs `handler` on the DOM event
`event`; it stays in the tree, so markup shows nothing of it. `Key(k)` is list
identity for the keyed differ and renders as `data-key="k"`.

## TrustedMarkup

`type`, at line 37.

```vyrn
type TrustedMarkup = { export value: String }
```

## Markup

`type`, at line 45.

```vyrn
type Markup = TrustedMarkup
```

Markup the program vouches for. `Raw` and `v-html` take only this, so no
`String` reaches the page unescaped. `toMarkup` renders a tree, and
`toMarkup(text(s))` escapes a string. `TrustedMarkup(s)` is the escape
hatch: write it only for markup the program owns, never for text from input.
`fromJson` also builds one, so decode a `Markup` only from the program's own
output.

## Empty

`type`, at line 47.

```vyrn
type Empty = {}
```

## Text

`type`, at line 49.

```vyrn
type Text = { export value: String }
```

## Raw

`type`, at line 51.

```vyrn
type Raw = { export value: Markup }
```

## El

`type`, at line 53.

```vyrn
type El = { export tag: String, export attrs: Array<Attr>, export kids: Array<Html> }
```

## Html

`type`, at line 57.

```vyrn
type Html = Empty | Text | Raw | El
```

A node in the view tree. `Text` is always escaped; `Raw` is never escaped.
`Empty` renders as nothing.

## el

`fn`, at line 62.

```vyrn
fn el(tag: consume String, attrs: consume Array<Attr>, kids: consume Array<Html>) -> Html
```

## text

`fn`, at line 79.

```vyrn
fn text(s: consume String) -> Html
```

A text node. It is escaped in each element, `script` and `style` too, where a browser
does not undo the escape: `a < b` arrives there as `a &lt; b`. Write code of the program as
`Raw(TrustedMarkup(code))`, and a value that a script reads as JSON without a `<`, which
could end the element:

```vyrn
import { Html, Raw, TrustedMarkup, attr, el } from "std/html"

fn data(names: Array<String>) -> Html {
    let json = toJson(names).replace("<", "\\u003C")
    return el("script", [attr("type", "application/json")], [Raw(TrustedMarkup(json))])
}
```

## empty

`fn`, at line 91.

```vyrn
fn empty() -> Html
```

## cls

`fn`, at line 95.

```vyrn
fn cls(s: consume String) -> Attr
```

## attr

`fn`, at line 113.

```vyrn
fn attr(n: consume String, v: consume String) -> Attr
```

An attribute. Its value is escaped and cannot leave its quotes, but the browser still
acts on it: an address may be `javascript:..`, `srcdoc` holds a page, and `style` and `onclick`
hold code. Keep text from input out of the last three, and give an address from input a
type that names its schemes:

```vyrn
import { Html, attr, el, text } from "std/html"

type WebUrl = String where value =~ "https?://.+"

fn link(to: WebUrl) -> Html {
    return el("a", [attr("href", to.copy())], [text(to.copy())])
}
```

## on

`fn`, at line 117.

```vyrn
fn on(event: consume String, handler: consume EventHandler) -> Attr
```

## keyed

`fn`, at line 122.

```vyrn
fn keyed(k: consume String, node: consume Html) -> Html
```

`node` with the key `k`, in the place of one it has. A non-element node returns unchanged.

## toHtmlString

`fn`, at line 325.

```vyrn
fn toHtmlString(h: Html) -> String
```

Renders a view tree to HTML. Text and attribute values are escaped; `Raw`
is not.

# Panics

On a tag or attribute name outside `[A-Za-z0-9_:-]`, or children on
a void element.

## toMarkup

`fn`, at line 333.

```vyrn
fn toMarkup(h: Html) -> Markup
```

Renders a view tree as `Markup`. Its `Text` is escaped here, once, and a
`Raw` holding the result is never escaped again.

## markupString

`fn`, at line 338.

```vyrn
fn markupString(m: Markup) -> String
```

The markup as written, for a reader such as a search index.

## document

`fn`, at line 346.

```vyrn
fn document(title: String, root: Array<Attr>, head: Array<Html>, body: Html) -> String
```

A full `<!doctype html>` page. `title` is escaped, and `root` holds the
attributes of the `html` element.

## withAttr

`fn`, at line 364.

```vyrn
fn withAttr(node: consume Html, a: consume Attr) -> Html
```

`node` with `a` after its attributes. A non-element node returns unchanged.

---

From https://vyrn-lang.github.io/docs/std/html.html — generated by `site/export.vyrn` from the Vyrn repository.
