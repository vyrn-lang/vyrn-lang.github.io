# Values and types

Variables, numbers, text, and types that only accept valid values.

## Variables

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let name = "Ada"
    let mut visits = 1
    visits += 1
    print("\{name}: \{visits} visits")
    return 0
}
```

Built output:

```
Ada: 2 visits
```

1. `let name` Cannot be assigned again. The type comes from the value.
2. `let mut visits` Can be assigned again.

To use another type than the one of the value, write it after the name:

```vyrn
let small: Int8 = 100
```

## Numbers

| Kind | Types |
| --- | --- |
| signed integers | `Int8`, `Int16`, `Int32`, `Int64` |
| unsigned integers | `UInt8`, `UInt16`, `UInt32`, `UInt64` |
| floats | `Float32`, `Float64` |

`42` is an `Int64`. Two types cannot be mixed in one calculation:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let apples = 3
    let price = 0.5
    print(Float64(apples) * price)
    return 0
}
```

Built output:

```
1.5
```

1. `Float64(apples)` The conversion is the name of the type.

This program prints five results that often cause bugs:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let most: Int8 = 127
    print("7 / 2      = \{7 / 2}")
    print("127 + 1    = \{most + 1} in an Int8")
    print("UInt8(300) = \{UInt8(300)}")
    print("Int64(2.9) = \{Int64(2.9)}")
    print("0.1 + 0.2  = \{0.1 + 0.2}")
    return 0
}
```

Built output:

```
7 / 2      = 3
127 + 1    = -128 in an Int8
UInt8(300) = 44
Int64(2.9) = 2
0.1 + 0.2  = 0.30000000000000004
```

1. `7 / 2` Drops the fraction.
2. `most + 1` Too large for an `Int8`, and wraps around to the other end of the range.
3. `UInt8(300)` Wraps around too. The program continues.
4. `Int64(2.9)` Drops the fraction, without rounding.
5. `0.1 + 0.2` 64-bit float arithmetic, the same as in JavaScript or Python.

Division of an integer by zero stops the program.

## Ways to write a number

These are all ordinary numbers after compiling:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    print(1_000_000)
    print(0xff)
    print(0b1010)
    print('A')
    print(1.5e3)
    return 0
}
```

Built output:

```
1000000
255
10
65
1500.0
```

1. `1_000_000` Underscores are ignored.
2. `0xff` Hexadecimal.
3. `0b1010` Binary.
4. `'A'` The byte of an ASCII letter, as a `UInt8`.
5. `1.5e3` 1.5 times 1000.

## Bits

Several yes-or-no settings fit into one number, with a bit for each:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let read: UInt8 = 0b001
    let write: UInt8 = 0b010
    let mut allowed = read | write
    print(allowed & write != 0)
    allowed = allowed & ~write
    print(allowed)
    print(allowed.popcount())
    print(1 << 10)
    return 0
}
```

Built output:

```
true
1
1
1024
```

1. `read | write` The bits that are set in at least one.
2. `allowed & write != 0` Tests a bit.
3. `allowed & ~write` Clears a bit.
4. `popcount()` The number of bits that are set.
5. `1 << 10` Moves the bits 10 places to the left.

`clz()` counts the zeros before the highest set bit, and `ctz()` those after the lowest one.

## Prices

`Decimal` stores decimal fractions exactly:

```vyrn
import { print } from "std/io"
import { Decimal, HalfUp } from "std/decimal"

fn main() -> Int64 {
    let Some(price) = Decimal.parse("19.90") else { return 1 }
    let Some(rate) = Decimal.parse("0.2") else { return 1 }
    let total = price + price * rate
    print(total.toFixed(2))

    let share = total.divide(Decimal.of(7), 2, HalfUp)
    print(share.toFixed(2))
    return 0
}
```

Built output:

```
23.88
3.41
```

1. `price + price * rate` Addition, subtraction and multiplication do not round.
2. `divide` A quotient can have endless digits. The call names the number of decimals and the way to round.

| For | Use |
| --- | --- |
| a float with two decimals | `toFixed(x, 2)` from [std/numbers](https://vyrn-lang.github.io/docs/std/numbers.html) |
| whole numbers of any size | [std/bigint](https://vyrn-lang.github.io/docs/std/bigint.html) |
| `min`, `max`, `pow`, logarithms, trigonometry | [std/math](https://vyrn-lang.github.io/docs/std/math.html) |

## True and false

A condition has the type `Bool`, and a number is not a condition. Write `if n != 0`.

| Operator | True if |
| --- | --- |
| `a && b` | both are true |
| `a \|\| b` | at least one is true |
| `!a` | `a` is false |

Comparisons can be chained: `1 <= n <= 10` is true if both are, and `n` is computed once.

## Text

A `String` is UTF-8, where a letter such as `ï` takes two bytes:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    let word = "naïve"
    print("\{word.charCount()} characters, \{word.byteLength} bytes")
    return 0
}
```

Built output:

```
5 characters, 6 bytes
```

Special characters and longer texts have their own forms:

```vyrn
import { print } from "std/io"

fn main() -> Int64 {
    print("one\ttab, a \"quote\" and \u{1F600}")
    print("""a "quoted" word""")
    print("two
lines")
    return 0
}
```

Built output:

```
one	tab, a "quote" and 😀
a "quoted" word
two
lines
```

1. `\t` A tab. `\n` starts a new line, and `\"` is a quote.
2. `\u{1F600}` A character by its Unicode number.
3. `"""` Quotes need no backslash inside three quotes.
4. `"two` A text can continue on the next line.

Positions in a string are counted in bytes, and a position can fall in the middle of a letter:

```vyrn
import { print } from "std/io"
import { OutOfRange, SplitsCharacter } from "std/strings"

fn cut(s: String, from: Int64, to: Int64) -> String {
    return match s.slice(from, to) {
        Ok(part) => part,
        Err(OutOfRange(at)) => "byte \{at} is past the end",
        Err(SplitsCharacter(at)) => "byte \{at} is inside a character",
    }
}

fn main() -> Int64 {
    print(cut("naïve", 0, 2))
    print(cut("naïve", 0, 3))
    print(cut("naïve", 0, 9))
    return 0
}
```

Built output:

```
na
byte 3 is inside a character
byte 9 is past the end
```

1. `s.slice(from, to)` The bytes from `from` up to `to`, without the last.
2. `Err(OutOfRange(at))` The string is shorter.
3. `Err(SplitsCharacter(at))` The position is inside a letter.

[std/strings](https://vyrn-lang.github.io/docs/std/strings.html) lists the other functions, such as `split` and `trim`.

## Types with a rule

An `Age` is an `Int64` of at least 18:

```vyrn
import { print } from "std/io"

type Age = Int64 where value >= 18

fn admit(age: Age) {
    print("admitted at \{age}")
}

fn main() -> Int64 {
    admit(Age(30))

    let typed = 5
    if let Some(age) = Age?(typed) {
        admit(age)
    } else {
        print("\{typed} is too young")
    }
    return 0
}
```

Built output:

```
admitted at 30
5 is too young
```

1. `fn admit` Needs no check of its own, because each `Age` has passed the rule.
2. `Age(30)` Checked at compile time.
3. `Age?(typed)` Checked at run time. The result is `None` if the rule fails.

A number in the source that breaks the rule does not compile:

```console
$ vyrn check site/refused/tooyoung.vyrn
site/refused/tooyoung.vyrn:4:13: 5 does not satisfy `Age` (predicate `where value >= 18` is false)
```

[Errors](https://vyrn-lang.github.io/guide/errors.html) covers `Option`, and [Rules the compiler proves](https://vyrn-lang.github.io/guide/rules.html) covers `where`.

---

From https://vyrn-lang.github.io/guide/values.html — generated by `site/export.vyrn` from the Vyrn repository.
