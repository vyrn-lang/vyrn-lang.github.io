# std/generator/checked-code

A checked function as data, for a library that turns it into code of another machine.

The compiler hands a `CheckedCode` to a translator, a `gen fn` a library exports, while the
program compiles:

```vyrn
import { CheckedCode, Translation, translation } from "std/generator/checked-code"

export gen fn count(code: CheckedCode) -> Translation {
    return translation([UInt8(code.fns.length)])
}
```

Each check of the function is spelled out as a comparison and a `Fail`, each generic function
is one per type, and a record is a value or an array per field, or the parts of an element. No
row allocates, does I/O or calls its own function again.
An integer of 8, 16, 32 or 64 bits.

## IntKind

`type`, at line 19.

```vyrn
type IntKind = { export bits: Int64, export signed: Bool }
```

An integer of 8, 16, 32 or 64 bits.

## Float32Kind

`type`, at line 21.

```vyrn
type Float32Kind = {}
```

## BoolKind

`type`, at line 24.

```vyrn
type BoolKind = {}
```

A `Bool`, which an array holds as a byte that is 0 or 1.

## Kind

`type`, at line 26.

```vyrn
type Kind = IntKind | Float32Kind | BoolKind
```

## Value

`type`, at line 30.

```vyrn
type Value = { export kind: Kind, export once: Bool }
```

What a function computes in: a number per value. One that is `once` is made by one row,
and read only by later rows of the same block or of a block inside it.

## ByValue

`type`, at line 33.

```vyrn
type ByValue = { export value: Int64 }
```

A parameter that is a copy in value `value`.

## ByPlace

`type`, at line 36.

```vyrn
type ByPlace = { export value: Int64 }
```

A parameter that is the caller's value, in `value`: what the function sets, the caller reads.

## Part

`type`, at line 39.

```vyrn
type Part = { export kind: Kind, export at: Int64 }
```

A number that an element of an array holds, `at` bytes after the element's first.

## Layout

`type`, at line 44.

```vyrn
type Layout = { export parts: Array<Part>, export size: Int64 }
```

How an array holds an element: its parts and the `size` bytes it takes. A record has a part
for each number in it and in the records inside it, in the order of their places, and maybe
bytes that are no part. Anything else is one part.

## ByArray

`type`, at line 48.

```vyrn
type ByArray = { export element: Layout, export written: Bool }
```

A parameter that is an array. The rows of a function name its arrays by number, in the
order of its parameters. Two parameters may be one array.

## Param

`type`, at line 50.

```vyrn
type Param = ByValue | ByPlace | ByArray
```

## Plus

`type`, at line 52.

```vyrn
type Plus = {}
```

## Minus

`type`, at line 53.

```vyrn
type Minus = {}
```

## Times

`type`, at line 54.

```vyrn
type Times = {}
```

## Quotient

`type`, at line 57.

```vyrn
type Quotient = {}
```

The quotient, rounded toward zero. The divisor is not 0, and the quotient fits.

## Remainder

`type`, at line 60.

```vyrn
type Remainder = {}
```

The remainder, with the sign of the dividend. The divisor is not 0, and by -1 it is 0.

## And

`type`, at line 61.

```vyrn
type And = {}
```

## Or

`type`, at line 62.

```vyrn
type Or = {}
```

## Xor

`type`, at line 63.

```vyrn
type Xor = {}
```

## ShiftLeft

`type`, at line 67.

```vyrn
type ShiftLeft = {}
```

A shift by 0 up to the bits of the kind, that number excluded. `ShiftRight` of a signed integer
repeats its sign.

## ShiftRight

`type`, at line 68.

```vyrn
type ShiftRight = {}
```

## Equal

`type`, at line 69.

```vyrn
type Equal = {}
```

## Unequal

`type`, at line 70.

```vyrn
type Unequal = {}
```

## Less

`type`, at line 71.

```vyrn
type Less = {}
```

## LessEqual

`type`, at line 72.

```vyrn
type LessEqual = {}
```

## BinaryOp

`type`, at line 77.

```vyrn
type BinaryOp = Plus
    | Minus
    | Times
    | Quotient
    | Remainder
    | And
    | Or
    | Xor
    | ShiftLeft
    | ShiftRight
    | Equal
    | Unequal
    | Less
    | LessEqual
```

An operation on two values of one kind. An integer result wraps to its kind, a `Float32`
one is rounded to nearest even, and each from `Equal` on makes a `Bool`. A comparison with a
NaN is false, and `Unequal` is true. `a > b` is `Less` of `b` and `a`.

## Negate

`type`, at line 92.

```vyrn
type Negate = {}
```

## Not

`type`, at line 95.

```vyrn
type Not = {}
```

The other `Bool`, or an integer with each bit flipped.

## Leading

`type`, at line 99.

```vyrn
type Leading = {}
```

How many of an integer's bits are 0 above its highest 1, or below its lowest: all of them if
it is 0.

## Trailing

`type`, at line 100.

```vyrn
type Trailing = {}
```

## Ones

`type`, at line 103.

```vyrn
type Ones = {}
```

How many of an integer's bits are 1.

## Root

`type`, at line 106.

```vyrn
type Root = {}
```

The square root of a `Float32`, rounded to nearest even. It is NaN below zero.

## UnaryOp

`type`, at line 108.

```vyrn
type UnaryOp = Negate | Not | Leading | Trailing | Ones | Root
```

## Const

`type`, at line 111.

```vyrn
type Const = { export to: Int64, export bits: Int64 }
```

Makes `to` from the low bits `bits`: an integer, a `Bool` as 0 or 1, or a `Float32`'s bits.

## Unary

`type`, at line 113.

```vyrn
type Unary = { export op: UnaryOp, export to: Int64, export a: Int64 }
```

## Binary

`type`, at line 115.

```vyrn
type Binary = { export op: BinaryOp, export to: Int64, export a: Int64, export b: Int64 }
```

## Convert

`type`, at line 120.

```vyrn
type Convert = { export to: Int64, export a: Int64 }
```

Makes `to` from `a`: an integer wraps to the kind of `to`, or is rounded to a `Float32`. A
`Float32` loses its fraction and becomes an integer of 64 bits: the nearest one if it is out of
range, and 0 if it is NaN.

## Bits

`type`, at line 124.

```vyrn
type Bits = { export to: Int64, export a: Int64 }
```

Makes `to` of the bits of `a`: a `Float32` of a `UInt32`, or a `UInt32` of a `Float32`. The sign
and the payload of a NaN that arithmetic made are the machine's.

## Count

`type`, at line 127.

```vyrn
type Count = { export to: Int64, export array: Int64 }
```

Makes `to`, an `Int64`, the length of `array`.

## Load

`type`, at line 130.

```vyrn
type Load = { export to: Int64, export array: Int64, export at: Int64, export part: Int64 }
```

Makes `to` part `part` of element `at`, an `Int64` inside the array.

## Store

`type`, at line 133.

```vyrn
type Store = {
    export array: Int64,
    export at: Int64,
    export part: Int64,
    export value: Int64,
}
```

Stores `value` as part `part` of element `at`, which no other run of the entry reads or stores.

## Join

`type`, at line 142.

```vyrn
type Join = {
    export op: BinaryOp,
    export array: Int64,
    export at: Int64,
    export value: Int64,
}
```

Stores element `at` joined with `value` by `op`, in one step: other runs of the entry may
join a value to it at the same time. The element is one integer.

## Set

`type`, at line 150.

```vyrn
type Set = { export to: Int64, export a: Int64 }
```

Sets `to`, which is not `once`, to what `a` holds.

## Call

`type`, at line 154.

```vyrn
type Call = { export callee: Int64, export to: Array<Int64>, export args: Array<Int64> }
```

Calls function `callee` and makes a value of `to` of each of its results. `args` holds a value
or an array per parameter.

## If

`type`, at line 156.

```vyrn
type If = { export holds: Int64, export then: Array<Row>, export other: Array<Row> }
```

## Cycle

`type`, at line 159.

```vyrn
type Cycle = { export body: Array<Row> }
```

Repeats `body` until a `Leave` or a `Return` leaves it.

## Leave

`type`, at line 160.

```vyrn
type Leave = {}
```

## Again

`type`, at line 161.

```vyrn
type Again = {}
```

## Return

`type`, at line 164.

```vyrn
type Return = { export values: Array<Int64> }
```

Leaves the function with a value for each of its results.

## Fail

`type`, at line 168.

```vyrn
type Fail = { export text: String, export number: Option<Int64>, export rest: String }
```

Ends this run of the entry: a check failed. The program prints `text`, then the value `number`,
if there is one, in decimal, and then `rest`.

## Action

`type`, at line 170.

```vyrn
type Action = Const
    | Unary
    | Binary
    | Convert
    | Bits
    | Count
    | Load
    | Store
    | Join
    | Set
    | Call
    | If
    | Cycle
    | Leave
    | Again
    | Return
    | Fail
```

## Row

`type`, at line 190.

```vyrn
type Row = { export line: Int64, export does: Action }
```

One step and the source line it comes from. A `Leave`, an `Again`, a `Return` and a `Fail`
are the last row of their block, and so is an `If` or a `Cycle` no path leaves at its end.

## Func

`type`, at line 197.

```vyrn
type Func = {
    export name: String,
    export file: String,
    export results: Array<Kind>,
    export params: Array<Param>,
    export values: Array<Value>,
    export rows: Array<Row>,
}
```

One function. It has no result, one, or the parts of a record. `file` is `std/math.vyrn` for
one of std's, empty for one of the program's main file, and starts with `./` for one of another
file in the project's folder, so `./std/math.vyrn` is not std's. A translator may write a machine's
own instruction for a call, if `name` and `file` name a function the machine has: the rows are
what the program computes without that machine, and the two may round differently.

## CheckedCode

`type`, at line 211.

```vyrn
type CheckedCode = {
    export fns: Array<Func>,
    export answer: Option<Layout>,
    export given: Array<TypeNode>,
}
```

The functions a function calls and itself, the entry, at 0. The entry's parameters are what it
captures and then its own. `answer` says how an array holds what the entry answers, a part for
each result, and is `None` if it answers nothing. `given` is the type `T` of
`translated<T>(f, with)` first, and then the types in it, or is empty if the call names none.
A tuple is a node of kind `tuple`.

## Translation

`type`, at line 218.

```vyrn
type Translation = { export text: String }
```

What a translator answers.

## Machine

`type`, at line 223.

```vyrn
type Machine = { export name: String }
```

What a translator writes for: `@Machine { name: "GPU" }` above its `gen fn`. The editor
says the name above each function that a program hands to the translator, and above what such
a function calls.

## translated

`fn`, at line 229.

```vyrn
intrinsic fn translated<T, A, R>(
    f: fn(A) -> R effects trap + lane,
    with: fn(CheckedCode) -> Translation,
) -> Array<UInt8>
    effects alloc
```

The bytes the translator `with` makes of `f`'s checked code while the program compiles.
`with` is an exported `gen fn`, given by its name. If it refuses `f`, or `f` is a function no
`CheckedCode` holds, the program does not compile. `T` is a type `with` reads in
`CheckedCode.given`, such as what a device was opened for.

## translates

`fn`, at line 238.

```vyrn
intrinsic fn translates<T, A>(
    f: A effects trap,
    with: fn(CheckedCode) -> Translation,
) -> Bool
```

Whether the translator `with` takes `f`, a function of any parameters. Only a `where` clause asks
it, through a function of the library that has `with`, and the compiler answers while the
program compiles.

## translation

`fn`, at line 248.

```vyrn
fn translation(bytes: Array<UInt8>) -> Translation
```

The bytes the program holds.

## refused

`fn`, at line 259.

```vyrn
fn refused(at: Int64, line: Int64, has: String) -> Translation
```

Refuses the program for what function `at` has at `line`, or for the whole function if
`line` is 0. `has` follows "it has", as in `a division of Float32`.

---

From https://vyrn-lang.github.io/docs/std/generator/checked-code.html — generated by `site/export.vyrn` from the Vyrn repository.
