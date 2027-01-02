# Larger languages

Grammars with quoted text, comments, several mistakes at once, your own checks and one language inside another.

## Words and characters

[Your own languages](https://vyrn-lang.github.io/guide/languages.html) explains a first grammar. This larger one reads a list of songs. Titles contain spaces, and comments stand between the songs:

```syntax
// Songs to play, and for how long.
syntax Playlist

expect ^Expected(token=token, found=found)
row PlayedTwice(title)

trivia = (ws / comment)*
comment = '#' (!'\n' .)*
token = title / time / [a-z]+

Playlist = many songs:Song until eof recover decl 'play'
Song = 'play' title:Title 'for' time:Time
Title = text:title fail ^NoTitle(found=found)
Time = text:time fail ^NoTime(found=found)

title = '"' (!'"' .)* ('"' / ^OpenTitle)
time = digit+ ':' digit digit
```

1. `trivia = (ws / comment)*` Comments are skipped in the same way as spaces.
2. `token = title` The words of the language. An error message quotes one of them.
3. `many songs:Song until eof` Songs until the end of the text.
4. `fail ^NoTitle` The mistake to report if the rule does not match.
5. `title = '"'` A quoted text, with the spaces in it.

The first letter of a rule decides how it reads:

| | `Song`, with a capital | `title`, in small letters |
| --- | --- | --- |
| Reads | words | characters |
| Between two parts | skips `trivia` | skips nothing |
| If a later part fails | reports a mistake | goes back and tries the next alternative |
| Result | a record with the labels as fields | a `Lexeme` with the text |

The spaces in the title are still there after reading:

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import { parsePlaylist } from syntax("./playlist.syntax")

fn main() -> Int64 {
    let text = "# Friday\nplay \"Blue   in Green\" for 5:37"
    if let Ok(list) = parsePlaylist(text) {
        for song in list.songs {
            print("\{song.title.text.text} takes \{song.time.text.text}")
        }
    }
    return 0
}
```

Built output:

```
"Blue   in Green" takes 5:37
```

A grammar without a `trivia` rule skips nothing, so each space counts.

## Go back in a structure

A rule with a capital letter has decided for an alternative as soon as its first word matches. Two marks change this:

| Notation | Meaning |
| --- | --- |
| `&(name '(') Call / Name` | Look ahead first, and choose `Call` only if a parenthesis follows. |
| `@(params:Params '=>') body:Expr` | Try all of the group. If a part fails, go back to its start. |

## Several mistakes at once

Reading normally stops at the first mistake. With `recover decl 'play'`, it continues at the next song:

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import {
    Expected, NoTime, NoTitle, OpenTitle, parsePlaylist, PlayedTwice, Row,
} from syntax("./playlist.syntax")

fn sentence(row: Row) -> String {
    return match row {
        NoTitle(found) => "`\{found}` needs quotes",
        NoTime(found) => "`\{found}` is no time, write 5:37",
        OpenTitle => "the closing quote is missing",
        PlayedTwice(title) => "\{title} is in the list twice",
        Expected(token, found) => "expected \{token}, found `\{found}`",
    }
}

fn main() -> Int64 {
    let text = "play Naima for 4:21\nplay \"So What\" for long"
    if let Err(errors) = parsePlaylist(text) {
        for e in errors {
            print("\{e.line}:\{e.col} \{sentence(e.row)}")
        }
    }
    return 0
}
```

Built output:

```
1:6 `Naima` needs quotes
2:20 `long` is no time, write 5:37
```

1. `NoTitle(found)` Each `^Name(..)` of the grammar is a record, and its parts are fields.
2. `match row` The compiler checks that each mistake has a sentence.
3. `play Naima` The first mistake. The second song has the other one.

These marks follow a mistake in a grammar:

| Notation | Meaning |
| --- | --- |
| `^OpenTitle` | Report the mistake here. |
| `^OpenTitle@q` | Report it where the label `q` starts, such as at the opening quote. |
| `~^MissingSemi` | Report it and continue as if nothing was missing. |
| `^TopLevel!` | Report it and skip the word. |

## Check the meaning

A grammar cannot compare two names. Your program does that with the tree, and `row` declares the mistake next to the others:

```vyrn
import { print } from "std/io"
import { Set } from "std/collections/set"
import { syntax } from "std/generator/syntax"
import { parsePlaylist, PlayedTwice, Playlist, Row } from syntax("./playlist.syntax")

fn repeated(list: Playlist) -> Array<Row> {
    let mut seen: Set<String> = []
    let mut rows: Array<Row> = []
    for song in list.songs {
        let title = song.title.text.text.copy()
        if !seen.add(title.copy()) {
            rows.push(PlayedTwice(title))
        }
    }
    return rows
}

fn main() -> Int64 {
    let text = "play \"Naima\" for 4:21\nplay \"Naima\" for 4:21"
    if let Ok(list) = parsePlaylist(text) {
        for row in repeated(list) {
            if let PlayedTwice(title) = row {
                print("\{title} is in the list twice")
            }
        }
    }
    return 0
}
```

Built output:

```
"Naima" is in the list twice
```

1. `PlayedTwice` From the line `row PlayedTwice(title)` of the grammar.
2. `list: Playlist` The tree that the parser returns.
3. `seen.add(title.copy())` `false` if the set has the title already.

## A language inside another

`embed` reads a part of the text with a different rule. Here a text contains sums in braces:

```syntax
// A text with sums in braces.
syntax Letter

expect ^Expected(token=token)

Letter = parts:Part*
Part = Hole / Words
Words = text:words
Hole = '{' sum:embed(inside, Sum) '}'
Sum = numbers:number ('+' numbers:number)*

words = [^{}]+
inside = [^}]*
number = [0-9]+
```

1. `embed(inside, Sum)` `inside` finds where the part ends, and `Sum` reads it.
2. `inside = [^}]*` All characters up to the closing brace.
3. `numbers:number (` The same label twice makes an array.

```vyrn
import { print } from "std/io"
import { syntax } from "std/generator/syntax"
import { Letter, parseLetter, PartHole, PartWords } from syntax("./letter.syntax")

fn main() -> Int64 {
    match parseLetter("You owe {20+5} euros") {
        Ok(letter) => {
            for part in letter.parts {
                match part {
                    PartWords(w) => print("text \{w.text.text}"),
                    PartHole(h) => print("sum of \{h.sum.numbers.length} numbers"),
                }
            }
        }
        Err(errors) => print("column \{errors[0].col}"),
    }
    return 0
}
```

Built output:

```
text You owe 
sum of 2 numbers
text  euros
```

1. `PartWords(w)` The text between the sums, with its spaces.
2. `h.sum.numbers` The tree of the inner rule.

A mistake in the sum has its position in the whole text. `.vyx` files use `embed` for the Vyrn code in a template.

## The type of each label

A label becomes a field, and its type follows from what it stands before:

| In the grammar | In Vyrn |
| --- | --- |
| `name:Rule` | a field with the type of `Rule` |
| `name:rule`, `name:'word'` or a label on a group | a `Lexeme` |
| a label on `*`, `+`, `many` or `list`, or used twice | an `Array` |
| a label on `?`, or in only some alternatives | an `Option` |
| `A = B / C` without labels | a union of `AB` and `AC`, each with a `value` |
| `A = climb B {..}` | a union of `AB` and `AOp`, as in [Operators](https://vyrn-lang.github.io/guide/languages.html#operators) |
| a rule without labels or other rules | a record with only `start` and `end` |

## If a grammar has a mistake

The program does not compile, and the message names the line of the grammar. In this one, a label would need two types:

```syntax
Pair = left:Name ',' left:number
```

```console
$ vyrn check site/refused/pair.vyrn
site/refused/pair.syntax:5:1: rule `Pair`: label `left` holds two types
...
```

---

From https://vyrn-lang.github.io/guide/grammars.html — generated by `site/export.vyrn` from the Vyrn repository.
