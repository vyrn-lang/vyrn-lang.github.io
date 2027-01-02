# Unions and match

A type with several cases, `match` to handle them, and a compile error for a case without an arm.

## Unions

A union is a value of one of several types:

```vyrn
import { print } from "std/io"

type Circle = { radius: Int64 }

type Rect = { width: Int64, height: Int64 }

type Point = {}

type Shape = Circle | Rect | Point

fn describe(s: Shape) -> String {
    return match s {
        Circle(r) => "circle of radius \{r}",
        Rect(w, h) => "rect \{w} by \{h}",
        Point => "a point",
    }
}

fn main() -> Int64 {
    let shapes: Array<Shape> = [Circle(2), Rect(3, 4), Point]
    for s in shapes {
        print(describe(s))
    }
    return 0
}
```

Built output:

```
circle of radius 2
rect 3 by 4
a point
```

1. `type Circle` An ordinary record type.
2. `type Shape` A value of any one of the three. The case is stored with it, and a field such as `kind` is not needed.
3. `Circle(r)` Names the case and binds its fields in order. `_` stands for a field you do not use.

## A missing case does not compile

When a case is added to a union, each `match` without an arm for it is a compile error:

```console
$ vyrn check site/refused/missingarm.vyrn
site/refused/missingarm.vyrn:10:12: `match` is missing variant `Voucher`
```

An arm `_` for "all other cases" of a union is refused, because it would hide this error.

## match gives a value

`match` is an expression, and its value can be stored:

```vyrn
import { print } from "std/io"

type Info = {}

type Warn = { text: String }

type Level = Info | Warn

fn main() -> Int64 {
    let level: Level = Warn("disk is filling")
    let line = match level {
        Info => "nothing to say",
        Warn(text) => "warning: \{text}",
    }
    print(line)

    if let Some(at) = "hello, world".indexOf("world") {
        print("found at byte \{at}")
    }
    return 0
}
```

Built output:

```
warning: disk is filling
found at byte 7
```

1. `let line = match` Each arm produces a value of the same type.
2. `if let Some(at)` Handles one case and skips the others.

## Patterns

A pattern can contain values, other patterns and alternatives:

```vyrn
import { print } from "std/io"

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

fn main() -> Int64 {
    print(writes("POST"))
    print(status(Some(Moved("/b", true))))
    print(status(None))
    print(plural(7))
    return 0
}
```

Built output:

```
true
308
404
7 files
```

1. `type Method` A union of strings. A `match` on it needs an arm for each string.
2. `"POST" | "DELETE"` Either of the two.
3. `Some(Found(_))` A pattern inside a pattern.
4. `Some(Moved(_, true))` A literal in place of a name.
5. `_ => "\{n} files"` A `match` on a plain number or string has to end with `_`.

A pattern on an integer can be a range:

```vyrn
import { print } from "std/io"

fn digit(c: UInt8) -> Option<Int64> {
    return match c {
        '0'..='9' => Some(Int64(c) - 48),
        'a'..='f' => Some(Int64(c) - 87),
        _ => None,
    }
}

fn kind(status: UInt16) -> String {
    return match status {
        0..400 => "fine",
        400..500 => "the request is wrong",
        500..=65535 => "the server failed",
    }
}

fn main() -> Int64 {
    print(digit('b') ?? -1)
    print(kind(404))
    return 0
}
```

Built output:

```
11
the request is wrong
```

1. `'0'..='9'` The bytes from `'0'` to `'9'`. `..=` includes the last one.
2. `0..400` `..` leaves the end out, so 400 is not in this range.
3. `500..=65535` The three ranges cover every `UInt16`, so this `match` has no `_`.

## Leave early with let else

`let else` binds a value for the rest of the function, or leaves it:

```vyrn
import { print } from "std/io"

fn portOf(address: String) -> Int64 {
    let Some(colon) = address.lastIndexOf(":") else { return 80 }
    let Some(port) = Int64.parse(address.substring(colon + 1, address.byteLength)) else {
        return 80
    }
    return port
}

fn main() -> Int64 {
    print(portOf("localhost:8080"))
    print(portOf("localhost"))
    print(portOf("localhost:web"))
    return 0
}
```

Built output:

```
8080
80
80
```

1. `let Some(colon)` `colon` can be used in all lines below.
2. `let Some(port)` The `else` block has to leave the function or the loop, for example with `return` or `continue`.

## Unions that hold themselves

This binary tree is a union whose `Node` case holds two more trees:

```vyrn
import { print } from "std/io"

type Leaf = {}

type Node<T> = { left: Tree<T>, value: T, right: Tree<T> }

type Tree<T> = Leaf | Node<T>

fn insert(t: consume Tree<Int64>, x: Int64) -> Tree<Int64> {
    return match consume t {
        Leaf => Node(Leaf, x, Leaf),
        Node(l, v, r) => if x < v { Node(insert(l, x), v, r) } else { Node(l, v, insert(r, x)) },
    }
}

fn show(t: Tree<Int64>) {
    if let Node(l, v, r) = t {
        show(l)
        print(v)
        show(r)
    }
}

fn main() -> Int64 {
    let mut tree: Tree<Int64> = Leaf
    for x in [5, 2, 8, 1, 9] {
        tree = insert(tree, x)
    }
    show(tree)
    return 0
}
```

Built output:

```
1
2
5
8
9
```

1. `type Tree<T>` A leaf, or a node with two trees.
2. `match consume t` Moves the subtrees out of `t`.
3. `Node(l, v, r) => if` Puts them into the new node. No part of the tree is copied.

`Option` and `Result` are unions of the standard library. [Errors](https://vyrn-lang.github.io/guide/errors.html) covers them.

## Types you do not know yet

A union lists its types in one place. A library whose users add their own types can take `any Widget` instead:

```vyrn
import { print } from "std/io"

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

fn main() -> Int64 {
    let page: Array<any Widget> = [Button { label: "Save" }, Bar { done: 5 }]
    for w in page {
        print(w.draw())
    }
    return 0
}
```

Built output:

```
[ Save ]
#####
```

1. `protocol Widget` The methods that each type has to have.
2. `Array<any Widget>` Holds values of all types with an `impl Widget`.
3. `w.draw()` Calls the method of the value's own type.

If all the types are known, use a union. `any Widget` has limits that a union does not have:

| Use | Result |
| --- | --- |
| `a == b` | refused, because the types can differ; compare what a method returns, or write `impl Eq for any Widget` |
| `match` | cannot find out which type is inside |
| `toJson`, `fromJson` | refused |
| an `Array<Button>` as an `Array<any Widget>` | refused; put the values into a new array one at a time |

Each member of the protocol has to take `self`. The [reference](https://vyrn-lang.github.io/language/unions.html#any-limits) has the full list.

## The cost of any Widget

This is the array of the previous example, beside an array of the union `type Item = Button | Bar`:

A record behind `any` has a heap block of its own

- `Array<Item>`: in the variable address; on the heap length, `Button`, `Bar`; then text of `label`
- `Array<any Widget>`: in the variable address; on the heap length, `Button`: address, `Bar`: address; then `label`; then text of `label`

Both arrays own their widgets. A value moves in when it is stored, and is freed with the array. Filling an array of 1,000 buttons and bars allocated this many blocks:

| Array | Heap blocks |
| --- | --- |
| `Array<Item>` | 1 |
| `Array<any Widget>` | 1,001 |

A number, a `String` and a record of two `Int64` fields are stored in the element itself, without a block of their own.

---

From https://vyrn-lang.github.io/guide/unions.html — generated by `site/export.vyrn` from the Vyrn repository.
