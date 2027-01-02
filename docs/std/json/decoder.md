# std/json/decoder

The untyped half of `fromJson`, and the generator of the
typed half.

`jsonDecoders` writes the typed half per target type. What it writes reads
the source once through a `JsonReader` and decodes each value into its slot;
it builds no `Json` tree. It calls this module for the reader, `Issue`s,
paths and scalar decoders. Decoding accumulates: a decoder records its
failure and returns, and a composite constructs only when every part
succeeded. So every decoder returns an `Array<T>` of zero or one element;
empty means the issue is already recorded. `Option<T>` cannot serve: with
`T = Option<U>` it has no wire form. Every message is the canonical wording,
byte for byte. A refused document yields its `json.parse` Issue alone, and a
record's Issues follow its members' declaration order, whatever the
document's key order. Once a document has 1,000 Issues, the rest of its
arrays and maps is read for its grammar alone.

The tree accessors (`fieldsOf`, `fieldAt` and the rest) serve programs that
read a `Json` from `parseJson`.

## fieldsOf

`fn`, at line 29.

```vyrn
fn fieldsOf(v: Json) -> Array<JsonField>
```

An object's fields in document order, or `[]` for anything else.

## itemsOf

`fn`, at line 41.

```vyrn
fn itemsOf(v: Json) -> Array<Json>
```

An array's items, or `[]` for anything else.

## numText

`fn`, at line 53.

```vyrn
fn numText(v: Json) -> String
```

A number's text as it was written, or `""` for anything else.

## hasField

`fn`, at line 65.

```vyrn
fn hasField(fs: Array<JsonField>, key: String) -> Bool
```

Whether an object carries `key` at all (a present `null` is still present).

## fieldAt

`fn`, at line 75.

```vyrn
fn fieldAt(fs: Array<JsonField>, key: String) -> Json
```

The value of `key`, or `JNull` when absent.

## elemAt

`fn`, at line 85.

```vyrn
fn elemAt(items: Array<Json>, i: Int64) -> Json
```

Element `i`, or `JNull` when the index is past the end.

## tagOf

`fn`, at line 95.

```vyrn
fn tagOf(v: Json) -> String
```

A bare string's content (the wire form of a union's record with no field),
or `""`. No record can be named `""`, so the sentinel cannot collide with a
real tag.

## pushType

`fn`, at line 107.

```vyrn
fn pushType(
    iss: modify Array<Issue>,
    path: String,
    expected: String,
    found: String,
) -> Unit
```

`json.type`: `expected <what>, found <kind>`.

## pushLength

`fn`, at line 117.

```vyrn
fn pushLength(iss: modify Array<Issue>, path: String, size: Int64, found: Int64) -> Unit
```

``json.type`` for an array of `found` elements where the type has `size`.

## pushMissing

`fn`, at line 122.

```vyrn
fn pushMissing(iss: modify Array<Issue>, path: String, field: String) -> Unit
```

``json.missing``: `` missing required field `name` ``.

## indexPath

`fn`, at line 127.

```vyrn
fn indexPath(parent: String, i: Int64) -> String
```

A path extended by an array index.

## pathAt

`fn`, at line 139.

```vyrn
fn pathAt(path: String, seg: String, idx: Int64) -> String
```

The path of a value a decoder reads: `path` itself when `idx` is `-2`,
`path[idx]` for an element, and `path.seg` for a member when `idx` is `-1`.
A decoder builds it only for an Issue or for its own members, so a value
that decodes builds no path.

Every record in an array copies the array's path, and a stranger chooses the
keys in it. So a value whose path would pass 1,000 bytes has the path of the
nearest value around it that stays below.

## full

`fn`, at line 152.

```vyrn
fn full(iss: Array<Issue>) -> Bool
```

Whether `iss` holds as many Issues as one document may cause. The elements
and entries that follow are then read past: a wrong one of 3 bytes causes an
Issue for each member of its type.

## openDoc

`fn`, at line 160.

```vyrn
fn openDoc(src: String) -> JsonReader
```

A reader over `src`.

## closeDoc

`fn`, at line 165.

```vyrn
fn closeDoc(p: modify JsonReader) -> Array<Issue>
```

Ends a decode: `[]`, or the one `json.parse` Issue of a refused document.

## kindAt

`fn`, at line 175.

```vyrn
fn kindAt(p: JsonReader) -> Int64
```

The kind of the value at the cursor, as `std/json/reader`'s `kindAt` names it.

## kindName

`fn`, at line 179.

```vyrn
fn kindName(k: Int64) -> String
```

## expect

`fn`, at line 186.

```vyrn
fn expect(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
    kind: Int64,
    what: String,
) -> Bool
```

Whether the value at the cursor is of `kind`, a `kindAt` kind. If it is
not, records `expected <what>, found <kind>` at the value's path (see
`pathAt`) and reads the value past.

## readNull

`fn`, at line 206.

```vyrn
fn readNull(p: modify JsonReader) -> Bool
```

Reads a `null` at the cursor and answers whether there was one: the wire
form of an absent `Option`.

## readString

`fn`, at line 214.

```vyrn
fn readString(p: modify JsonReader) -> String
```

## skipValue

`fn`, at line 218.

```vyrn
fn skipValue(p: modify JsonReader) -> Unit
```

## enterObject

`fn`, at line 222.

```vyrn
fn enterObject(p: modify JsonReader) -> Bool
```

## enterArray

`fn`, at line 226.

```vyrn
fn enterArray(p: modify JsonReader) -> Bool
```

## readKey

`fn`, at line 230.

```vyrn
fn readKey(p: modify JsonReader) -> String
```

## keyIs

`fn`, at line 234.

```vyrn
fn keyIs(p: modify JsonReader, name: String) -> Bool
```

## nextMember

`fn`, at line 238.

```vyrn
fn nextMember(p: modify JsonReader) -> Bool
```

## nextItem

`fn`, at line 242.

```vyrn
fn nextItem(p: modify JsonReader) -> Bool
```

## keySet

`fn`, at line 246.

```vyrn
fn keySet() -> JsonKeySet
```

## member

`fn`, at line 252.

```vyrn
fn member(p: modify JsonReader, seen: Bool, key: String) -> Unit
```

Reads past the `:` after a record member's `key`, or refuses the key as a
duplicate when the member was `seen`.

## mapMember

`fn`, at line 262.

```vyrn
fn mapMember(p: modify JsonReader, keys: modify JsonKeySet, key: String) -> Bool
```

Records `key` in `keys` and reads past the `:`, answering `true`; or
refuses the key as a duplicate and answers `false`.

## skipMember

`fn`, at line 272.

```vyrn
fn skipMember(p: modify JsonReader, keys: modify JsonKeySet, key: String) -> Unit
```

Reads a member no field claims: an unknown field is ignored, but its key
may not repeat and its value must be JSON.

## tagAt

`fn`, at line 305.

```vyrn
fn tagAt(p: modify JsonReader, key: String) -> String
```

The value of the member `key` of the object at the cursor, a string's text or
the number or keyword as written, and `""` if it has none. The cursor
stays, unless the document is refused on the way.

## pushTag

`fn`, at line 335.

```vyrn
fn pushTag(
    p: modify JsonReader,
    iss: modify Array<Issue>,
    path: String,
    key: String,
    expected: String,
    tag: String,
) -> Unit
```

Records why the tag `tag`, as `tagAt` answers it, names no member of the union at
the cursor: the field `key` at `path` is missing or is none of `expected`.

## takeIssues

`fn`, at line 363.

```vyrn
fn takeIssues(iss: modify Array<Issue>, base: Int64) -> Array<Issue>
```

Moves `iss[base..]` out, in order: a record puts its members' Issues back
in declaration order with `putIssues`.

## putIssues

`fn`, at line 377.

```vyrn
fn putIssues(iss: modify Array<Issue>, late: Array<Issue>, a: Int64, b: Int64) -> Unit
```

Appends `late[a..b]`, end excluded, to `iss`.

## dString

`fn`, at line 398.

```vyrn
fn dString(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
) -> Array<String>
```

## dBool

`fn`, at line 412.

```vyrn
fn dBool(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
) -> Array<Bool>
```

## dInt

`fn`, at line 439.

```vyrn
fn dInt(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
    bits: Int64,
) -> Array<Int64>
```

A JSON integer-syntax number, exact, that fits `bits` bits. A fraction, an
exponent or a magnitude outside them is `expected integer`, never a rounded or
wrapped value.

## dUInt

`fn`, at line 462.

```vyrn
fn dUInt(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
    bits: Int64,
) -> Array<UInt64>
```

[`dInt`](#e-dInt) of an integer of at least 0, which may pass `Int64.max`.

## dFloat64

`fn`, at line 488.

```vyrn
fn dFloat64(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
) -> Array<Float64>
```

A JSON number, rounded once: decimal to `Float64` to `Float32` rounds twice and
is wrong near a `Float32` tie. Integer syntax is accepted: `1` is `1.0`. A
number past the largest float is refused, because no JSON writes `inf` back.

## dFloat32

`fn`, at line 508.

```vyrn
fn dFloat32(
    p: modify JsonReader,
    path: String,
    seg: String,
    idx: Int64,
    iss: modify Array<Issue>,
) -> Array<Float32>
```

## keyInt

`fn`, at line 536.

```vyrn
fn keyInt(key: String, path: String, iss: modify Array<Issue>, bits: Int64) -> Array<Int64>
```

## keyUInt

`fn`, at line 546.

```vyrn
fn keyUInt(
    key: String,
    path: String,
    iss: modify Array<Issue>,
    bits: Int64,
) -> Array<UInt64>
```

## keyBool

`fn`, at line 561.

```vyrn
fn keyBool(key: String, path: String, iss: modify Array<Issue>) -> Array<Bool>
```

## keyString

`fn`, at line 569.

```vyrn
fn keyString(key: String, path: String, iss: modify Array<Issue>) -> Array<String>
```

## jsonDecoders

`fn`, at line 581.

```vyrn
gen fn jsonDecoders(t: TypeArg) -> Code
```

Writes the decoders `fromJson` calls: for each root, the entry that reads a
document into `Validation<T>`, and for each node, the function that decodes
the value at a reader's cursor into zero or one value. Generated source
cannot spell reserved names, so it writes `VyrnRt_` for `std/json`'s,
`VyrnRd_` for this module's, `VyrnVd_` for `std/validation`'s, `VyrnWp_` for a
`where` type's predicate and `VyrnWr_` for one rule of it.

---

From https://vyrn-lang.github.io/docs/std/json/decoder.html — generated by `site/export.vyrn` from the Vyrn repository.
