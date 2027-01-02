# Your own languages

A `.syntax` file describes a small language, and Vyrn writes the parser, its types and its error positions.

## Describe the language

This file describes a language for payments, such as `pay rent 1200`:

```syntax
// One payment on each line: an account and an amount.
syntax Ledger

expect ^Expected(found=found)

trivia = [ \t\r\n]*
token = name / number

Ledger = payments:Payment*
Payment = 'pay' account:name amount:number

name = [a-z]+
number = [0-9]+
```

1. `trivia` What may stand between two words and is skipped: spaces and line ends.
2. `payments:Payment*` Any number of payments. `payments` is the name of the field that holds them.
3. `'pay'` This exact word.
4. `name = [a-z]+` One or more letters from a to z.

Rules with a capital letter describe the structure. Rules in small letters describe single words.

## Read a text

`syntax` reads the file when the program compiles. It writes a parser and one type for each rule with a capital letter:

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import { parseLedger } from syntax("./ledger.syntax")

fn main() -> Int64 {
    let text = "pay rent 1200\npay power 85\n"
    if let Ok(ledger) = parseLedger(text) {
        for p in ledger.payments {
            print("\{p.account.text} gets \{p.amount.text}")
        }
    }
    return 0
}
```

Built output:

```
rent gets 1200
power gets 85
```

1. `syntax("./ledger.syntax")` Runs the generator and imports from the module it returns.
2. `parseLedger(text)` Named after `Ledger`, the rule that no other rule uses.
3. `p.account.text` The fields have the names from the grammar.

The generated parser is ordinary Vyrn code. To print it, run `vyrn emit-gen ledger.vyrn`.

| In the grammar | In Vyrn |
| --- | --- |
| `account:name` | a field of the type `Lexeme`, with `text`, `start` and `end` |
| `to:Account` | a field of the type `Account` |
| `payments:Payment*` | an `Array<Payment>` |
| `note:Note?` | an `Option<Note>` |
| `Value = Num / Paren` | a union of `ValueNum` and `ValueParen` |

`start` and `end` are byte positions in the text. Every record of the tree has them.

## Report a mistake

`parseLedger` returns a `Result`. Each error has a line and a column:

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import { Expected, parseLedger } from syntax("./ledger.syntax")

fn main() -> Int64 {
    if let Err(errors) = parseLedger("pay rent 1200\npay 85 power") {
        for e in errors {
            let Expected(found) = e.row
            print("line \{e.line}, column \{e.col}: cannot read `\{found}` here")
        }
    }
    return 0
}
```

Built output:

```
line 2, column 5: cannot read `85` here
```

1. `e.row` Which mistake it is.
2. `cannot read` The message is written in your program, not in the grammar.

`Expected` comes from the line `expect ^Expected(found=found)` of the grammar.

A rule can name a mistake of its own: `(number / ^NoAmount)` reports `NoAmount` if no number follows.

## Check a text while compiling

`LedgerText` is a `String` that the grammar accepts:

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import { LedgerText, parsedLedger } from syntax("./ledger.syntax")

fn payments(text: LedgerText) -> Int64 {
    return parsedLedger(text).payments.length
}

fn main() -> Int64 {
    print(payments("pay rent 1200 pay power 85"))
    return 0
}
```

Built output:

```
2
```

1. `text: LedgerText` Only text that is a valid ledger.
2. `parsedLedger(text)` Returns the tree without a `Result`, because this text cannot fail.

The compiler reads a literal with the grammar. Here the last payment has its two words the wrong way round:

```console
$ vyrn check site/refused/ledgerline.vyrn
site/refused/ledgerline.vyrn:10:39: a payment cannot hold `85` here
```

The column points into the string. Text from a file is checked when the program runs, and `isLedger(text)` tests it first.

The sentence comes from a JSON file, `ledger.errors/en.json`, next to the grammar:

```json
{ "expected": "a payment cannot hold `{$found}` here" }
```

## Operators

`climb` reads expressions with operators. Each line binds more strongly than the line above it:

```syntax
// Whole numbers with + - * and parentheses.
syntax Sums

expect ^Expected(found=found)

trivia = [ \t\r\n]*
token = number / .

Input = sum:Sum
Sum = climb Value {
    left '+' '-'
    left '*'
    }
Value = Num / Paren
Num = digits:number
Paren = '(' inner:Sum ')'

number = [0-9]+
```

1. `climb Value` The operators stand between two values.
2. `left '+' '-'` `5 - 2 - 1` is read from the left, as `(5 - 2) - 1`. For the other direction, write `right`.
3. `inner:Sum` A rule can use itself.

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import {
    parseInput, Sum, SumOp, SumValue, Value, ValueNum, ValueParen,
} from syntax("./sums.syntax")

fn answer(sum: Sum) -> Int64 {
    return match sum {
        SumValue(value) => single(value),
        SumOp(op) => match op.op.text {
            "+" => answer(op.left) + answer(op.right),
            "-" => answer(op.left) - answer(op.right),
            _ => answer(op.left) * answer(op.right),
        },
    }
}

fn single(value: Value) -> Int64 {
    return match value {
        ValueNum(number) => Int64.parse(number.digits.text) ?? 0,
        ValueParen(paren) => answer(paren.inner),
    }
}

fn main() -> Int64 {
    if let Ok(input) = parseInput("2 + 3 * (10 - 4)") {
        print(answer(input.sum))
    }
    return 0
}
```

Built output:

```
20
```

1. `SumValue(value)` A single value.
2. `SumOp(op)` An operator with a `left` and a `right` side.

## Check your files

`languages` in `vyrn.json` connects a file ending with the module that reads it:

```json
"languages": [{ "files": "*.ledger", "module": "./ledger" }]
```

The [editor](https://vyrn-lang.github.io/tooling/editors.html) then colours each `.ledger` file with the grammar and marks mistakes in it, in the sentences of `ledger.errors/en.json`.

`vyrn check may.ledger` prints the same mistakes, so a script or CI can check your files too.

A file `ledger.editor.vyrn` next to the module adds hover texts, completion and checks that a grammar cannot express, such as an unknown account. The example [dsl](https://github.com/vyrn-lang/vyrn/tree/main/examples/dsl) has one.

## Write a grammar

These forms are enough for most languages:

| Notation | Matches |
| --- | --- |
| `'pay'` | this text |
| `[a-z_]` | one of these characters |
| `.` | any character |
| `A B` | `A`, then `B` |
| `A / B` | `A`. If it does not match, `B` |
| `A?` `A*` `A+` | `A` at most once, any number of times, at least once |
| `&A` `!A` | nothing, but `A` must follow, or must not follow |
| `list A sep ',' until ')'` | `A` any number of times, with commas between |
| `eof` | the end of the text |

[Larger languages](https://vyrn-lang.github.io/guide/grammars.html) covers comments, quoted text, several mistakes at once and one language inside another.

`std/generator/syntax.syntax` describes the format itself. The grammars of Vyrn, [GraphQL](https://github.com/vyrn-lang/vyrn/blob/main/std/web/graphql.syntax) and `.vyx` files are longer examples.

---

From https://vyrn-lang.github.io/guide/languages.html — generated by `site/export.vyrn` from the Vyrn repository.
