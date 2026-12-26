# A guest book on the web

A page with a form, checked input, and a file that keeps the entries.

## What is kept

```vyrn
// The entries, and the file that keeps them.
import { loadFileOr, writeAtomic } from "std/storage"

export type Author = String where value.byteLength > 0 && value.byteLength <= 40

export type Words = String where value.byteLength > 0 && value.byteLength <= 400

export type Entry = { export name: Author, export words: Words }

let file = "guestbook.json"

export fn entries() -> Array<Entry> {
    return loadFileOr<Array<Entry>>(file, s -> fromJson<Array<Entry>>(s), [])
}

export fn keep(e: consume Entry) -> Result<Bool, String> {
    let mut all = entries()
    all.push(e)
    return writeAtomic(file, toJson(all))
}
```

The rules stand on the types. A file edited by hand is checked by them too, when `fromJson` reads it.

`loadFileOr` gives an empty book when the file is missing or damaged, and the next entry then replaces it. Where that matters, use `loadFile`, as the [to-do list](https://vyrn-lang.github.io/howto/todo.html) does.

## The page

```vyrn
// The page: the form, and every entry under it.
import { Html, attr, cls, document, el, text, toHtmlString } from "std/html"
import { Entry } from "./guestentries"

fn field(name: String, label: String) -> Html {
    return el("label", [], [text(label.copy()), el("input", [attr("name", name.copy()), attr("required", "")], [])])
}

fn shown(e: Entry) -> Html {
    return el("li", [], [el("b", [], [text("\{e.name}: ")]), text("\{e.words}")])
}

export fn page(all: Array<Entry>, problem: String) -> String {
    let mut list: Array<Html> = []
    for e in all {
        list.push(shown(e))
    }
    let form = el("form", [attr("method", "post")], [
        field("name", "Name"),
        field("words", "Message"),
        el("button", [], [text("Sign")]),
    ])
    let body = el("main", [], [
        el("h1", [], [text("Guest book")]),
        el("p", [cls("problem")], [text(problem.copy())]),
        form,
        el("ul", [], list),
    ])
    return document("Guest book", [attr("lang", "en")], [], body)
}

test "what a visitor writes is text, not markup" {
    assert(toHtmlString(shown(Entry { name: "Eve", words: "<script>" })).contains("&lt;script&gt;"))
}
```

`text` escapes what a visitor wrote, so a `<script>` in a message is shown and does not run. The test keeps it so.

## The form

A browser sends a form as one line, with `+` for a space.

```vyrn
// What a browser sends for a form: `name=Ada+L&words=hi%21`.
import { urlDecode } from "std/codecs"

/// The value of one field of a form, as a browser sends it.
export fn formValue(body: String, name: String) -> String {
    for pair in body.split("&") {
        if pair.startsWith(name + "=") {
            let raw = pair.substring(name.byteLength + 1, pair.byteLength)
            return urlDecode(raw.replace("+", " ")) ?? ""
        }
    }
    return ""
}

test "a field of a form is decoded" {
    assertEq(formValue("name=Ada+L&words=hi%21", "name"), "Ada L")
    assertEq(formValue("name=Ada+L&words=hi%21", "words"), "hi!")
    assertEq(formValue("name=Ada", "words"), "")
}
```

## The server

```vyrn
// A guest book: one page, one form, and a file that keeps the entries.
import { Request, Response } from "std/message"
import { Author, Words, Entry, entries, keep } from "./guestentries"
import { formValue } from "./guestform"
import { page } from "./guestpage"

fn problem(message: String) -> Response {
    return Response.text(422, "text/html", page(entries(), message))
}

/// Keeps a new entry, and sends the browser back to the page.
fn sign(form: String) -> Response {
    let Some(name) = Author?(formValue(form, "name")) else {
        return problem("The name is empty or too long.")
    }
    let Some(words) = Words?(formValue(form, "words")) else {
        return problem("The message is empty or too long.")
    }
    return match keep(Entry { name: name, words: words }) {
        Ok(_) => Response.text(303, "text/plain", "").with("Location", "/"),
        Err(_) => problem("The entry could not be saved."),
    }
}

fn handle(req: Request) -> Response {
    if req.method == "POST" {
        return sign(req.bodyText() ?? "")
    }
    return Response.text(200, "text/html", page(entries(), ""))
}

test "an entry with no name is refused" {
    let req = Request { method: "POST", path: "/", headers: [:], body: bytes("name=&words=hi") }
    assertEq(handle(req).status, 422)
}
```

`Author?(..)` turns the text into an `Author`, or gives `None`. An `Entry` takes only an `Author`, so an unchecked name cannot be saved.

After a new entry the server answers 303. The browser then loads the page again, and a reload does not send the form twice.

## Run it

```
vyrn serve site/guide/guestbook.vyrn
```

Open `http://localhost:8080`. The entries are in `guestbook.json`.

## Go on

- Remember the visitor's name with a [cookie](https://vyrn-lang.github.io/web/server.html#cookies).
- Show new entries without a reload with [live updates](https://vyrn-lang.github.io/web/live.html).
- Write the page as a [Vyx component](https://vyrn-lang.github.io/vyx/files.html).

---

From https://vyrn-lang.github.io/howto/guestbook.html — generated by `site/export.vyrn` from the Vyrn repository.
