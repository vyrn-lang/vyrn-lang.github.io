# Arrays and maps

Arrays that grow, sorting and filtering, small arrays, maps with your own types as keys, sets, queues and ring buffers.

## Arrays

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let mut xs: Array<Int64> = [1, 2, 3]
    xs.push(4)
    xs[0] = 10

    let mut total = 0
    for x in xs {
        total += x
    }
    print("\{xs.length} numbers, \{total} in all")

    if let Some(last) = xs.pop() {
        print("took \{last}, \{xs.length} left")
    }
    return 0
}
```

Built output:

```
4 numbers, 19 in all
took 4, 3 left
```

1. `Array<Int64>` Written out, because `[1, 2, 3]` alone is an array with a fixed length of three.
2. `xs[0] = 10` An index outside the array stops the program.
3. `xs.pop()` An `Option`, which is `None` for an empty array.

## Work on a whole array

```vyrn
import { print } from "std/io"

type Player = { name: String, points: Int64 }

fn main() -> Int64 {
    let players: Array<Player> = [Player("Ada", 41), Player("Grace", 87), Player("Alan", 63)]

    let best = players.sortBy(p -> -p.points)
    print(String.join(best.map(p -> p.name.copy()), ", "))

    let passed = players.filter(p -> p.points > 50)
    print("\{passed.length} passed")

    let total = players.fold(0, (sum, p) -> sum + p.points)
    print("\{total} points in all")
    return 0
}
```

Built output:

```
Grace, Alan, Ada
2 passed
191 points in all
```

1. `players.sortBy` Returns a new array, and `players` keeps its order. The minus puts the largest first.
2. `players.filter` Keeps the elements for which the function returns `true`.
3. `players.fold` Combines all elements into one value, starting with 0.

Two functions change an array in place:

| Call | Effect |
| --- | --- |
| `a.append(b)` | moves the elements of `b` to the end of `a` |
| `a.swapRemove(i)` | removes one element and puts the last one in its place |

To sort by comparing two elements, pass a function to `sortWith`. [std/arrays](https://vyrn-lang.github.io/docs/std/arrays.html) lists all functions.

## Small arrays

A `SmallArray` stores its first elements inside the value. It suits lists that are short in most cases:

```vyrn
import { SmallArray } from "std/collections/small-array"

let mut tags: SmallArray<String, 8> = []
tags.push("new")
```

Heap memory is allocated when a ninth element is added. [std/collections/small-array](https://vyrn-lang.github.io/docs/std/collections/small-array.html) lists its functions. If there are never more than eight, use `BoundedArray<String, 8>`, which needs no import and never allocates.

## Maps

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let mut scores: Map<String, Int64> = [:]
    scores["ada"] = 5
    scores["grace"] = 8
    scores["ada"] = 6

    if let Some(score) = scores["ada"] {
        print("ada has \{score}")
    }
    print("hopper has \{scores["hopper"] ?? 0}")
    print("names: \{String.join(scores.keys(), ", ")}")
    return 0
}
```

Built output:

```
ada has 6
hopper has 0
names: ada, grace
```

1. `[:]` An empty map.
2. `scores["ada"] = 6` Replaces the value and keeps the key's place.
3. `if let Some(score)` Reading a key returns an `Option`, because the key may be missing.
4. `?? 0` The value for a missing key.
5. `scores.keys()` The order in which the keys were first added.

In JSON, a map is an object. Its keys can be strings, integers or `Bool`. See [JSON and validation](https://vyrn-lang.github.io/guide/json.html).

## Count, test and remove

```vyrn
import { print } from "std/io"

type Seat = { row: Int64, letter: String }

fn countWords(text: String) -> Map<String, Int64> {
    let mut counts: Map<String, Int64> = [:]
    for word in text.splitWhitespace() {
        counts.getOrInsert(word, 0) += 1
    }
    return counts
}

fn main() -> Int64 {
    let counts = countWords("the cat and the dog")
    for e in counts.entries() {
        print("\{e.key}: \{e.value}")
    }

    let mut taken: Map<Seat, String> = [:]
    taken[Seat(12, "A")] = "Ada"
    print("12B is taken: \{taken.has(Seat(12, "B"))}")
    return 0
}
```

Built output:

```
the: 2
cat: 1
and: 1
dog: 1
12B is taken: false
```

1. `Map<Seat, String>` A record is a key if all its fields can be.
2. `counts.getOrInsert(word, 0) += 1` Changes the value in the map. A missing key is added with 0 first.
3. `counts.entries()` The keys with their values. `for word in counts` visits the keys alone.
4. `taken.has(` Tests for a key. `taken.remove(k)` removes one.

The same call works for a map of arrays:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let mut byLetter: Map<String, Array<String>> = [:]
    for name in ["Ada", "Alan", "Grace"] {
        byLetter.getOrInsert(name.substring(0, 1), []).push(name.copy())
    }
    print("A: \{byLetter["A"] ?? []}")
    return 0
}
```

Built output:

```
A: [Ada, Alan]
```

1. `[]).push(` Adds to the array in the map. Nothing is copied or stored back.

`Float64` cannot be a key. `NaN` is not equal to itself, and an entry stored under it could not be found again.

## Your type as a key

A record can be a key without further code. Write both `impl`s if two different values count as the same key:

```vyrn
import { print } from "std/io"

type City = { name: String }

impl Eq for City {
    fn eq(self, other: City) -> Bool {
        return self.name.toLower() == other.name.toLower()
    }
}

impl Hashable for City {
    fn hash(self) -> UInt64 {
        return self.name.toLower().hash()
    }
}

fn main() -> Int64 {
    let mut visits: Map<City, Int64> = [:]
    visits[City("Oslo")] = 2
    print(visits[City("OSLO")] ?? 0)
    return 0
}
```

Built output:

```
2
```

1. `impl Eq for City` Ignores upper and lower case.
2. `impl Hashable for City` Equal keys need the same hash, so it ignores case too.
3. `City("OSLO")` Finds the entry of `Oslo`.

## Sets

A `Set` holds each value once:

```vyrn
import { print } from "std/io"
import { Set } from "std/collections/set"

fn main() -> Int64 {
    let mut seen: Set<String> = Set.of(["pear", "fig"])
    print(seen.add("fig"))
    print(seen.add("kiwi"))
    print("\{seen.length} fruits")

    let green = Set.of(["kiwi", "lime"])
    for fruit in seen.intersection(green) {
        print("\{fruit} is in both")
    }
    return 0
}
```

Built output:

```
false
true
3 fruits
kiwi is in both
```

1. `seen.add("fig")` `false`, because the value is already in the set.
2. `seen.intersection(green)` The values of both sets. `union` and `difference` work the same way.

The values keep the order in which they were added. A set takes the same types as the keys of a map.

A `BitSet` holds whole numbers from 0 up, and takes one bit for each:

```vyrn
import { print } from "std/io"
import { BitSet } from "std/collections/bit-set"

fn main() -> Int64 {
    let mut taken: BitSet = [3, 64, 7]
    print(taken.add(7))
    print(taken)
    print(taken.next(8) ?? -1)
    return 0
}
```

Built output:

```
false
{3, 7, 64}
64
```

1. `BitSet = [3, 64, 7]` The set keeps its numbers in order of size.
2. `taken.next(8)` The smallest number that is 8 or more.

It is faster than a `Set<Int64>`. Its memory grows with the largest number: a set that holds 8,000,000 takes a megabyte.

## Queues

A `Deque` adds and removes values at both ends:

```vyrn
import { print } from "std/io"
import { Deque } from "std/collections/deque"

fn main() -> Int64 {
    let mut line = Deque.of(["Ana", "Ben"])
    line.pushBack("Cleo")
    line.pushFront("Dan")
    print(line.popFront() ?? "nobody")
    print("\{line.length} wait, \{line[0]} is next")
    return 0
}
```

Built output:

```
Dan
3 wait, Ana is next
```

1. `line.pushFront("Dan")` Adds a value before the first one.
2. `line.popFront() ?? "nobody"` An `Option`, which is `None` for an empty deque.
3. `line[0]` An index counts from the front.

An array can be a queue too, but `removeAt(0)` moves every other element. A deque removes its first value in a constant number of steps on average.

## The last values

A `Ring` keeps a fixed number of values. Each new value replaces the oldest:

```vyrn
import { print } from "std/io"
import { Ring } from "std/collections/ring"

fn main() -> Int64 {
    let mut recent: Ring<Int64> = Ring.of(3)
    for degrees in [18, 19, 21, 24] {
        recent.push(degrees)
    }
    print(recent.toArray())
    print("newest \{recent[recent.length - 1]}")
    return 0
}
```

Built output:

```
[19, 21, 24]
newest 24
```

1. `Ring.of(3)` The number of values to keep.
2. `recent.push(degrees)` Returns the value it replaced, or `None` while there is room.
3. `recent[recent.length - 1]` Index 0 is the oldest value.

## Priority queues

A `Heap` returns its smallest value first, in whatever order the values were added:

```vyrn
import { print } from "std/io"
import { Heap } from "std/collections/heap"

type Job = { name: String, due: Int64 }

impl Ord for Job {
    fn less(self, other: Job) -> Bool {
        return self.due < other.due
    }
}

fn main() -> Int64 {
    let mut jobs: Heap<Job> = Heap.of([])
    jobs.push(Job { name: "paint", due: 9 })
    jobs.push(Job { name: "clean", due: 2 })
    jobs.push(Job { name: "repair", due: 5 })
    while let Some(job) = jobs.pop() {
        print("day \{job.due}: \{job.name}")
    }
    return 0
}
```

Built output:

```
day 2: clean
day 5: repair
day 9: paint
```

1. `impl Ord for Job` The order of the heap. Here the job with the earliest day is the smallest.
2. `jobs.pop()` Removes the smallest value. `jobs.peek()` returns a copy of it.

Numbers and strings need no `impl Ord`. To take the largest value first, swap the two sides of the comparison in `less`.

---

From https://vyrn-lang.github.io/guide/collections.html — generated by `site/export.vyrn` from the Vyrn repository.
