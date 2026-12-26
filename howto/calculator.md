# A calculator

Read a sum from text into a tree, and work it out. Three short modules.

## The tree

`1 + 2 * 3` is a sum whose right side is a product. A union that holds itself says so. An expression is a number, or a sign with an expression on each side.

```vyrn
// What a calculation is, and what it comes to.
export type Number = { export n: Int64 }

export type Op = { export sign: String, export left: Expr, export right: Expr }

export type Expr = Number | Op

export fn eval(e: Expr) -> Result<Int64, String> {
    return match e {
        Number(n) => Ok(n),
        Op(sign, left, right) => apply(sign, eval(left)?, eval(right)?),
    }
}

fn apply(sign: String, a: Int64, b: Int64) -> Result<Int64, String> {
    if sign == "/" && b == 0 {
        return Err("division by zero")
    }
    return Ok(if sign == "+" { a + b } else if sign == "-" { a - b } else if sign == "*" { a * b } else { a / b })
}

test "a tree is worked out from its leaves" {
    assertEq(eval(Op("*", Number(2), Number(4))) ?? 0, 8)
}
```

`match` covers both cases, and each `?` hands a division by zero to the caller.

## The reader

One function for each level: a sum is made of products, and a product of single values. That is why `2 * 3` is read first.

```vyrn
// Text to a tree. Each function reads one level of the grammar.
import { Expr, Number, Op } from "./calctree"

/// The text, and how far it is read.
type Reader = { text: String, at: Int64 }

fn peek(r: Reader) -> String {
    return if r.at < r.text.byteLength { r.text.substring(r.at, r.at + 1) } else { "" }
}

fn skip(r: modify Reader) {
    while peek(r) == " " {
        r.at = r.at + 1
    }
}

/// A sum: products with `+` or `-` between them.
fn sum(r: modify Reader) -> Result<Expr, String> {
    let mut left = product(r)?
    while peek(r) == "+" || peek(r) == "-" {
        let sign = peek(r)
        r.at = r.at + 1
        left = Op(sign, left, product(r)?)
    }
    return Ok(left)
}

/// A product: single values with `*` or `/` between them.
fn product(r: modify Reader) -> Result<Expr, String> {
    let mut left = single(r)?
    while peek(r) == "*" || peek(r) == "/" {
        let sign = peek(r)
        r.at = r.at + 1
        left = Op(sign, left, single(r)?)
    }
    return Ok(left)
}

/// A number, or a sum in brackets.
fn single(r: modify Reader) -> Result<Expr, String> {
    skip(r)
    if peek(r) == "(" {
        r.at = r.at + 1
        let inner = sum(r)?
        if peek(r) != ")" {
            return Err("expected `)` at \{r.at}")
        }
        r.at = r.at + 1
        skip(r)
        return Ok(inner)
    }
    let from = r.at
    while peek(r) >= "0" && peek(r) <= "9" {
        r.at = r.at + 1
    }
    let Some(n) = Int64.parse(r.text.substring(from, r.at)) else {
        return Err("expected a number at \{from}")
    }
    skip(r)
    return Ok(Number(n))
}

/// The whole text as one sum.
export fn read(text: String) -> Result<Expr, String> {
    let mut r = Reader { text: text.copy(), at: 0 }
    let tree = sum(r)?
    if r.at < text.byteLength {
        return Err("unexpected `\{peek(r)}` at \{r.at}")
    }
    return Ok(tree)
}
```

`modify Reader` lets every function move the same position on.

## The program

```vyrn
// Answers each line of its input.
import { read } from "./calcread"
import { eval } from "./calctree"
import { print } from "std/io"

fn calculate(text: String) -> Result<Int64, String> {
    return eval(read(text)?)
}

fn answer(text: String) -> String {
    return match calculate(text) {
        Ok(n) => "\{text} = \{n}",
        Err(why) => "\{text}: \{why}",
    }
}

test "products come before sums" {
    assertEq(answer("1 + 2 * 3"), "1 + 2 * 3 = 7")
    assertEq(answer("(1 + 2) * 3"), "(1 + 2) * 3 = 9")
}

test "a mistake says where it is" {
    assertEq(answer("1 +"), "1 +: expected a number at 3")
    assertEq(answer("4 / (2 - 2)"), "4 / (2 - 2): division by zero")
}

export fn demo() -> String {
    return String.join([answer("1 + 2 * 3"), answer("(8 - 2) / 3"), answer("2 * (3"), answer("7 & 1")], "\n")
}

fn main() -> Int64 {
    while let Some(line) = readLine() {
        print(answer(line))
    }
    return 0
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
1 + 2 * 3 = 7
(8 - 2) / 3 = 2
2 * (3: expected `)` at 6
7 & 1: unexpected `&` at 2
```

Give it lines on standard input:

```
echo "1 + 2 * 3" | vyrn run site/guide/calc.vyrn
```

`vyrn test` runs the two tests:

```
$ vyrn test site/guide/calc.vyrn
test "products come before sums" ... ok
test "a mistake says where it is" ... ok

2 passed, 0 failed
```

## Go on

- Add `%`: one more sign in `product` and one more case in `apply`.
- Add a minus before a number, such as `-3`.
- Write the same grammar in one file with [std/syntax](https://vyrn-lang.github.io/docs/std/syntax.html). [syntaxcalc](https://github.com/vyrn-lang/vyrn/blob/main/examples/syntaxcalc.vyrn) shows a larger one.

---

From https://vyrn-lang.github.io/howto/calculator.html — generated by `site/export.vyrn` from the Vyrn repository.
