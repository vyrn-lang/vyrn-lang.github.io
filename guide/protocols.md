# Protocols

Declare the methods a type has to have, implement them, and write one function for all types that do.

## Declare and implement

```vyrn
import { print } from "std/io"

protocol Pretty {
    fn pretty(self) -> String
}

impl Pretty for Int64 {
    fn pretty(self) -> String {
        return self.toString()
    }
}

impl Pretty for Bool {
    fn pretty(self) -> String {
        if self {
            return "yes"
        }
        return "no"
    }
}

fn label<T: Pretty>(x: T) -> String {
    return "[" + x.pretty() + "]"
}

fn main() -> Int64 {
    print(label(41))
    print(label(true))
    return 0
}
```

Built output:

```
[41]
[yes]
```

1. `protocol Pretty` The methods a type has to have.
2. `impl Pretty for Int64` Adds `pretty` to a built-in type.
3. `<T: Pretty>` Limits `label` to types with an `impl Pretty`. For two protocols, write `<T: Show + Eq>`.
4. `x.pretty()` Compiles because of that limit.

A separate `label` is compiled for each type, with a direct call to the right `pretty`.

## Show, Eq and Hashable

Three protocols connect a type to the language. A type has each of them if all its fields do, and no `impl` is needed:

| Protocol | Used by | Without an `impl` |
| --- | --- | --- |
| `Show` | `print` and `\{..}` in a string | `Point { x: 3, y: 4 }` |
| `Eq` | `==` and `!=` | compares each field |
| `Hashable` | [map keys](https://vyrn-lang.github.io/guide/collections.html#mapwork) | uses each field |

Write an `impl` to choose something else:

```vyrn
import { print } from "std/io"

type Point = { x: Int64, y: Int64 }

impl Show for Point {
    fn toString(self) -> String {
        return "(\{self.x}, \{self.y})"
    }
}

fn main() -> Int64 {
    let here = Point(3, 4)
    print("I am at \{here}")
    print(here == Point(3, 4))
    return 0
}
```

Built output:

```
I am at (3, 4)
true
```

1. `impl Show for Point` Replaces the usual text.
2. `here == Point(3, 4)` No `impl Eq` is needed.

Two rules apply:

- If a type has its own `Eq`, it needs its own `Hashable` too. Equal keys have to have equal hashes.
- A type with private fields is compared and printed only in its own file. Write the `impl` there to allow it elsewhere.

## Your type in a for loop

A type with an `impl Iterate` can be used in `for`:

```vyrn
import { print } from "std/io"

type Countdown = { steps: Array<Int64> }

impl Iterate for Countdown {
    fn size(self) -> Int64 {
        return self.steps.length
    }

    fn nth(read self, i: Int64) -> read Int64 {
        return self.steps[i]
    }
}

fn main() -> Int64 {
    let countdown = Countdown { steps: [3, 2, 1] }
    for n in countdown {
        print(n)
    }
    return 0
}
```

Built output:

```
3
2
1
```

1. `fn size` The number of elements.
2. `fn nth` The element at a position. `read Int64` refers to the element inside `self` without a copy.

[Containers of your own](https://vyrn-lang.github.io/guide/containers.html) adds indexing and a length.

## Require another protocol

A protocol can build on a second one:

```vyrn
import { print } from "std/io"

protocol Priced {
    fn price(self) -> Int64
}

protocol Taxed: Priced {
    fn rate(self) -> Int64
}

type Tea = { cents: Int64 }

impl Priced for Tea {
    fn price(self) -> Int64 {
        return self.cents
    }
}

impl Taxed for Tea {
    fn rate(self) -> Int64 {
        return 7
    }
}

fn total<T: Taxed>(x: T) -> Int64 {
    return x.price() + x.price() * x.rate() / 100
}

fn main() -> Int64 {
    print(total(Tea { cents: 300 }))
    return 0
}
```

Built output:

```
321
```

1. `protocol Taxed: Priced` A type needs an `impl Priced` before it can have an `impl Taxed`.
2. `<T: Taxed>` This limit allows the methods of both.

## Functions and constants of a type

A method without `self` belongs to the type. A protocol can also require a constant:

```vyrn
import { print } from "std/io"

protocol Start {
    let SIZE: Int64

    fn empty() -> Self
}

type Packet = { count: Int64 }

impl Start for Packet {
    let SIZE: Int64 = 16

    fn empty() -> Packet {
        return Packet { count: 0 }
    }
}

fn several<T: Start>(n: Int64) -> Array<T> {
    let mut out: Array<T> = []
    for _ in 0..n {
        out.push(T.empty())
    }
    return out
}

fn room<T: Start>(xs: Array<T>) -> Int64 {
    return xs.length * T.SIZE
}

fn main() -> Int64 {
    let ps = several<Packet>(3)
    print(ps.length)
    print(room(ps))
    return 0
}
```

Built output:

```
3
48
```

1. `let SIZE: Int64` Each implementation gives it a value.
2. `fn empty() -> Self` `Self` is the type that implements the protocol.
3. `T.empty()` Called on the type parameter.
4. `several<Packet>(3)` No argument shows the type, so the call names it.

## Two methods with the same name

If a type has two protocols with a `draw`, the call names the protocol:

```vyrn
import { print } from "std/io"

protocol Screen {
    fn draw(self) -> String
}

protocol Lottery {
    fn draw(self) -> String
}

type Ticket = { number: Int64 }

impl Screen for Ticket {
    fn draw(self) -> String {
        return "[\{self.number}]"
    }
}

impl Lottery for Ticket {
    fn draw(self) -> String {
        return "drew \{self.number}"
    }
}

fn main() -> Int64 {
    let t = Ticket { number: 12 }
    print(t::Screen.draw())
    print(t::Lottery.draw())
    return 0
}
```

Built output:

```
[12]
drew 12
```

1. `t::Screen.draw()` The `draw` of `Screen`.

## An impl without a body

A protocol can describe how its method is built from the fields of a type:

```vyrn
import { print } from "std/io"

protocol Cost {
    fn cost(self) -> Int64

    derive cost {
        start => 0
        field(sum, x) => sum + x.cost()
    }
}

impl Cost for Int64 {
    fn cost(self) -> Int64 {
        return self
    }
}

impl Cost for String {
    fn cost(self) -> Int64 {
        return 0
    }
}

type Trip = { city: String, flight: Int64, hotel: Int64 }

impl Cost for Trip {}

fn main() -> Int64 {
    print(Trip { city: "Oslo", flight: 120, hotel: 300 }.cost())
    return 0
}
```

Built output:

```
420
```

1. `derive cost` The rule for all types with fields.
2. `start => 0` The value before the first field.
3. `field(sum, x)` Called for each field with the result so far.
4. `impl Cost for Trip {}` Uses the rule, because it has no `fn cost`.

## Types a protocol leaves open

A protocol can contain a `type` line without a type, which each implementation fills in. The protocol behind `?` uses it for the type of the result. [Errors](https://vyrn-lang.github.io/guide/errors.html#fallible) has an example.

## Where an impl may stand

An `impl` stands in the package of the protocol or in the package of the type. Without this rule, two libraries could implement the same protocol for the same type in different ways.

If both come from other packages, wrap the value in a record of your own.

A protocol can also contain a theorem that each `impl` has to prove. See [Laws](https://vyrn-lang.github.io/guide/laws.html).

---

From https://vyrn-lang.github.io/guide/protocols.html — generated by `site/export.vyrn` from the Vyrn repository.
