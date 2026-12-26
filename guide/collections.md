# Arrays and maps

Grow an array, sort and filter it, count with a map, and use your own type as a key.

## Arrays

```vyrn
// An array is subject-first: `xs.push(x)`, `xs[i]`, `xs.length`, `xs.pop()`.
// `pop` answers `Option`, because an empty array has nothing to give.

export fn demo() -> String {
    let mut xs: Array<Int64> = [1, 2, 3]
    xs.push(4)
    xs[0] = 10

    let mut total = 0
    for x in xs {
        total = total + x
    }

    let last = match xs.pop() {
        Some(v) => v.toString(),
        None => "nothing",
    }

    return String.join(["length \{xs.length}", "total \{total}", "popped \{last}"], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
length 3
total 19
popped 4
```

`xs[i]` is checked, and an index outside the array stops the program. `pop()` gives an `Option`, because an empty array has nothing to give.

`[1, 2, 3]` on its own has a fixed length of three. Write the type, `let xs: Array<Int64> = [1, 2, 3]`, when the array should grow.

## Work on a whole array

```vyrn
// The usual work on an array. Each call that returns an array leaves the one it
// reads alone; `append` takes its argument.
type Player = { name: String, points: Int64 }

export fn demo() -> String {
    let players: Array<Player> = [Player("Ada", 41), Player("Grace", 87), Player("Alan", 63)]
    let byPoints = players.sortBy(p -> 0 - p.points)
    let names = byPoints.map(p -> p.name.copy())
    let passed = players.filter(p -> p.points > 50)
    let best = players.fold(0, (top, p) -> if p.points > top { p.points } else { top })

    let mut queue: Array<String> = ["first"]
    queue.append(["second", "third"])
    let taken = queue.swapRemove(0) // the last element fills the hole

    return String.join([
        String.join(names, ", "),
        "\{passed.length} passed, best \{best}",
        "all named: \{players.all(p -> p.name.byteLength > 0)}",
        "took \{taken}, left \{String.join(queue, ", ")}",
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
Grace, Alan, Ada
2 passed, best 87
all named: true
took first, left third, second
```

`map`, `filter` and `sortBy` return a new array. `sortWith` takes a function that compares two elements. `append` takes the array you give it, because it moves the elements.

`swapRemove(i)` is fast because it fills the hole with the last element, so the order changes. [std/arrays](https://vyrn-lang.github.io/docs/std/arrays.html) has the full list.

## Small arrays

`SmallArray<T, 8>` holds the first eight elements in place and asks for memory only when there are more. It has the same functions. Use it for lists that are nearly always short.

## Maps

A `Map<K, V>` keeps its keys in the order they came. `m[k]` gives an `Option<V>`, and `m[k] = v` adds or replaces.

```vyrn
// `Map<String, V>` keeps insertion order. A lookup answers `Option<V>`, so a
// missing key is a value you handle and never a null you forget.

fn score(m: Map<String, Int64>, k: String) -> String {
    return match m[k] {
        Some(v) => v.toString(),
        None => "none",
    }
}

export fn demo() -> String {
    let mut scores: Map<String, Int64> = [:]
    scores["ada"] = 5
    scores["grace"] = 8
    scores["ada"] = 6 // an update keeps the original slot

    let mut order: Array<String> = []
    for k in scores.keys() {
        order.push(k)
    }
    let keys = String.join(order, ", ")
    let ada = score(scores, "ada")
    let hopper = score(scores, "hopper")

    return String.join([
        "keys    \{keys}",
        "ada     \{ada}",
        "hopper  \{hopper}",
        "length  \{scores.length}",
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
keys    ada, grace
ada     6
hopper  none
length  2
```

## Count, test and remove

`for k in m` visits the keys. `??` gives the value to use when a key is absent, which makes counting one line.

```vyrn
// A key is any type that says how to hash itself. Here a record is one, and its
// `impl`s have no body: the compiler derives them from the fields.
type Seat = { row: Int64, letter: String }

impl Eq for Seat {}

impl Hashable for Seat {}

fn countWords(text: String) -> Map<String, Int64> {
    let mut counts: Map<String, Int64> = [:]
    for word in text.splitWhitespace() {
        counts[word] = (counts[word] ?? 0) + 1
    }
    return counts
}

export fn demo() -> String {
    let counts = countWords("the cat and the dog and the bird")
    let mut lines: Array<String> = []
    for word in counts {
        let n = counts[word] ?? 0
        if n > 1 {
            lines.push("\{word} \{n}")
        }
    }

    let mut taken: Map<Seat, String> = [:]
    taken[Seat(12, "A")] = "Ada"
    let free = !taken.has(Seat(12, "B"))
    let gone = taken.remove(Seat(12, "A"))
    lines.push("12B free: \{free}, 12A removed: \{gone}, left: \{taken.length}")
    return String.join(lines, "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
the 3
and 2
12B free: true, 12A removed: true, left: 0
```

A key can be a `String`, an `Int64`, or a type of yours that has `Hashable`. The two `impl`s without a body are enough. A float cannot be a key, because `NaN` is not equal to itself.

In JSON a map is an object. See [JSON and validation](https://vyrn-lang.github.io/guide/json.html).

---

From https://vyrn-lang.github.io/guide/collections.html — generated by `site/export.vyrn` from the Vyrn repository.
