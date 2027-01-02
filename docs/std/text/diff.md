# std/text/diff

What changed between two texts: lines, words, and patches as git writes them.

```vyrn
import { fileDiff, patchText } from "std/text/diff"

fn changes(before: String, after: String) -> String {
    return patchText(fileDiff("notes.txt", before, after))
}
```

`fileDiff` compares two texts and `patchFiles` reads a patch, such as the answer of
`git diff`. Both give a `FileDiff`: its rows in order, and the hunks that show them.
`splitRows` puts the rows of a hunk side by side, and `wordMarks` finds the words a
changed line keeps.

Lines that occur once in both texts anchor the comparison, and between two anchors it is
the shortest one (Myers, 1986). Past `mostEdits` changes between two anchors that search
stops, and what is there counts as replaced. The result is right either way: it only
shows more lines than it has to.

## DiffRow

`type`, at line 26.

```vyrn
type DiffRow = { export sign: UInt8, export old: Int64, export new: Int64 }
```

A row of a diff: `' '` for a line of both texts, `'-'` for one that is gone and `'+'` for
a new one. `old` and `new` index the lines of the texts. A new row's `old` is the line it
stands before, and so is the `new` of a row that is gone.

## Hunk

`type`, at line 31.

```vyrn
type Hunk = {
    export from: Int64,
    export to: Int64,
    export oldFirst: Int64,
    export newFirst: Int64,
    export skipped: Int64,
    export heading: String,
}
```

The rows `from..to` of a diff, which are shown together. `skipped` lines of both texts
are left out before it. `oldFirst` and `newFirst` are the numbers of its first line,
from 1, and `heading` is what git writes after them.

## FileChange

`type`, at line 41.

```vyrn
type FileChange = "added" | "deleted" | "modified" | "renamed" | "same"
```

What became of a file.

## FileDiff

`type`, at line 46.

```vyrn
type FileDiff = {
    export name: String,
    export was: String,
    export change: FileChange,
    export binary: Bool,
    export oldLines: Array<String>,
    export newLines: Array<String>,
    export oldCut: Bool,
    export newCut: Bool,
    export rows: Array<DiffRow>,
    export hunks: Array<Hunk>,
}
```

One file's changes. `was` is its name before. The lines are all of a text for `fileDiff`,
and the ones the patch shows for `patchFiles`. `binary` says that the patch shows none.
`oldCut` and `newCut` say that the last line of a text has no newline after it.

## SplitRow

`type`, at line 60.

```vyrn
type SplitRow = { export left: Int64, export right: Int64 }
```

Two rows side by side, by their index, or -1 for none.

## Mark

`type`, at line 63.

```vyrn
type Mark = { export start: Int64, export stop: Int64 }
```

A part of a line, in bytes.

## partners

`fn`, at line 99.

```vyrn
fn partners(a: Array<String>, b: Array<String>) -> Array<Int64>
```

The partner in `b` of each text of `a`, or -1. The partners are in order, so the texts
with one are a common subsequence.

## diffRows

`fn`, at line 275.

```vyrn
fn diffRows(a: Array<String>, b: Array<String>) -> Array<DiffRow>
```

The rows of the diff from `a` to `b`: what is gone stands before what is new.

## fileDiff

`fn`, at line 324.

```vyrn
fn fileDiff(
    name: String,
    before: String,
    after: String,
    around: Int64 where value >= 0 = 3,
) -> FileDiff
```

The changes from the text `before` to the text `after` of the file `name`, with `around`
lines before and after each. A file with no text before is new, and one with none after
is deleted.

## hunksOf

`fn`, at line 370.

```vyrn
fn hunksOf(rows: Array<DiffRow>, around: Int64 where value >= 0) -> Array<Hunk>
```

The hunks of `rows`: each change with `around` rows before and after it. Two that touch are one.

## countOf

`fn`, at line 398.

```vyrn
fn countOf(d: FileDiff, sign: UInt8) -> Int64
```

How many rows of `d` have the sign `sign`.

## splitRows

`fn`, at line 408.

```vyrn
fn splitRows(d: FileDiff, h: Hunk) -> Array<SplitRow>
```

The rows of `h` side by side: a line of both texts stands on both sides, and the lines a
change removes stand beside the ones it adds.

## withoutHunk

`fn`, at line 438.

```vyrn
fn withoutHunk(d: FileDiff, h: Hunk) -> String
```

The text after the change with the rows of `h` as they were before it.

## WordMarks

`type`, at line 460.

```vyrn
type WordMarks = { export old: Array<Mark>, export new: Array<Mark> }
```

What two versions of a line do not share: the parts of the old one and of the new one.

## wordMarks

`fn`, at line 494.

```vyrn
fn wordMarks(old: String, new: String) -> WordMarks
```

The parts of `old` and `new` that differ, by word. Two parts with a blank between them are
one. Lines that share less than a third of their text have no marks, since marks over
nearly all of a line show nothing.

## patchText

`fn`, at line 552.

```vyrn
fn patchText(d: FileDiff) -> String
```

`d` as a patch, the way `git diff` writes one. A file with no changes is "".

## patchFiles

`fn`, at line 693.

```vyrn
fn patchFiles(text: String) -> Array<FileDiff>
```

The files of the patch `text`: the answer of `git diff` or `diff -u`, or a file of
GitHub's `.diff`. A line that belongs to no hunk and names nothing, such as a commit's
message, is passed over, so any text has an answer.

---

From https://vyrn-lang.github.io/docs/std/text/diff.html — generated by `site/export.vyrn` from the Vyrn repository.
