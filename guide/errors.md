# Errors

`Option` for a value that may be absent, `Result` for a call that can fail, and the short forms for handling both.

## Option and Result

A value that can be absent or can fail has a type that says so:

| Type | Cases |
| --- | --- |
| `Option<T>` | `Some(value)` or `None` |
| `Result<T, E>` | `Ok(value)` or `Err(error)` |

Neither can be used as a `T` directly. The value has to be taken out first:

```vyrn
import { print } from "std/io"

fn number(text: String) -> Result<Int64, String> {
    return match Int64.parse(text) {
        Some(n) => Ok(n),
        None => Err("`\{text}` is not a number"),
    }
}

fn double(text: String) -> Result<Int64, String> {
    let n = number(text)?
    return Ok(n * 2)
}

fn main() -> Int64 {
    for text in ["7", "seven"] {
        match double(text) {
            Ok(n) => print(n),
            Err(why) => print(why),
        }
    }
    return 0
}
```

Built output:

```
14
`seven` is not a number
```

1. `Int64.parse(text)` Returns an `Option<Int64>`.
2. `number(text)?` The number after an `Ok`. After an `Err`, `double` returns that error here.
3. `match double(text)` Handles both cases.

## Pick the shortest form

| Form | Effect |
| --- | --- |
| `value ?? 3` | the value, or 3 if there is none |
| `value?` | the value, or the function returns the failure |
| `let Some(x) = value else { return 0 }` | binds `x`, or runs the block, which has to leave |
| `if let Some(x) = value { .. }` | runs the block if there is a value |
| `value.map(f)` | applies `f` to the value and keeps a failure as it is |
| `match value { .. }` | one arm for each case |

This program uses four of them:

```vyrn
import { print } from "std/io"

fn number(text: String) -> Result<Int64, String> {
    let Some(n) = Int64.parse(text) else { return Err("`\{text}` is not a number") }
    return Ok(n)
}

fn add(a: String, b: String) -> Result<Int64, String> {
    return Ok(number(a)? + number(b)?)
}

fn show(r: Result<Int64, String>) -> String {
    return match r {
        Ok(n) => "= \{n}",
        Err(why) => "error: \{why}",
    }
}

fn main() -> Int64 {
    print(show(add("40", "2")))
    print(show(add("40", "two")))
    print(show(add("40", "2").map(n -> n * 10)))
    print(Int64.parse("many") ?? 3)
    return 0
}
```

Built output:

```
= 42
error: `two` is not a number
= 420
3
```

1. `let Some(n)` Turns a `None` into an `Err` with a message. `?` cannot do that.
2. `number(a)? + number(b)?` The first failure is returned. The function has to return the same error type.
3. `.map(n -> n * 10)` Multiplies a success and keeps a failure.
4. `?? 3` The value if the text is not a number.

## A failure you ignore

A call whose `Result` is not used is a compile error. To ignore a failure, assign it to `_`:

```vyrn
let _ = removeFile("old.txt")
```

## Many problems at once

`?` stops at the first failure. For a form or a config file, a list of all problems is more useful, and `Validation<T>` holds one:

| Case | Contents |
| --- | --- |
| `Valid(value)` | the value |
| `Invalid(issues)` | the path of the field and the rule for each problem |

`validate<T>(v)` checks a value against every rule of a type:

```vyrn
import { print } from "std/io"

type Booking = {
    age: Int64 where adult: value >= 18,
    seats: Int64 where available: 1 <= value <= 8,
    from: Int64,
    until: Int64,
} where inOrder: from < until

type Draft = { age: Int64, seats: Int64, from: Int64, until: Int64 }

fn main() -> Int64 {
    let draft = Draft { age: 12, seats: 2, from: 9, until: 7 }
    match validate<Booking>(draft) {
        Valid(b) => print("booked \{b.seats}"),
        Invalid(issues) => {
            for i in issues {
                print("\{i.path}: \{i.rule} \{i.values}")
            }
        }
    }
    return 0
}
```

Built output:

```
age: Booking.age.adult [min: 18]
: Booking.inOrder [:]
```

1. `where adult: value >= 18` A rule with a name, so a failure can say which one it was.
2. `where inOrder: from < until` A rule over several fields.
3. `type Draft` The same fields without the rules, as a form sends them.
4. `i.rule` The type, the field and the name of the rule.
5. `i.values` The numbers in the rule, for a text about it.

`checkRules<Booking>(draft)` also lists the rules that hold, as a list of password rules needs. `rulesOf<Booking>()` lists them without a value.

`fromJson` returns the same type, as shown in [JSON and validation](https://vyrn-lang.github.io/guide/json.html).

## Panic

`panic("why")` prints the message and ends the program with exit code 1. It cannot be caught.

| Situation | Use |
| --- | --- |
| the input is wrong | `Result` |
| the program itself is wrong | `panic` |

These end the program the same way:

- an index outside an array
- an integer division by zero
- a rule that fails at run time

In a server, they end the request with status 500, and the server continues.

## ? on your own type

`?` works on every type with an `impl Fallible`, such as this union of a body and a failed status:

```vyrn
import { panic } from "std/assert"
import { print } from "std/io"

type Body = { text: String }

type Failed = { status: Int64 }

type Reply = Body | Failed

impl Fallible for Reply {
    type Output = String
    type Failure = Int64

    fn isSuccess(self) -> Bool {
        return match self {
            Body(_) => true,
            Failed(_) => false,
        }
    }

    // `?` calls `success` only after `isSuccess` was true, and `failure` only after it was
    // false.
    fn success(self) -> Output {
        return match self {
            Body(text) => text.copy(),
            Failed(_) => panic("not a success"),
        }
    }

    fn failure(self) -> Failure {
        return match self {
            Body(_) => panic("not a failure"),
            Failed(status) => status,
        }
    }

    fn fail(status: consume Failure) -> Reply {
        return Failed(status)
    }
}

fn load(path: String) -> Reply {
    if path == "/hello" {
        return Body("hello")
    }
    return Failed(404)
}

fn shout(path: String) -> Reply {
    return Body(load(path)? + "!")
}

fn main() -> Int64 {
    for path in ["/hello", "/other"] {
        match shout(path) {
            Body(text) => print(text),
            Failed(status) => print("failed with \{status}"),
        }
    }
    return 0
}
```

Built output:

```
hello!
failed with 404
```

1. `type Output` The type that `?` produces.
2. `fn isSuccess` Selects between the next two methods.
3. `fn success` The value of the `?` expression.
4. `fn failure` The part of a failure that is passed on.
5. `fn fail` Builds the value that the function returns after a failure.
6. `load(path)?` The text of the body, or `shout` returns the failed status.

---

From https://vyrn-lang.github.io/guide/errors.html — generated by `site/export.vyrn` from the Vyrn repository.
