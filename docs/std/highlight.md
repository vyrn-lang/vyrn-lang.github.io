# std/highlight

Colours source code by a data file for each language, in the program or while it compiles.

```vyrn
import { inksOf, inkHtml } from "std/highlight"
import { languages } from languagesIn("std/highlight")

fn coloured(src: String) -> String {
    let all = languages()
    return inkHtml(src, inksOf(all, "rust", src))
}
```

`languagesIn(dir)` reads each `.json` file of a folder as one language, checks it, and
writes `languages()`, a table with no file and no JSON left in it. `std/highlight` is the
folder that comes with Vyrn. A language is a set of contexts, such as code, a string or a
tag. A context has the words it knows, the role of any other name, and rules. A rule is
a text that paints itself, opens another context (`to`) or closes this one (`back`):

```json
{
  "names": ["toml"],
  "start": "code",
  "contexts": {
    "code": {
      "numbers": true,
      "words": { "number": "true false" },
      "rules": [{ "text": "#", "to": "comment" }, { "text": "\"", "to": "string" }]
    },
    "comment": { "paint": "comment", "line": true },
    "string": { "paint": "string", "escape": "\\", "line": true, "rules": [{ "text": "\"", "back": true }] }
  }
}
```

Of the rules that match at a place, the longest text wins. `like` takes over another
context, and `to` and `like` reach another language as `css/code`, which is how a page
holds a script. A rule with `through` ends everything its context holds, so `</script`
closes an open string of the script.

A rule can keep a part of what opens a context, for a closer that repeats it. `tag` lists the
characters of that part, which follow `text`, or is `name` for a name, and `then` is the text
after it. In the context, a rule with `same` finds the part again between its `text`, which may
be empty, and its `then`. This reads Rust's `r##"a "b""##` and a shell's `<<END`:

```json
[
  { "text": "r", "tag": "#", "then": "\"", "to": "raw" },
  { "text": "\"", "same": true, "back": true },
  { "text": "<<", "tag": "name", "to": "here" },
  { "text": "", "same": true, "when": "first space", "back": true }
]
```

The text is read once from start to end, and nothing in it is refused.

An editor keeps a `Reading` for each line and colours a line on its own with `readOn`:
an edit is done once a line ends in the `Reading` it ended in before.

## Ink

`type`, at line 66.

```vyrn
type Ink = { export start: Int64, export stop: Int64, export role: Int64 }
```

A coloured part of a text, in bytes. It never holds a newline. `inkClass` names its role.

## inkClasses

`fn`, at line 115.

```vyrn
fn inkClasses() -> Array<String>
```

The class of each role, by its number. Role 0 is text with no colour.

## LanguageName

`type`, at line 124.

```vyrn
type LanguageName = { export name: String, export context: Int64, export file: Bool }
```

A name a text's language goes by, its start context, and whether it is a file's ending.

## Languages

`type`, at line 206.

```vyrn
type Languages = {
    pool: String,
    names: Array<LanguageName>,
    contexts: Array<InkContext>,
    rules: Array<InkRule>,
    tags: Array<InkTag>,
    words: Array<InkWord>,
    /// A hash table over `words`: an index from 1, or 0 for an empty place.
    slots: Array<Int64>,
}
```

Every language of a folder, as `languagesIn` writes it.

## Reading

`type`, at line 221.

```vyrn
type Reading = {
    frames: Array<InkFrame>,
    /// The frames with a rule that ends what they hold, by depth: of each context the outermost.
    /// One that opens again inside itself ends at the same place, so it is not listed.
    guards: Array<Int64>,
    /// The last thing read is a value, so a `/` after it divides.
    value: Bool,
    /// Nothing but blanks was read on this line.
    fresh: Bool,
}
```

Where the reading of a text stands between two lines.

## hasLanguage

`fn`, at line 282.

```vyrn
fn hasLanguage(l: Languages, lang: String) -> Bool
```

Whether `l` has the language `lang`.

## languageOf

`fn`, at line 288.

```vyrn
fn languageOf(l: Languages, path: String) -> String
```

The language of the file at `path`, by its whole name or its ending, or "" for one `l`
does not have.

## ruleTexts

`fn`, at line 310.

```vyrn
fn ruleTexts(l: Languages) -> Array<String>
```

The texts the rules of `l` look for, each once. A test of a new language joins them at random.

## languageNames

`fn`, at line 325.

```vyrn
fn languageNames(l: Languages) -> Array<String>
```

The first name of each language of `l`.

## reading

`fn`, at line 337.

```vyrn
fn reading(l: Languages, lang: String) -> Reading
```

The state before the first line of a text in `lang`. A language `l` does not have paints nothing.

## sameReading

`fn`, at line 360.

```vyrn
fn sameReading(a: Reading, b: Reading) -> Bool
```

Whether two states colour what follows them alike.

## inksOf

`fn`, at line 375.

```vyrn
fn inksOf(l: Languages, lang: String, src: String) -> Array<Ink>
```

The coloured parts of `src` in the language `lang`, in order and apart.

## readOn

`fn`, at line 555.

```vyrn
fn readOn(
    l: Languages,
    r: modify Reading,
    src: String,
    from: Int64,
    stop: Int64,
    out: modify Array<Ink>,
)
```

Reads `src[from..stop]` on from `r`, adds its coloured parts to `out`, and leaves `r` as it
stands there. `from` is the start of a line, or where the last reading stopped.

## languagesFrom

`fn`, at line 1061.

```vyrn
fn languagesFrom(
    pool: String,
    wordsEnd: Int64,
    heads: String,
    names: consume Array<LanguageName>,
    contexts: String,
    rules: String,
) -> Languages
```

The table `languagesIn` writes. Only the module it writes calls this.

## inkHtml

`fn`, at line 1130.

```vyrn
fn inkHtml(src: String, inks: Array<Ink>) -> String
```

`src` as HTML, each of `inks` in a `<span>` with its class. No span crosses a line, so
each line is balanced markup. Of an ink, what an earlier one covers has no second span, and one
whose role is none has no colour.

## inkHtmlBetween

`fn`, at line 1136.

```vyrn
fn inkHtmlBetween(src: String, inks: Array<Ink>, begin: Int64, end: Int64) -> String
```

The part `begin..end` of `src` as HTML, as `inkHtml` writes it. An edge of the part or of an
ink that stands inside a character moves to the end of that character.

## languagesIn

`fn`, at line 1237.

```vyrn
gen fn languagesIn(dir: String) -> Code
```

Writes `languages() -> Languages` from each `.json` file of the folder `dir`.

---

From https://vyrn-lang.github.io/docs/std/highlight.html — generated by `site/export.vyrn` from the Vyrn repository.
