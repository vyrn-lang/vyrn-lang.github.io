# Rules the compiler proves

Conditions on parameters and results: what the compiler proves, what it checks at run time, and what it refuses.

## Clauses

A `where` states what the caller has to provide, or what the function promises:

```vyrn
import { print } from "std/io"

/// The caller shows that `i` is in range, so the read runs no check.
fn get(xs: Array<Int64>, i: Int64 where 0 <= value < xs.length) -> Int64 {
    return xs[i]
}

/// Any module may call this with any `i`, so the read keeps its check.
export fn peek(xs: Array<Int64>, i: Int64) -> Int64 {
    return xs[i]
}

/// The body proves this clause, and every caller may use it.
fn clamp(n: Int64, top: Int64 where value >= 0) -> Int64 where 0 <= value <= top {
    if n < 0 {
        return 0
    }
    if n > top {
        return top
    }
    return n
}

/// The test supplies the length, `clamp` the range of the index.
fn nearest(xs: Array<Int64>, n: Int64) -> Int64 {
    if xs.length == 0 {
        return 0
    }
    return get(xs, clamp(n, xs.length - 1))
}

fn main() -> Int64 {
    let xs: Array<Int64> = [10, 20, 30]
    print(nearest(xs, 99))
    print(nearest(xs, -4))
    print(peek(xs, 1))
    return 0
}
```

Built output:

```
30
10
20
```

1. `fn get` A condition for the caller. `value` stands for the parameter.
2. `return xs[i]` Reads without a bounds check, because the condition states that `i` is in range.
3. `fn clamp` The `where` after the result type is a promise. `value` stands for the result.
4. `return get(xs, clamp` Compiles without a check, because of the `if` above and the promise of `clamp`.

[Conditions with where](https://vyrn-lang.github.io/guide/where.html) shows the other places for a `where`, such as types and fields.

## Proved, checked or refused

The compiler gives each condition one of three answers:

Only the middle case costs time in the running program

1. A condition (`i < xs.length`)
2. Proved (follows from the code, and costs nothing) or Checked (no proof; tested at run time, and the program stops if it is false) or Refused (a constant breaks it, or it cannot be tested; a compile error)

In a [proved module](https://vyrn-lang.github.io/guide/proved.html), a condition without a proof is refused as well.

A program that compiles can contain run-time checks. `vyrn why --cost` lists them:

```console
$ vyrn why --cost site/guide/rules.vyrn
...
fn peek(xs: Array<Int64>, i: Int64) -> Int64
   10           index check: it needs `i >= 0`, and `i` is a parameter, so the function cannot know what its callers pass; add `where value >= 0` to `i`, and each call checks it where the caller cannot show it
...
summary: allocating rows 1 (0 in loops), growing rows 0 (0 in loops), copies 0 (0 in loops), checks kept 1 (0 in loops), checks proved 6 (0 in loops)
...
```

`peek` is exported and has no clause. Its `i` can be any number, and the check stays. The editor shows the same information at the end of the line.

## Promise a change

A function that changes a parameter can say how. `old(..)` is the value before the call:

```vyrn
import { print } from "std/io"

fn add(xs: modify Array<Int64>, v: Int64) -> Unit where xs.length == old(xs.length) + 1 {
    xs.push(v)
}

fn main() -> Int64 {
    let mut xs = [1, 2]
    let n = xs.length
    add(xs, 7)
    print(xs[n])
    return 0
}
```

Built output:

```
7
```

1. `xs.length == old(xs.length) + 1` The array is one longer after the call.
2. `xs[n]` Needs no bounds check, because of this promise.

## A promise for each case

`==>` reads as "if the left side is true, so is the right side". It can describe what a `Some` contains:

```vyrn
import { print } from "std/io"

fn firstLarge(xs: Array<Int64>) -> Option<Int64>
        where value == Some(i) ==> i >= 0 && i < xs.length {
    for i in 0..xs.length {
        if xs[i] > 100 {
            return Some(i)
        }
    }
    return None
}

fn main() -> Int64 {
    let xs = [20, 150, 300]
    if let Some(i) = firstLarge(xs) {
        print("\{xs[i]} at \{i}")
    }
    return 0
}
```

Built output:

```
150 at 1
```

1. `value == Some(i) ==>` If there is a result, `i` is a valid index of `xs`.
2. `xs[i]` In this branch the compiler knows the range of `i`.

The function must be proved to keep such a promise, because no check at run time tests it.

## Name an index

The same range appears in many signatures. A generic type gives it a name:

```vyrn
import { print } from "std/io"

type Index<xs: Array<T>> = Int64 where 0 <= value < xs.length

fn find(names: Array<String>, name: String) -> Option<Index<names>> {
    for i in 0..names.length {
        if names[i] == name {
            return Some(i)
        }
    }
    return None
}

fn nameAt(names: Array<String>, i: Index<names>) -> String {
    return names[i].copy()
}

fn main() -> Int64 {
    let names = ["Ada", "Grace"]
    if let Some(i) = find(names, "Grace") {
        print(nameAt(names, i))
    }
    return 0
}
```

Built output:

```
Grace
```

1. `type Index<xs: Array<T>>` A number that is a valid index of the array `xs`.
2. `Option<Index<names>>` Each `Some` holds an index of `names`.
3. `i: Index<names>` Accepts only an index of the array before it.

[std/map/known-keys](https://vyrn-lang.github.io/docs/std/map/known-keys.html) has the same for the keys of a map.

## A promise that depends on a type

A promise can be limited to types with a certain protocol:

```vyrn
fn add(modify self, k: K) -> Bool where K: LawfulHash => self.has(k)
```

A `Set` declares its `add` like this. For other key types the function still works, but the caller learns nothing from the promise.

---

From https://vyrn-lang.github.io/guide/rules.html — generated by `site/export.vyrn` from the Vyrn repository.
