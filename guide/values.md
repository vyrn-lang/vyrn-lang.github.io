# Values and types

Names, numbers, text and conversions, and types that carry the rule a value must pass.

## Names

`let` names a value once. `let mut` names a place you may assign again. Assigning to a plain `let` is an error, so a reader knows at the declaration whether a value can change.

```vyrn
// `let` names a value once. `let mut` names a place you can assign again.
export fn demo() -> String {
    let name = "Ada"
    let mut visits = 1
    visits = visits + 1

    // The same name again is a new binding, here with another type.
    let visits = "\{visits} visits"
    return "\{name}: \{visits}"
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
Ada: 2 visits
```

A type comes from the value. Write one where you want another: `let small: Int8 = 100`.

## Numbers

A number type states its width: `Int8` to `Int64`, `UInt8` to `UInt64`, `Float32` and `Float64`. A plain `42` is an `Int64`, and a plain `2.5` is a `Float64`.

Two numbers in one sum have the same type. A conversion is a call named after the target, so you can see each place where a value may change.

```vyrn
// Every number type states its width. There is no unsized `Int`.

export fn demo() -> String {
    let small: Int8 = 100
    let count: Int64 = 9007199254740993
    let ratio: Float64 = 0.1 + 0.2
    let flag = 7 > 3

    // A conversion is written, never implied.
    let widened = Int64(small) + 1

    return String.join([
        "small  \{small}",
        "widened \{widened}",
        "count  \{count}",
        "ratio  \{ratio}",
        "flag   \{flag}",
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
small  100
widened 101
count  9007199254740993
ratio  0.30000000000000004
flag   true
```

Some results may surprise you:

- Integers wrap at their width. There is no overflow error.
- `/` on integers drops the fraction, and dividing by zero stops the program.
- A conversion to a smaller type cuts the value.
- `0.1 + 0.2` prints `0.30000000000000004`. That is what a `Float64` holds, in the fewest digits that read back the same. To print two decimals, call `toFixed(x, 2)` from [std/num](https://vyrn-lang.github.io/docs/std/num.html).

```vyrn
// Each integer type wraps at its own width. A literal takes the type of the
// value beside it.
export fn demo() -> String {
    let top: Int8 = 127
    let byte = UInt8(300)
    let mask = 0b1111_0000 & 0xff
    let cut = Int64(2.9)

    return String.join([
        "127 + 1 as Int8      \{top + 1}",
        "300 as UInt8         \{byte}",
        "7 / 2 and 7 % 2      \{7 / 2} and \{7 % 2}",
        "-7 % 2               \{-7 % 2}",
        "0b1111_0000 & 0xff   \{mask}",
        "2.9 as Int64         \{cut}",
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
127 + 1 as Int8      -128
300 as UInt8         44
7 / 2 and 7 % 2      3 and 1
-7 % 2               -1
0b1111_0000 & 0xff   240
2.9 as Int64         2
```

When a value must not wrap or be cut, give it a type with a rule, as below, or see [Rules the compiler proves](https://vyrn-lang.github.io/guide/rules.html).

## True and false

A `Bool` is `true` or `false`. Combine them with `&&`, `||` and `!`. A number or a text is never a condition: write `n != 0`.

## Text

A `String` is UTF-8. `byteLength` counts bytes, and `charCount()` counts characters. They agree on plain English text and differ on the rest.

```vyrn
// A String is UTF-8 bytes. `byteLength` counts bytes, `charCount()` counts
// characters, and the two differ the moment the text leaves ASCII.

export fn demo() -> String {
    let name = "Ada"
    let mixed = "naïve"
    let parts = "a,b,c".split(",")
    let rejoined = String.join(parts, " + ")

    return String.join([
        "upper     \{name.toUpper()}",
        "bytes     \{mixed.byteLength}",
        "chars     \{mixed.charCount()}",
        "parts     \{parts.length}",
        "rejoined  \{rejoined}",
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
upper     ADA
bytes     6
chars     5
parts     3
rejoined  a + b + c
```

Every position in a string is a count of bytes. `slice` tells you when a cut would fall inside a character, and `substring` is for positions you got from a search.

```vyrn
// Offsets into a String are byte offsets. `slice` refuses to cut a character
// in half, and `chars` walks the characters.
import { OutOfRange, SplitsCharacter } from "std/strings"

fn firstWord(s: String) -> String {
    return match s.indexOf(" ") {
        Some(at) => s.substring(0, at),
        None => s.copy(),
    }
}

fn cut(s: String, from: Int64, to: Int64) -> String {
    return match s.slice(from, to) {
        Ok(part) => part,
        Err(OutOfRange(at)) => "\{at} is outside the text",
        Err(SplitsCharacter(at)) => "\{at} is inside a character",
    }
}

export fn demo() -> String {
    let line = "  naïve plan  ".trim()
    return String.join([
        firstWord(line),
        cut(line, 0, 3),
        cut(line, 0, 2),
        "byte 0 is \{line[0]}, and there are \{line.chars().length} characters",
        "7".padStart(3, "0"),
        "plan" + "s",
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
naïve
3 is inside a character
na
byte 0 is 110, and there are 10 characters
007
plans
```

[std/strings](https://vyrn-lang.github.io/docs/std/strings.html) lists the rest.

## Types with a rule

`where` gives a type a rule. `value` is the value being checked.

```vyrn
// A `where` clause is part of the type. The compiler proves a constant or
// refuses it, and `Age?(n)` is the total form for input nobody controls.

type Age = Int64 where value >= 18

fn admit(n: Int64) -> String {
    return match Age?(n) {
        Some(a) => "admitted at \{a}",
        None => "refused at \{n}",
    }
}

export fn demo() -> String {
    let ok = Age(30) // proven while it compiles, so no check is emitted
    // let bad = Age(5) // the compiler refuses this line
    return String.join(["ok \{ok}", admit(25), admit(5)], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
ok 30
admitted at 25
refused at 5
```

`Age(30)` is checked while the program compiles. `Age(5)` is refused then too:

```
$ vyrn check site/refused/tooyoung.vyrn
site/refused/tooyoung.vyrn:4:13: 5 does not satisfy `Age` (predicate `where value >= 18` is false)
```

A value the program reads is not known yet, so ask with `Age?(n)`, which gives an `Option<Age>`. After that, no function that takes an `Age` checks it again.

---

From https://vyrn-lang.github.io/guide/values.html — generated by `site/export.vyrn` from the Vyrn repository.
