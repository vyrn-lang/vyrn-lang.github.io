# std/json

The JSON value tree and its canonical writer.

```vyrn
import { Json, JsonField, emit, emitPretty, jsonEq } from "std/json"
import { parseJson } from "std/json/reader"
```

The reader, `std/json/reader`, imports this module, never the reverse. So a
caller that only serializes, such as `toJson`, links no parser. A `JNum`
writes the number as it was read and objects keep their stored field order,
so `emit` is byte-stable through a parse and generators can depend on the
order.

## JsonField

`type`, at line 18.

```vyrn
type JsonField = { export key: String, export value: Json }
```

## JNull

`type`, at line 20.

```vyrn
type JNull = {}
```

## JBool

`type`, at line 22.

```vyrn
type JBool = { export value: Bool }
```

## JNum

`type`, at line 24.

```vyrn
type JNum = { export value: JsonNumber }
```

## JStr

`type`, at line 26.

```vyrn
type JStr = { export value: String }
```

## JArr

`type`, at line 28.

```vyrn
type JArr = { export value: Array<Json> }
```

## JObj

`type`, at line 30.

```vyrn
type JObj = { export value: Array<JsonField> }
```

## Json

`type`, at line 38.

```vyrn
type Json = JNull | JBool | JNum | JStr | JArr | JObj
```

A JSON value. `JNum` holds a [`JsonNumber`](#e-JsonNumber), never a float, so emit ->
parse -> emit is byte-stable.

`toJson` writes a field of this type as the union it is, tags included, and
not as the JSON it holds. For that, build the whole document as a `Json` and
call `emit`.

## JsonNumber

`type`, at line 50.

```vyrn
type JsonNumber = { form: NumberForm }
```

A JSON number, exactly as written: `1.50` stays `1.50`, and an integer of
any length keeps every digit. Its fields are private, so each one is a number
that JSON can hold.

```vyrn
JNum(JsonNumber.of(42))
JsonNumber.parse("1.50")      // Some
JsonNumber.parse("01")        // None: JSON has no leading zero
if let JNum(n) = j { n.toFloat64() }
```

## JsonNumber.of

`fn`, at line 65.

```vyrn
fn of(n: Int64) -> JsonNumber
```

## JsonNumber.ofFloat64

`fn`, at line 70.

```vyrn
fn ofFloat64(x: Float64) -> Option<JsonNumber>
```

`x` as `toJson` writes it, or `None` if it is `NaN` or infinite.

## JsonNumber.parse

`fn`, at line 76.

```vyrn
fn parse(text: String) -> Option<JsonNumber>
```

The number `text` spells, or `None` if the whole of it is not one JSON
number.

## JsonNumber.toString

`fn`, at line 85.

```vyrn
fn toString(self) -> String
```

The number as text, as it was written.

## JsonNumber.toFloat64

`fn`, at line 92.

```vyrn
fn toFloat64(self) -> Float64
```

The nearest `Float64`. Too large is `inf`, as `Float64.parse` reads it.

## JsonNumber.toInt64

`fn`, at line 102.

```vyrn
fn toInt64(self) -> Option<Int64>
```

The number if it is written as an integer that fits, otherwise `None`:
`1.0` and `1e3` are not.

## NumberScan

`type`, at line 147.

```vyrn
type NumberScan = {
    export end: Int64,
    export fault: Int64,
    placed: Bool,
    digits: Int64,
    places: Int64,
}
```

What `scanNumber` read: the offset after the number, and in `fault` what is
wrong at that offset, as `numberFault` words it, or 0. If `placed`, the
number is `digits / 10^places`.

## scanNumber

`fn`, at line 158.

```vyrn
fn scanNumber(s: String, from: Int64 where value >= 0) -> NumberScan
```

Reads the JSON number that starts at `from`:
`-?(0|[1-9][0-9]*)(\.[0-9]+)?([eE][+-]?[0-9]+)?`. Every reader of JSON
numbers calls it.

## numberFault

`fn`, at line 231.

```vyrn
fn numberFault(fault: Int64) -> String
```

The sentence for a scan's `fault`.

## numberOf

`fn`, at line 240.

```vyrn
fn numberOf(s: String, from: Int64, scan: NumberScan) -> JsonNumber
```

The number `scanNumber(s, from)` read; traps if it found a fault.

## sortKeys

`fn`, at line 304.

```vyrn
fn sortKeys(j: Json) -> Json
```

A copy of the tree with every object's fields in byte order, recursively.
Use it for one emission (a diff, content-addressed output); the stored
order, which mirrors a `Map`'s insertion order, never moves.

## writeRaw

`fn`, at line 355.

```vyrn
fn writeRaw(out: modify Array<UInt8>, s: String) -> Unit
```

Appends `s` to `out` as it is.

The encoders `jsonEncoders` generates call the exported writers, so `toJson`
builds one array of bytes and no `Json` tree.

## writeString

`fn`, at line 366.

```vyrn
fn writeString(out: modify Array<UInt8>, s: String) -> Unit
```

Appends `s` as a quoted JSON string literal. Escapes `"`, `\` and the C0
controls (short forms if JSON has one, `\u00XX` otherwise); passes other
UTF-8 through raw.

## writeComma

`fn`, at line 415.

```vyrn
fn writeComma(out: modify Array<UInt8>) -> Unit
```

Appends the `,` before an item or a member, unless it is the first: then
the byte before it is the `[` or `{` that opened its list, and no value
ends in one.

## writtenText

`fn`, at line 423.

```vyrn
fn writtenText(out: Array<UInt8>) -> String
```

The text the writers built.

## emit

`fn`, at line 509.

```vyrn
fn emit(j: Json) -> String
```

Emit `j` as compact JSON, field order as stored.

The writers and `jsonEq` recurse, so a tree nested deep enough traps at the
engine's call cap. `parseJson` refuses input past 128 levels, so only a tree
a program builds that deep can reach the cap; bounding it is the program's
job.

## emitPretty

`fn`, at line 563.

```vyrn
fn emitPretty(j: Json, indent: Int64) -> String
```

Emit `j` as indented JSON, `indent` spaces per level, field order as
stored. Empty arrays and objects stay compact (`[]`, `{}`).

## jsonEq

`fn`, at line 572.

```vyrn
fn jsonEq(a: Json, b: Json) -> Bool
```

Deep structural equality, as equality of canonical emits: `emit` is
injective over `Json`, because kinds have distinct delimiters, field order
is kept and numbers keep their text.

## writeMark

`fn`, at line 577.

```vyrn
fn writeMark(out: modify Array<UInt8>, byte: UInt8) -> Unit
```

Opens or closes an object or an array: `byte` is the bracket.

## writeMember

`fn`, at line 583.

```vyrn
fn writeMember(out: modify Array<UInt8>, head: String) -> Unit
```

Begins an object's member with a key known when the encoder was written:
`head` is the key as JSON, then `:`.

## writeKey

`fn`, at line 589.

```vyrn
fn writeKey(out: modify Array<UInt8>, key: String) -> Unit
```

Begins an object's member named `key`.

## writeInt64

`fn`, at line 595.

```vyrn
fn writeInt64(out: modify Array<UInt8>, n: Int64) -> Unit
```

## writeUInt64

`fn`, at line 599.

```vyrn
fn writeUInt64(out: modify Array<UInt8>, n: UInt64) -> Unit
```

## writeFloat64

`fn`, at line 604.

```vyrn
fn writeFloat64(out: modify Array<UInt8>, x: Float64) -> Unit
```

Appends `x`; panics if it is `NaN` or infinite, which no JSON number is.

## writeFloat32

`fn`, at line 612.

```vyrn
fn writeFloat32(out: modify Array<UInt8>, x: Float32) -> Unit
```

`writeFloat64` for a `Float32`.

## jsonEncoders

`fn`, at line 623.

```vyrn
gen fn jsonEncoders(t: TypeArg) -> Code
```

Writes the encoders `toJson` calls: for each root, the function that renders
its value, and for each node, the function that appends its value to the
document. Generated source cannot spell this module's reserved names, so it
writes them as `VyrnRt_` placeholders the compiler folds back.

## JsonReader

`type`, at line 842.

```vyrn
type JsonReader = {
    export src: String,
    export n: Int64,
    export pos: Int64,
    export depth: Int64,
    export err: String,
    export ahead: Bool,
    export ends: Map<Int64, Int64>,
}
```

A cursor over one document, which `std/json/reader`'s functions read. It is
declared here so that `fromJson`'s generated decoders can name it. `depth`
counts the arrays and objects open at `pos`; `err` is the refusal, or `""` if nothing
was refused. While `ahead`, the reader looks for a union's tag, and `ends` keeps where
each long value it passes ends, by the value's first byte.

---

From https://vyrn-lang.github.io/docs/std/json.html — generated by `site/export.vyrn` from the Vyrn repository.
