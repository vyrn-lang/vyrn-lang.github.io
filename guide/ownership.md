# Ownership

Every value that owns memory has one owner. One word on a parameter says what a function does with it, and the compiler frees it.

## One owner

A `String`, an array, a map, and a record that holds one of them own memory. Such a value has one owner at a time:

- `let b = a` moves the value to `b`, and `a` is gone.
- `let b = a.copy()` makes a second value, and both stay.
- When the owner's block ends, the memory goes back.

A number, a `Bool`, or a record of them owns no memory. It is copied, and you never think about it.

```vyrn
// A value that owns memory has one owner. Assigning it, returning it or giving
// it to a `consume` parameter moves it.
type Note = { title: String, lines: Array<String> }

fn titled(title: consume String) -> Note {
    return Note { title: title, lines: [] }
}

fn finish(n: consume Note) -> String {
    return "\{n.title} (\{n.lines.length} lines)"
}

export fn demo() -> String {
    let title = "Plan"
    let mut draft = titled(title.copy()) // `titled` keeps what it is given
    draft.lines.push("ship it")

    let kept = draft.copy() // two notes from here on
    draft.lines.push("then rest")

    let done = finish(draft) // `draft` is gone after this line
    return String.join([title, done, finish(kept)], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
Plan
Plan (2 lines)
Plan (1 lines)
```

## Three words

A parameter says what the function does with the value:

- `read` looks at it. This is the default, so you rarely write it.
- `modify` changes it, and the caller sees the change.
- `consume` takes it. The caller cannot use it again.

```vyrn
// A parameter's capability states what the function does with the value:
// `read` observes it, `modify` changes it in place, `consume` takes it.

type Ticket = { id: Int64, seats: Int64 }

fn seatCount(t: read Ticket) -> Int64 {
    return t.seats
}

fn addSeat(t: modify Ticket) {
    t.seats = t.seats + 1
}

fn redeem(t: consume Ticket) -> Int64 {
    return t.id
}

export fn demo() -> String {
    let mut t = Ticket { id: 7, seats: 1 }
    addSeat(t)
    let before = seatCount(t)
    let id = redeem(t)
    // seatCount(t) here is a compile error: `redeem` consumed t.
    return String.join(["seats \{before}", "redeemed \{id}"], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
seats 2
redeemed 7
```

Which one do you need? Start with none. Write `modify` when the function's job is to change the value. Write `consume` when the function stores the value or gives it away, because then the caller decides whether to hand over its own or a copy.

## What the compiler refuses

It names the place and the line that took the value:

```
$ vyrn check site/refused/usedafter.vyrn
site/refused/usedafter.vyrn:10:0: `t.id` is used here but was already consumed by `redeem(..)` on line 9
  (a `consume` parameter takes ownership; the value can't be used afterward)
```

There are three ways to fix that. Read what you need before the call, pass `t.copy()`, or let the function take `read`. `vyrn fix` writes the `copy()` for you.

A call also cannot take one value twice when it changes it: `f(p, p.name)` is refused if `f` modifies `p`.

## Loops

`for x in xs` lends each element, so `xs` is still there after the loop. To keep an element, copy it. `for x in consume xs` hands each element over, and `xs` is gone.

## Run code when a value goes

`impl Owned` gives a type a `release`, which the compiler calls once, on every way out. Use it to close, unlock or count.

```vyrn
// `impl Owned` says what happens when a value's owner goes. The compiler calls
// `release` once, on every way out of the scope.
import { print } from "std/io"

type Lock = { name: String }

impl Owned for Lock {
    fn release(consume self) {
        print("unlock \{self.name}")
    }
}

fn withdraw(cents: Int64) -> Int64 {
    let lock = Lock { name: "account" }
    if cents > 100 {
        print("refused")
        return 0
    }
    print("paid \{cents}")
    return cents
}

fn main() -> Int64 {
    let a = withdraw(500)
    let b = withdraw(40)
    print("total \{a + b}")
    return 0
}
```

```
$ vyrn run site/guide/owned.vyrn
refused
unlock account
paid 40
unlock account
total 40
```

## Regions

A `region` frees everything made inside it at its closing brace, in one step. It suits a loop that builds many short-lived values.

```vyrn
// A `region` block frees a whole group of allocations at its closing brace. The
// strings built inside it go back at one known point, not at a collector's
// convenience.
export fn demo() -> String {
    let head = "line "
    let mut widest = 0

    region {
        let mut i = 0
        while i < 1000 {
            let row = head + i.toString()
            if row.byteLength > widest {
                widest = row.byteLength
            }
            i = i + 1
        }
    }

    return "1000 strings built, widest \{widest} bytes, all freed at the brace"
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
1000 strings built, widest 8 bytes, all freed at the brace
```

A value that must live longer cannot be stored outside from inside the block. The compiler refuses it.

## See what it costs

Move the pointer over a name in the editor, and it shows whether the value is freed and where. `vyrn why --cost file.vyrn` lists every line that allocates or copies.

---

From https://vyrn-lang.github.io/guide/ownership.html — generated by `site/export.vyrn` from the Vyrn repository.
