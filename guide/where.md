# Conditions with where

Every place a `where` can stand: types, fields, parameters, results, local values, loops and generic types.

## All places

A `where` adds a condition to a type, a function, a local value or a loop. It stands after the thing it describes, and `value` is the value being checked:

| Where it stands | Example |
| --- | --- |
| [a type](#type) | `type Volume = Int64 where 0 <= value <= 100` |
| [a field](#fields) | `guests: Int64 where value >= 1` |
| [all fields together](#fields) | `} where arrives < leaves` |
| [a parameter or a result](#functions) | `i: Int64 where 0 <= value < xs.length` |
| [a `let`](#let) | `let last: Int64 where value < queue.length = ..` |
| [a loop](#loops) | `while low < high where 0 <= low` |
| [a generic type](#generic) | `type Sized<T, n: Int64> = Array<T> where value.length == n` |

## On a type

Each value of the type keeps the rule:

```vyrn
import { print } from "std/io"

type Volume = Int64 where 0 <= value <= 100

fn play(volume: Volume) {
    print("play at \{volume}")
}

fn main() -> Int64 {
    play(80)
    for typed in [30, 200] {
        match Volume?(typed) {
            Some(volume) => play(volume),
            None => print("\{typed} is too loud"),
        }
    }
    return 0
}
```

Built output:

```
play at 80
play at 30
200 is too loud
```

1. `play(80)` The compiler checks the number, so the program runs no check here.
2. `Volume?(typed)` An `Option<Volume>`: `None` if the rule fails. Use it for input.

`Volume(typed)` returns a `Volume` directly and ends the program if the rule fails.

## On fields

A field can have a rule of its own. A `where` after the closing brace compares several fields:

```vyrn
import { print } from "std/io"

type Stay = {
    guests: Int64 where value >= 1,
    arrives: Int64,
    leaves: Int64,
} where arrives < leaves

fn nights(stay: Stay) -> Int64 {
    return stay.leaves - stay.arrives
}

fn main() -> Int64 {
    print(nights(Stay { guests: 2, arrives: 10, leaves: 14 }))
    return 0
}
```

Built output:

```
4
```

1. `where value >= 1` Only about `guests`.
2. `where arrives < leaves` Names the fields directly, without `value`.

A record with fixed numbers is checked by the compiler:

```console
$ vyrn check site/refused/wherestay.vyrn
site/refused/wherestay.vyrn:4:16: `Stay { .. }` violates `where inOrder: arrives < leaves`
```

## Several rules with names

`where` can be repeated, and each rule can have a name:

```vyrn
import { print } from "std/io"

type Password = String
    where long: value.byteLength >= 8
    where digit: value =~ ".*[0-9].*"

fn main() -> Int64 {
    for check in checkRules<Password>("correct horse") {
        print("\{check.rule}: \{check.holds}")
    }
    return 0
}
```

Built output:

```
Password.long: Some { value: true }
Password.digit: Some { value: false }
```

1. `long:` The name appears in error messages.
2. `=~` Tests the text against a pattern.
3. `checkRules<Password>` Tests every rule, as a list next to a password field needs.

To check a whole form and collect all problems, use [`validate`](https://vyrn-lang.github.io/guide/errors.html#validation). Names are also the keys for [translated messages](https://vyrn-lang.github.io/web/translations.html).

## With your own function

A rule can call a function from the same file that returns a `Bool`:

```vyrn
import { print } from "std/io"

fn evenDigits(text: String) -> Bool {
    let mut sum = 0
    for b in text.bytes() {
        if b < '0' || b > '9' {
            return false
        }
        sum += Int64(b - '0')
    }
    return sum % 2 == 0
}

type Voucher = String where evenDigits(value)

fn main() -> Int64 {
    for text in ["1234", "1235", "12a"] {
        print(Voucher?(text))
    }
    return 0
}
```

Built output:

```
Some { value: 1234 }
None
None
```

1. `fn evenDigits` An ordinary function. It must not print, read files or change anything outside.
2. `where evenDigits(value)` Runs each time a `Voucher` is made.

## If a rule fails

The result depends on when the value is known and on how it is made:

| The value | What happens |
| --- | --- |
| is written in the program and breaks the rule | the program does not compile |
| is proved by an `if` or another rule | no check runs |
| is known only at run time | a check runs, and the program ends if it fails |
| is made with `Volume?(n)` | the result is `None` |
| is checked with `validate` | the result lists each broken rule |

## On parameters and results

A condition on a parameter is the duty of the caller. A condition after the result type is a promise of the function. [Rules the compiler proves](https://vyrn-lang.github.io/guide/rules.html) explains both, with promises about a changed parameter and about each case of an `Option`.

## On a let

A `let` with a condition keeps it until its last use, even if other values change:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let mut queue = [4, 8, 15]
    let last: Int64 where 0 <= value < queue.length = queue.length - 1
    queue.push(16)
    print(queue[last])
    return 0
}
```

Built output:

```
15
```

1. `let last: Int64 where` `last` must stay a valid index.
2. `queue.push(16)` A longer array keeps the condition.
3. `queue[last]` Reads without a bounds check.

The compiler refuses a change that could break the condition, such as `queue.pop()`:

```console
$ vyrn check site/refused/brokenpromise.vyrn
site/refused/brokenpromise.vyrn:4:0: `queue` may break the promise of `last` on line 3, which is read later; prove it or end `last` first: it needs `queue.length >= 3`, and the compiler cannot show that here
```

## On a loop

The condition of a loop holds at the start of every turn. The compiler has to prove it, and no check runs:

```vyrn
import { print } from "std/io"

fn same(text: String) -> Bool {
    let mut low = 0
    let mut high = text.byteLength - 1
    while low < high where 0 <= low && high < text.byteLength {
        if text[low] != text[high] {
            return false
        }
        low += 1
        high -= 1
    }
    return true
}

fn main() -> Int64 {
    print(same("level"))
    print(same("lever"))
    return 0
}
```

Built output:

```
true
false
```

1. `where 0 <= low && high < text.byteLength` True before the first turn and after each turn.
2. `text[low] != text[high]` Both reads are in range, because `low < high` is true as well.

[Loop invariants](https://vyrn-lang.github.io/guide/invariants.html) shows conditions about all elements of an array, with `all` and `any`.

## On a generic type

A type can take a value as a parameter and compare with it:

```vyrn
import { print } from "std/io"

type Sized<T, n: Int64> = Array<T> where value.length == n

fn add(a: Array<Int64>, b: Sized<Int64, a.length>) -> Array<Int64> {
    let mut out: Array<Int64> = []
    for i in 0..a.length {
        out.push(a[i] + b[i])
    }
    return out
}

fn main() -> Int64 {
    print(add([1, 2, 3], [10, 20, 30]))
    return 0
}
```

Built output:

```
[11, 22, 33]
```

1. `n: Int64` A parameter in small letters is a value.
2. `Sized<Int64, a.length>` An array as long as `a`.
3. `b[i]` Needs no bounds check.

A `where` can also limit a type parameter, such as the [size of a packet](https://vyrn-lang.github.io/guide/generics.html).

---

From https://vyrn-lang.github.io/guide/where.html — generated by `site/export.vyrn` from the Vyrn repository.
