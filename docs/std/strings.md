# std/strings

The `impl String` block: every String operation in Vyrn, over the byte view (`bytes`, `s[i]`, `stringOf`).

Indices and lengths are byte offsets. A byte-wise scan is safe on UTF-8: a valid needle starts with an ASCII or a lead byte, so it cannot match at a continuation byte. The case and whitespace methods walk scalars; `caseOf` holds the Unicode case tables. Every `?? panic(...)` below cuts at an offset the function found by scanning `self`, at an ASCII byte, a scalar's first byte or a needle match, so it lies on a character boundary; `grep -n "?? panic"` lists these claims. `substring` can receive a bad range and says so.

## OutOfRange

`type`, at line 15.

```vyrn
type OutOfRange = { export value: Int64 }
```

## SplitsCharacter

`type`, at line 17.

```vyrn
type SplitsCharacter = { export value: Int64 }
```

## SliceError

`type`, at line 21.

```vyrn
type SliceError = OutOfRange | SplitsCharacter
```

The two ways a byte range fails to name a substring, each carrying the offset that failed.

## String.toHex

`fn`, at line 25.

```vyrn
fn toHex(n: UInt64) -> String
```

The lowercase 16-digit hex of `n`.

## String.startsWith

`fn`, at line 39.

```vyrn
fn startsWith(self, needle: String) -> Bool
```

Does `self` begin with `needle`? An empty needle is a prefix of everything.

## String.endsWith

`fn`, at line 55.

```vyrn
fn endsWith(self, needle: String) -> Bool
```

Does `self` end with `needle`? An empty needle is a suffix of everything.

## String.contains

`fn`, at line 72.

```vyrn
fn contains(self, needle: String) -> Bool
```

Whether `needle` occurs in `self`; an empty needle occurs everywhere.

## String.slice

`fn`, at line 110.

```vyrn
fn slice(self, start: Int64, end: Int64 = self.byteLength) -> Result<String, SliceError>
```

The bytes of `self` from `start` up to `end`, both byte offsets on UTF-8 character boundaries. Without `end`, the rest of `self`.

`OutOfRange(start)` when `start < 0`; `OutOfRange(end)` when `end > self.byteLength` or `start > end`. `SplitsCharacter(i)` when cut point `i` lands on a continuation byte. The range is checked before the boundary, as `examples/strpredbytes.vyrn` pins.

It reads `self[i]` and `self.byteLength`, never `bytes(self)`: `std/scan` slices once per token, so a whole-string copy per call would be quadratic.

## String.chars

`fn`, at line 143.

```vyrn
fn chars(self) -> Array<UInt32>
```

The codepoints of `self`.

The `None` arm is unreachable: every boundary that builds a `String` validates its UTF-8.

## String.fromBytesOr

`fn`, at line 153.

```vyrn
fn fromBytesOr(b: Array<UInt8>, fallback: String) -> String
```

`stringFromBytes(b)` for bytes known to be valid UTF-8, such as an ASCII transform of valid text. `fallback` exists only to keep the function total. Decode a fallible byte source with `stringFromBytes` and handle the `Err`.

## String.repeat

`fn`, at line 161.

```vyrn
fn repeat(self, n: Int64) -> String
```

`self` repeated `n` times ("" for n <= 0).

## String.join

`fn`, at line 172.

```vyrn
fn join(parts: Array<String>, sep: String = "") -> String
```

The elements of `parts` joined with `sep` between them.

## String.substring

`fn`, at line 189.

```vyrn
fn substring(self, start: Int64, end: Int64 = self.byteLength) -> String
```

A byte-range substring, to the end of `self` without `end`. An out-of-range offset or a cut inside a multi-byte character panics, naming the offset. The one place in `std/` that turns a `SliceError` into a crash; a caller that can receive a bad range calls `slice` and matches.

## String.indexOf

`fn`, at line 205.

```vyrn
fn indexOf(self, needle: String) -> Option<Int64>
```

The byte offset of the first occurrence of `needle` in `self`, or `None`. An empty needle matches at 0.

## String.lastIndexOf

`fn`, at line 218.

```vyrn
fn lastIndexOf(self, needle: String) -> Option<Int64>
```

The byte offset of the last occurrence of `needle` in `self`, or `None`. An empty needle matches at `self.byteLength`.

## String.split

`fn`, at line 243.

```vyrn
fn split(self, sep: String) -> Array<String>
```

Splits `self` on every occurrence of `sep`. Adjacent, leading and trailing separators yield empty segments. An empty `sep` returns `[self]` unsplit, because per-byte splitting would cut multi-byte characters.

## String.lines

`fn`, at line 280.

```vyrn
fn lines(self) -> Array<String>
```

Splits `self` into lines on `\n`, stripping a trailing `\r` from each, as `readLine()` does. A trailing newline makes no final empty line.

## String.splitWhitespace

`fn`, at line 302.

```vyrn
fn splitWhitespace(self) -> Array<String>
```

Splits `self` on runs of White_Space scalars, with no empty segments.

## String.trimStart

`fn`, at line 320.

```vyrn
fn trimStart(self) -> String
```

`self` with leading White_Space scalars removed.

## String.trimEnd

`fn`, at line 326.

```vyrn
fn trimEnd(self) -> String
```

`self` with trailing White_Space scalars removed.

## String.trim

`fn`, at line 332.

```vyrn
fn trim(self) -> String
```

`self` with leading and trailing White_Space scalars removed.

## String.toLower

`fn`, at line 345.

```vyrn
fn toLower(self) -> String
```

`self` with every scalar replaced by its Unicode lowercase: the unconditional mapping of SpecialCasing.txt, else the simple one of UnicodeData.txt. No language's rule applies, so `I` becomes `i` and `\u{130}` becomes `i` and U+0307. Of the conditional rules only Final_Sigma applies, without its skip of case-ignorable scalars: a capital sigma becomes final sigma when the scalar before it has case and the scalar after it does not.

## String.toUpper

`fn`, at line 353.

```vyrn
fn toUpper(self) -> String
```

`self` with every scalar replaced by its Unicode uppercase: the unconditional mapping of SpecialCasing.txt, else the simple one of UnicodeData.txt, so `\u{df}` becomes `SS`. No language's rule applies, so `i` becomes `I`.

## String.toAsciiLower

`fn`, at line 360.

```vyrn
fn toAsciiLower(self) -> String
```

`self` with ASCII `A`-`Z` lowercased and every other byte kept, for protocol text that compares ASCII case-insensitively: an HTTP token, a MIME type, a URL scheme. `toLower` would also map `\u{212a}` to `k`.

## String.toAsciiUpper

`fn`, at line 372.

```vyrn
fn toAsciiUpper(self) -> String
```

`self` with ASCII `a`-`z` uppercased and every other byte kept.

## String.toAsciiUpperFirst

`fn`, at line 386.

```vyrn
fn toAsciiUpperFirst(self) -> String
```

`self` with its first byte uppercased when it is ASCII `a`-`z`, for a name built from an identifier: `getBook` gives `GetBook`. A non-ASCII first letter stays as it is.

## String.toAsciiLowerFirst

`fn`, at line 399.

```vyrn
fn toAsciiLowerFirst(self) -> String
```

`self` with its first byte lowercased when it is ASCII `A`-`Z`: `ItemRow` gives `itemRow`. A non-ASCII first letter stays as it is.

## String.trimAscii

`fn`, at line 413.

```vyrn
fn trimAscii(self) -> String
```

`self` with leading and trailing ASCII whitespace removed: space, tab, LF, form feed and CR, the set of WHATWG Infra. Use it where a format names these bytes, as HTTP and HTML do; `trim` also takes `\u{a0}`.

## String.replace

`fn`, at line 428.

```vyrn
fn replace(self, from: String, to: String) -> String
```

Every non-overlapping occurrence of `from` in `self` replaced with `to`. An empty `from` returns `self` unchanged.

## String.padStart

`fn`, at line 462.

```vyrn
fn padStart(self, len: Int64, fill: String = " ") -> String
```

`self` left-padded with copies of `fill` to `len` bytes; unchanged when it is that long or `fill` is empty. A multi-byte `fill` that does not tile the width stays whole, so the result runs past `len` by less than `fill.byteLength`.

## String.padEnd

`fn`, at line 474.

```vyrn
fn padEnd(self, len: Int64, fill: String = " ") -> String
```

`self` right-padded as `padStart` pads on the left.

## String.editDistance

`fn`, at line 488.

```vyrn
fn editDistance(self, b: String) -> Int64
```

The optimal-string-alignment edit distance between `self` and `b`, in bytes: insertions, deletions, substitutions and adjacent transpositions, each costing 1.

## String.charCount

`fn`, at line 548.

```vyrn
fn charCount(self) -> Int64
```

The number of Unicode scalar values in `self`: a byte scan that counts every byte that is not a continuation (`0b10xxxxxx`), with no allocation. O(n).

## String

`type`, at line 1368.

```vyrn
type String = Array<UInt8> where validUtf8(value)
```

A sequence of UTF-8 bytes: an `Array<UInt8>` whose bytes are valid UTF-8. Every program names it without an import.

## validUtf8

`fn`, at line 1380.

```vyrn
fn validUtf8(b: Array<UInt8>) -> Bool
```

Whether `b` is valid UTF-8, as Rust's `String::from_utf8` defines it: the rule of `String`.

---

From https://vyrn-lang.github.io/docs/std/strings.html — generated by `site/export.vyrn` from the Vyrn repository.
