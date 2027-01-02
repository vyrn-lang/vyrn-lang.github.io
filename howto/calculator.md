# A calculator

Parse a formula such as `1 + 2 * 3` into a tree and compute it.

## The tree

The formula `1 + 2 * 3` is an addition with a multiplication on its right side. The type follows that shape:

```vyrn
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
    return Ok(match sign {
        "+" => a + b,
        "-" => a - b,
        "*" => a * b,
        _ => a / b,
    })
}

test "a tree is worked out from its leaves" {
    assertEq(eval(Op("*", Number(2), Number(4))) ?? 0, 8)
}
```

1. `export left: Expr` An operator has a formula on each side.
2. `eval(left)?, eval(right)?` Both sides are computed first. The `?` passes on a division by zero from anywhere in the tree.

## The reader

There is one function for each level of the grammar, and each calls the function of the level that binds tighter:

```vyrn
import { Expr, Number, Op } from "./calctree"

/// The text, and how far it is read.
type Reader = { text: String, at: Int64 }

fn peek(r: Reader) -> String {
    return if r.at < r.text.byteLength { r.text.substring(r.at, r.at + 1) } else { "" }
}

fn skip(r: modify Reader) {
    while peek(r) == " " {
        r.at += 1
    }
}

/// A sum: products with `+` or `-` between them.
fn sum(r: modify Reader) -> Result<Expr, String> {
    let mut left = product(r)?
    while peek(r) == "+" || peek(r) == "-" {
        let sign = peek(r)
        r.at += 1
        left = Op(sign, left, product(r)?)
    }
    return Ok(left)
}

/// A product: single values with `*` or `/` between them.
fn product(r: modify Reader) -> Result<Expr, String> {
    let mut left = single(r)?
    while peek(r) == "*" || peek(r) == "/" {
        let sign = peek(r)
        r.at += 1
        left = Op(sign, left, single(r)?)
    }
    return Ok(left)
}

/// A number, or a sum in brackets.
fn single(r: modify Reader) -> Result<Expr, String> {
    skip(r)
    if peek(r) == "(" {
        r.at += 1
        let inner = sum(r)?
        if peek(r) != ")" {
            return Err("expected `)` at \{r.at}")
        }
        r.at += 1
        skip(r)
        return Ok(inner)
    }
    let from = r.at
    while peek(r) >= "0" && peek(r) <= "9" {
        r.at += 1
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

1. `r: modify Reader` All functions share one reader. Each continues where the last one stopped.
2. `left = Op(sign, left, product(r)?)` The right side of a `+` is a whole product. In `1 + 2 * 3`, the `2 * 3` is read here.
3. `left = Op(sign, left, single(r)?)` The right side of a `*` is a single value.
4. `let inner = sum(r)?` Brackets start again at the first level.
5. `Err("unexpected` Text after the end of the formula is an error.

## The program

```vyrn
import { read } from "./calcread"
import { eval } from "./calctree"
import { print, readLine } from "std/io"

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

fn main() -> Int64 {
    while let Some(line) = readLine() {
        print(answer(line))
    }
    return 0
}
```

It reads formulas from standard input, one on each line:

```sh
echo "1 + 2 * 3" | vyrn run site/guide/calc.vyrn
```

The tests cover precedence, brackets and two errors:

```console
$ vyrn test site/guide/calc.vyrn
test "products come before sums" ... ok
test "a mistake says where it is" ... ok

2 passed, 0 failed
```

## Go on

- Add `%`. It needs one more operator in `product` and one more case in `apply`.
- Add negative numbers such as `-3` in `single`.
- Write the grammar as a grammar file with [std/generator/syntax](https://vyrn-lang.github.io/docs/std/generator/syntax.html), as [syntaxcalc](https://github.com/vyrn-lang/vyrn/blob/main/examples/syntaxcalc.vyrn) does for a larger language.

---

From https://vyrn-lang.github.io/howto/calculator.html — generated by `site/export.vyrn` from the Vyrn repository.
