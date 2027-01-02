# std/foreign

How a program calls the libraries of another language.

A program declares each function it calls, as in `extern "zlib" fn crc32(..)`, and `vyrn.json`
says which module writes the code between the two languages. That module, such as
`std/foreign/c`, exports a `gen fn library`, which gets the declarations as a `ForeignLibrary`
while the program compiles and answers the steps that build the library:

```vyrn
import { built, ForeignLibrary } from "std/foreign"
import { Translation } from "std/generator/checked-code"

export gen fn library(lib: ForeignLibrary) -> Translation {
    return built([], [])
}
```

Each call becomes one function with the name `ForeignCall.entry`. A native program is linked
with it, and then it takes the program's `unsigned char* memory` and the arguments after it,
each in as many numbers as `slots` of this module says, and then the addresses that `Answer`
asks for. Each number is a `uint64_t`, or the float that `passed` says. It returns what `Answer`
puts in slot 0, as `answered` says. An address counts from `memory`, except that of a
`ForeignPointer`. If the call cannot be made, it calls `void vyrn_stop(const char* why)`, which
the program has and which does not come back.

`vyrn run` loads the library instead, where `ForeignLibrary.loaded` is set. The function is then
`const char* entry(unsigned char* memory, uint64_t* slots)`, with the same numbers in `slots`, a
float as its bits. It writes slot 0 and returns NULL, or why the call cannot be made.

## FloatKind

`type`, at line 32.

```vyrn
type FloatKind = { export bits: Int64 }
```

A floating-point number of 32 or 64 bits.

## ScalarKind

`type`, at line 35.

```vyrn
type ScalarKind = IntKind | FloatKind | BoolKind
```

A number or a `Bool`, which takes one slot. A float is there as its bits.

## RecordKind

`type`, at line 38.

```vyrn
type RecordKind = { export of: String }
```

The library's record `of`, which `ForeignLibrary.records` describes.

## PlaceKind

`type`, at line 41.

```vyrn
type PlaceKind = IntKind | FloatKind | BoolKind | RecordKind
```

What stands behind an address.

## Nothing

`type`, at line 44.

```vyrn
type Nothing = {}
```

A function with no result.

## Scalar

`type`, at line 46.

```vyrn
type Scalar = { export kind: ScalarKind }
```

## LentText

`type`, at line 49.

```vyrn
type LentText = {}
```

A String: its address and its length. Nothing says where it ends but the length.

## MaybeText

`type`, at line 52.

```vyrn
type MaybeText = {}
```

An `Option<String>`: 1 or 0 for `None`, then the address and the length.

## MaybeScalar

`type`, at line 55.

```vyrn
type MaybeScalar = { export kind: ScalarKind }
```

An `Option` of a scalar: 1 or 0 for `None`, then the scalar.

## Elements

`type`, at line 58.

```vyrn
type Elements = { export kind: PlaceKind, export written: Bool }
```

An array lent for the call: the address of its elements and how many they are.

## Place

`type`, at line 61.

```vyrn
type Place = { export kind: PlaceKind }
```

A scalar or a record the function may change: its address.

## Whole

`type`, at line 64.

```vyrn
type Whole = { export of: String }
```

The library's record `of` by value: its address.

## ForeignPointer

`type`, at line 69.

```vyrn
type ForeignPointer = {
    export of: String,
    export maybe: Bool,
    export written: Bool,
    export given: Bool,
}
```

A pointer to the library's type `of`, which takes one slot. With `maybe` it may be NULL. With
`written` the function may change the value behind it, and with `given` the value is the
library's from now on.

## PointerPlace

`type`, at line 78.

```vyrn
type PointerPlace = { export of: String, export maybe: Bool }
```

A pointer to the library's type `of` that the function may replace by another: the address of
8 bytes that hold it. With `maybe` it may be NULL, before the call and after.

## Callback

`type`, at line 107.

```vyrn
type Callback = {
    export number: Int64,
    export args: Array<Argument>,
    export result: Returned,
}
```

A function of the program that the library may call until its own call ends, and on no other
thread. Of `args`, an `Elements` is never written, and the value behind a `ForeignPointer` stays
the library's.

It takes one slot, which holds the address of a value of the program. To call it, hand over that
address and then, for each argument, the numbers:

- a `Scalar` itself. Less than 64 bits cross as an `int32_t`, and a float as it is.
- a `LentText`: the address of the text and its length in bytes.
- an `Elements`: the address, the count of elements and their bytes. A `Whole` is an array of
  one.
- a `ForeignPointer` itself.

These addresses are those of the process. The result is a `Scalar`, `Nothing` or a `KeptText`,
which comes as the address of `struct { void (*give)(void*); uint64_t length; char text[]; }`,
or as 0 if there is no memory. The library reads it and then hands it to its `give`.

In a native program, `const void* vyrn_callback(uint64_t number, void** program)` gives the
function that makes the call. It takes `program` before the address. What the call says while
it runs ends the program past the library, which may not go on then: add 1 to
`uint32_t vyrn_lent` before the library's function and take it away after.

In a loaded library, slot -1 holds the address of
`int call(uint64_t number, uint64_t* slots)`, which takes the same numbers in `slots`, a float as
its bits, and writes the result to slot 0. If it does not return 0, the program has ended: leave
the library's function at once and return any text. With the number `UINT64_MAX` it ends the
process and says why, the text whose address is in slot 0.

## Argument

`type`, at line 114.

```vyrn
type Argument = Scalar
    | LentText
    | MaybeText
    | MaybeScalar
    | Elements
    | Place
    | Whole
    | ForeignPointer
    | PointerPlace
    | Callback
```

How an argument crosses.

## ReturnedPointer

`type`, at line 127.

```vyrn
type ReturnedPointer = { export of: String, export owned: Bool }
```

A pointer to the library's type `of`, never NULL. With `owned` it is the program's, which ends
it with a `Release`.

## KeptText

`type`, at line 130.

```vyrn
type KeptText = {}
```

A text in the library's memory, written as `KeptElements` is.

## KeptElements

`type`, at line 136.

```vyrn
type KeptElements = { export kind: PlaceKind }
```

An array in the library's memory, as five numbers of 64 bits: the address of its elements, how
many they are, how many bytes they take, the address of the function that gives the memory back
to the library, and a number for it. The program copies the elements and then calls
`void give(void* address, uint64_t count, uint64_t number)`, unless its address is 0.

## Returned

`type`, at line 139.

```vyrn
type Returned = Nothing | Scalar | Whole | ReturnedPointer | KeptText | KeptElements
```

A value that a library hands back.

## Always

`type`, at line 143.

```vyrn
type Always = { export of: Returned }
```

A result of one kind. A `Scalar` and a `ReturnedPointer` go in slot 0. The slot after the
arguments holds the address to write any other to.

## Maybe

`type`, at line 147.

```vyrn
type Maybe = { export of: Returned }
```

An `Option`: slot 0 takes 1, or 0 for `None`. The slot after the arguments holds the address to
write `of` to, if it is not `Nothing`.

## Either

`type`, at line 151.

```vyrn
type Either = { export ok: Returned, export err: Returned }
```

A `Result`: slot 0 takes 1 for `Ok`, or 0 for `Err`. The slots after the arguments hold the
address to write `ok` to and then the one for `err`, each if it is not `Nothing`.

## Answer

`type`, at line 154.

```vyrn
type Answer = Always | Maybe | Either
```

How a result crosses.

## FreeFunction

`type`, at line 157.

```vyrn
type FreeFunction = { export name: String }
```

A function of the library.

## MemberFunction

`type`, at line 161.

```vyrn
type MemberFunction = { export name: String, export of: String }
```

The function `name` of the library's type `of`. If it takes a value of it, that is the first
argument.

## Release

`type`, at line 164.

```vyrn
type Release = { export of: String }
```

What ends a value of the library's type `of`, the one argument.

## Callee

`type`, at line 167.

```vyrn
type Callee = FreeFunction | MemberFunction | Release
```

What a call reaches.

## ForeignCall

`type`, at line 187.

```vyrn
type ForeignCall = {
    export callee: Callee,
    export entry: String,
    export file: String,
    export line: Int64,
    export args: Array<Argument>,
    export result: Answer,
    export waits: Bool,
}
```

A function the program calls, declared at `line` of `file`.

With `waits` the call is made on another thread, and `entry` only prepares it. It puts the
address of this in slot 0, in the memory of the library:

```c
struct {
    void (*run)(void* job, uint64_t zero);
    void (*give)(void* slot, uint64_t one, uint64_t job);
    const char* why;
    uint64_t slot;
};
```

The program has `run` called on a thread, which makes the call. It writes why the call cannot be
made, a text that stays, or NULL, and what the result puts in slot 0. What the arguments
point at stays until then. Then the program calls `give`, which frees it. `run` may not
call `vyrn_stop`, and no argument is a `Callback`.

## Member

`type`, at line 199.

```vyrn
type Member = {
    export name: String,
    export kind: PlaceKind,
    export at: Int64,
    export count: Int64,
}
```

The field `name` of a record, `at` bytes after its start: a fixed array of `count`, or no array
if that is 0.

## Shape

`type`, at line 209.

```vyrn
type Shape = {
    export name: String,
    export file: String,
    export line: Int64,
    export size: Int64,
    export members: Array<Member>,
}
```

A record the program declares at `line` of `file` and a library takes: where its fields stand
in the program's memory. The module that builds the library has to check that the library
puts them there too.

## Setting

`type`, at line 218.

```vyrn
type Setting = {
    export name: String,
    export values: Array<String>,
    export folder: String,
}
```

A key of the library in `vyrn.json` with its strings. A relative path in it starts at `folder`.

## ForeignLibrary

`type`, at line 228.

```vyrn
type ForeignLibrary = {
    export name: String,
    export host: String,
    export project: String,
    export loaded: Bool,
    export settings: Array<Setting>,
    export records: Array<Shape>,
    export calls: Array<ForeignCall>,
}
```

A library and the functions of it that the program calls. A record stands after those that its
fields hold. `host` is the system the program is
built for: `linux`, `macos` or `windows`. `project` is the folder of the project that is built.
`loaded` says that `vyrn run` loads the library, and not that a program is linked with it.

## WrittenFile

`type`, at line 243.

```vyrn
type WrittenFile = { export name: String, export text: String }
```

A file that stands in `inputFolder` when the tool runs, such as `src/lib.rs`.

A line of `text` that starts with `//@ ` and goes on with a file and a line, as in
`//@ main.vyrn:12`, says what the lines after it were written for. What the tool says of them
is then said of that line.

## KeptFile

`type`, at line 247.

```vyrn
type KeptFile = { export name: String, export path: String }
```

A file that the tool writes to `inputFolder` and the project keeps at `path`. A later build
finds it there again, also on another machine.

## BuildStep

`type`, at line 255.

```vyrn
type BuildStep = {
    export tool: String,
    export args: Array<String>,
    export offline: Array<String>,
    export files: Array<WrittenFile>,
    export kept: Array<KeptFile>,
}
```

One run of the program `tool` with `args`, which writes an object file or a static library.

In `args`, `outputFile` stands for the path to write, `inputFolder` for the folder of `files`
and `sharedFolder` for one that all steps of the tool share. `usedFiles` stands for a file to
list what the tool read, as `make` takes it: with it, the step runs again only if one of those
files changed. `offline` are more arguments for a build that may not use the network.

## outputFile

`fn`, at line 264.

```vyrn
fn outputFile() -> String
```

What stands in `BuildStep.args` for the file the step writes.

## inputFolder

`fn`, at line 269.

```vyrn
fn inputFolder() -> String
```

What stands in `BuildStep.args` for the folder that holds `BuildStep.files`.

## usedFiles

`fn`, at line 274.

```vyrn
fn usedFiles() -> String
```

What stands in `BuildStep.args` for the file that lists what the tool read.

## sharedFolder

`fn`, at line 279.

```vyrn
fn sharedFolder() -> String
```

What stands in `BuildStep.args` for a folder that every step of the tool shares and that stays.

## slots

`fn`, at line 284.

```vyrn
fn slots(a: Argument) -> Int64
```

How many slots the argument `a` takes.

## passed

`fn`, at line 301.

```vyrn
fn passed(c: ForeignCall) -> Array<Int64>
```

The bits of the float that each slot of `c` holds, which the function `entry` takes as a
`float` or a `double`, or 0 for a slot that it takes as a `uint64_t`.

## answered

`fn`, at line 321.

```vyrn
fn answered(c: ForeignCall) -> Int64
```

The bits of the float that the function `entry` of `c` returns, or 0 if it returns a
`uint64_t`, which is also what it does for a function with no result.

## under

`fn`, at line 347.

```vyrn
fn under(folder: String, path: String) -> String
```

The path `path` of a setting whose folder is `folder`.

## named

`fn`, at line 357.

```vyrn
fn named(c: Callee) -> String
```

The name of what `c` reaches, as the program spells it.

## built

`fn`, at line 368.

```vyrn
fn built(steps: Array<BuildStep>, link: Array<String>) -> Translation
```

Answers the `steps` that build a library, and the arguments that `link` a program with it, as
clang takes them. One that stands twice is passed once, so a pair is one argument, such as
`-Wl,-framework,Security`.

## refusedLibrary

`fn`, at line 387.

```vyrn
fn refusedLibrary(why: String) -> Translation
```

Refuses the library because of `why`, a sentence with no full stop.

## refusedAt

`fn`, at line 392.

```vyrn
fn refusedAt(file: String, line: Int64, why: String) -> Translation
```

Refuses the declaration at `line` of `file` because of `why`, a sentence with no full stop.

---

From https://vyrn-lang.github.io/docs/std/foreign.html — generated by `site/export.vyrn` from the Vyrn repository.
