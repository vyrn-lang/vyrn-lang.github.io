# Generators and annotations

Functions that run at compile time and return Vyrn code, from a table, a file or a type.

## A function that writes code

A `gen fn` runs while the program compiles and returns code:

```vyrn
import { join } from "std/generator/code"

export gen fn squares() -> Code {
    let mut arms: Array<Code> = []
    let mut i = 1
    while i <= 9 {
        let square = i * i
        arms.push(vyrn"if n == \{i} { return \{square} }")
        i += 1
    }
    let body = join(arms, vyrn"\n")
    return vyrn"""
        export fn squareOf(n: Int64) -> Int64 {
            \{body}
            return 0
        }

        """
}
```

1. `export gen fn` Called by the compiler, not by the running program.
2. `arms.push(` Vyrn code in quotes. `\{ }` inserts a value.
3. `return vyrn"""` A module with one function, which has an `if` for each number from 1 to 9.

The compiler parses the quoted code when it checks this file. A syntax error is reported here, at its line in the generator.

## Import what it wrote

A call to a generator can stand after `from`:

```vyrn
import { print } from "std/io"
import { squares } from "./gentiny"
import { squareOf } from squares()

fn main() -> Int64 {
    print(squareOf(3))
    print(squareOf(9))
    return 0
}
```

Built output:

```
9
81
```

1. `from squares()` Runs the generator and imports from the module it returns.
2. `squareOf(3)` An ordinary function.

The result is stored, and the generator runs again when its input has changed. To print the generated code, run `vyrn emit-gen file.vyrn`.

## What a hole means

| Type of the value | What is inserted |
| --- | --- |
| `String` | a string literal, with quotes and escapes |
| a number or `Bool` | a literal |
| `name(s)` | an identifier. It fails if `s` is not a valid one |
| `Code` | the code itself |

Text from a file can therefore not become code by accident. `join(parts, vyrn", ")` turns an array of `Code` into one, with a separator.

## Annotations

A generator can be applied to a declaration with `@`. It receives the type and generates code next to it. This one writes a function that turns records into lines of CSV:

```vyrn
import { join } from "std/generator/code"

export gen fn csv(t: TypeCode, iface: ModuleInterface) -> Code {
    let mut titles: Array<String> = []
    let mut cells: Array<Code> = []
    for field in t.info.shape[0].members {
        titles.push(field.name.copy())
        cells.push(vyrn"row.\{name(field.name)}.toString()")
    }
    let made = name("csvOf" + t.info.name)
    return vyrn"""
        fn \{made}(rows: Array<\{name(t.info.name)}>) -> String {
            let mut lines: Array<String> = [\{String.join(titles, ",")}]
            for row in rows {
                lines.push(String.join([\{join(cells, vyrn", ")}], ","))
            }
            return String.join(lines, "\\n")
        }
        """
}
```

1. `t: TypeCode` The type that the annotation stands before.
2. `for field in` Its fields.
3. `let made` The name of the new function, such as `csvOfSale`.

```vyrn
import { print } from "std/io"
import { csv } from "./csvgen"

@csv
type Sale = { item: String, cents: Int64, paid: Bool }

fn main() -> Int64 {
    print(csvOfSale([Sale("tea", 250, true), Sale("cake", 420, false)]))
    return 0
}
```

Built output:

```
item,cents,paid
tea,250,true
cake,420,false
```

1. `@csv` Runs the generator for `Sale`.
2. `csvOfSale(` Calls the generated function.

An annotation can also be a record in front of a field, such as `@Opt { short: "n" }`. It is data for a generator. An annotation that no generator reads is a compile error.

## Read a file or a module

A generator has its own limits:

| A generator can | It cannot |
| --- | --- |
| read files under the paths passed to it | write files |
| read the functions and types of a module with `moduleInterface(path)` | use the network or the clock |

The same input therefore produces the same code on every machine.

The pages of this website are read by a generator, and the [reference](https://vyrn-lang.github.io/docs.html) is generated from the comments of the standard library.

## Require exports of a module

A `contract` lists what a module has to export, such as a plugin or a page. A generator compares a module with it:

```vyrn
import { checkContract } from "std/generator/contract"
import { Error, reportHere } from "std/generator/diagnostics"

contract Plugin {
    fn title() -> String
    fn run(n: Int64) -> Int64
    let hidden: Bool = false
}

export gen fn plugin(path: String) -> Code {
    let mut out = vyrn""
    for issue in checkContract(moduleInterface(path), contractOf(Plugin)) {
        out = out + reportHere(Error, issue.message())
    }
    return out + vyrn"export fn checked() -> Bool { return true }"
}
```

1. `fn run(n: Int64)` A required function.
2. `let hidden: Bool = false` May be missing, because it has a default.
3. `moduleInterface(path)` The exports of the module.
4. `reportHere(Error` Makes each problem a compile error.

A plugin with a typing mistake in `run` is refused:

```console
$ vyrn check site/refused/noplugin.vyrn
generated by plugin("./doubled.vyrn") at site/refused/noplugin.vyrn:1:0: module must export `run`: `fn(Int64) -> Int64` (contract `Plugin`, ./plugin)
generated by plugin("./doubled.vyrn") at site/refused/noplugin.vyrn:1:0: unknown export `rum` — did you mean `run`? (contract `Plugin`, ./plugin)
```

## Read a type

`schemaOf<T>()` returns the name, the doc comment and the limits of a type. [JSON and validation](https://vyrn-lang.github.io/guide/json.html#schema) has an example.

---

From https://vyrn-lang.github.io/guide/generators.html — generated by `site/export.vyrn` from the Vyrn repository.
