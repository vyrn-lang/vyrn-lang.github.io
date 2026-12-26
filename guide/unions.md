# Unions and match

A union is a choice between records. `match` handles each case, and the compiler tells you when you forget one.

## Unions

`type Shape = Circle | Rect | Point` says that a `Shape` is one of three records. Each is a type you declared. The record's name says which one a value is, so you add no field for it.

```vyrn
// A value is exactly one of the records its union names, and `match` must
// cover every one: leave an arm out and the file does not compile.

type Circle = { value: Int64 }

type Rect = { width: Int64, height: Int64 }

type Point = {}

type Shape = Circle | Rect | Point

fn describeShape(s: Shape) -> String {
    return match s {
        Circle(r) => "circle of radius \{r}",
        Rect(w, h) => "rect \{w} by \{h}",
        Point => "a point",
    }
}

export fn demo() -> String {
    let shapes: Array<Shape> = [Circle(2), Rect(3, 4), Point]
    let mut out: Array<String> = []
    for s in shapes {
        out.push(describeShape(s))
    }
    return String.join(out, "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
circle of radius 2
rect 3 by 4
a point
```

A pattern names the case and then its fields in order. Use `_` for a field you do not need.

## A missing case does not compile

Add a case to a union, and the compiler lists every `match` that does not handle it:

```
$ vyrn check site/refused/missingarm.vyrn
site/refused/missingarm.vyrn:10:12: `match` is missing variant `Voucher`
```

This is why `_` cannot stand for a case of a union. It would hide the next one you add.

## match gives a value

`match` is an expression, so its result can go straight into a `let`. `if let` handles one case when the others need nothing.

```vyrn
// `match` is an expression: it answers with a value, so a binding can take it
// directly. `if let` reads one variant when the others need no arm of their own.

type Info = {}

type Warn = { value: String }

type Level = Info | Warn

fn found(haystack: String, needle: String) -> String {
    if let Some(at) = haystack.indexOf(needle) {
        return "\{needle} at byte \{at}"
    }
    return "\{needle} is not there"
}

export fn demo() -> String {
    let l: Level = Warn("disk is filling")
    let line = match l {
        Info => "nothing to say",
        Warn(what) => "warning: \{what}",
    }
    return String.join([line, found("hello, world", "world"), found("hello, world", "zebra")], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
warning: disk is filling
world at byte 7
zebra is not there
```

## Patterns

A pattern can hold a literal, another case, or several choices with `|`. A type can also be a list of literals, such as `"GET" | "POST"`, and then `match` needs each of them and no `_`.

```vyrn
// A pattern may hold a literal, a choice between patterns, or another case.
type Method = "GET" | "POST" | "DELETE"

type Found = { path: String }

type Moved = { path: String, forever: Bool }

type Missing = {}

type Answer = Found | Moved | Missing

fn writes(m: Method) -> Bool {
    return match m {
        "GET" => false,
        "POST" | "DELETE" => true,
    }
}

fn status(a: Option<Answer>) -> Int64 {
    return match a {
        Some(Found(_)) => 200,
        Some(Moved(_, true)) => 308,
        Some(Moved(_, false)) => 307,
        Some(Missing) | None => 404,
    }
}

fn plural(n: Int64) -> String {
    return match n {
        0 => "no files",
        1 => "one file",
        _ => "\{n} files",
    }
}

export fn demo() -> String {
    return String.join([
        "POST writes: \{writes("POST")}",
        "\{status(Some(Found("/a")))} \{status(Some(Moved("/b", true)))} \{status(None)}",
        "\{plural(0)}, \{plural(1)}, \{plural(7)}",
    ], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
POST writes: true
200 308 404
no files, one file, 7 files
```

A `match` on a plain number or `String` ends in `_`, because nobody can list every number.

## Leave early with let else

`let Some(x) = value else { .. }` takes the value out and goes on. The `else` runs in every other case, and it must leave: with `return`, `break`, `continue` or a `panic`.

```vyrn
// `let .. else` takes a value out of one case and leaves the function on every
// other, so the rest of the body is not indented.
fn portOf(address: String) -> Int64 {
    let Some(colon) = address.lastIndexOf(":") else { return 80 }
    let Some(port) = Int64.parse(address.substring(colon + 1, address.byteLength)) else {
        return 80
    }
    return port
}

export fn demo() -> String {
    return "\{portOf("localhost:8080")} \{portOf("localhost")} \{portOf("localhost:web")}"
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
8080 80 80
```

## Unions that hold themselves

```vyrn
// A union may hold itself, and may take a type parameter.
type Leaf = {}

type Node<T> = { left: Tree<T>, value: T, right: Tree<T> }

type Tree<T> = Leaf | Node<T>

fn insert(t: consume Tree<Int64>, x: Int64) -> Tree<Int64> {
    return match consume t {
        Leaf => Node(Leaf, x, Leaf),
        Node(l, v, r) => if x < v { Node(insert(l, x), v, r) } else { Node(l, v, insert(r, x)) },
    }
}

fn walk(t: Tree<Int64>, out: modify Array<String>) {
    if let Node(l, v, r) = t {
        walk(l, out)
        out.push(v.toString())
        walk(r, out)
    }
}

export fn demo() -> String {
    let mut t: Tree<Int64> = Leaf
    for x in [5, 2, 8, 1, 9] {
        t = insert(t, x)
    }
    let mut out: Array<String> = []
    walk(t, out)
    return String.join(out, " ")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
1 2 5 8 9
```

`match consume t` moves the parts out of `t`, so `insert` builds the new tree from the old one and copies nothing.

`Option` and `Result` are unions too, declared in the standard library in the same way. [Errors](https://vyrn-lang.github.io/guide/errors.html) uses them.

## Types you do not know yet

A union lists its types. When you cannot, because users of your library will add their own, write `any` before a protocol. An `Array<any Widget>` holds values of every type with an `impl Widget`.

```vyrn
// `any Widget` holds a value of any type with an `impl Widget`. The list names
// no type, so a new widget needs an impl and no edit here.

protocol Widget {
    fn draw(self) -> String
}

type Button = { label: String }

type Bar = { done: Int64 }

impl Widget for Button {
    fn draw(self) -> String {
        return "[ \{self.label} ]"
    }
}

impl Widget for Bar {
    fn draw(self) -> String {
        return "#".repeat(self.done)
    }
}

fn page(widgets: Array<any Widget>) -> String {
    let mut lines: Array<String> = []
    for w in widgets {
        lines.push(w.draw())
    }
    return String.join(lines, "\n")
}

export fn demo() -> String {
    return page([Button { label: "Save" }, Bar { done: 5 }, Button { label: "Close" }])
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
[ Save ]
#####
[ Close ]
```

You can call what the protocol declares, and nothing else:

- `==` is refused, because the two values may have different types. Compare what the protocol answers, or write `impl Eq for any Widget`.
- `match` cannot ask which type is inside.
- `toJson` and `fromJson` refuse it.
- An `Array<Button>` is not an `Array<any Widget>`. Put the values in one at a time.
- A protocol works only when each member takes `self` and names no other `Self` but its result.

When you need one of these and know all the types, use a union. The [reference](https://github.com/vyrn-lang/vyrn/blob/main/docs/language.md#values-of-any-type-behind-a-protocol) lists every limit.

---

From https://vyrn-lang.github.io/guide/unions.html — generated by `site/export.vyrn` from the Vyrn repository.
