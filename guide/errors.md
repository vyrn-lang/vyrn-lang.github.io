# Errors

An absent value is an `Option` and a failure is a `Result`. Handle one where you can, and hand it on with `?` where you cannot.

## Option and Result

- `Option<T>` is `Some(value)` or `None`. Use it when there may be nothing, as with a key in a map.
- `Result<T, E>` is `Ok(value)` or `Err(why)`. Use it when something can go wrong and the caller should know why.

The type shows which calls can fail, and you cannot read the value without looking.

```vyrn
// There is no null. An absent value is `Option<T>`, a failure is
// `Result<T, E>`, and `?` returns the failure to the caller untouched.
import { parseInt64 } from "std/num"

fn doubled(text: String) -> Result<Int64, String> {
    return match parseInt64(text) {
        Some(v) => Ok(v * 2),
        None => Err("not a number: " + text),
    }
}

// `?` unwraps the success and returns the error to this function's caller.
fn quadrupled(text: String) -> Result<Int64, String> {
    let twice = doubled(text)?
    return Ok(twice * 2)
}

fn showResult(r: Result<Int64, String>) -> String {
    return match r {
        Ok(n) => n.toString(),
        Err(why) => why.copy(),
    }
}

export fn demo() -> String {
    return String.join([showResult(quadrupled("7")), showResult(quadrupled("seven"))], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
28
not a number: seven
```

`?` takes the value out of an `Ok`. On an `Err` it leaves the function and returns that `Err`.

## Pick the shortest form

- `value ?? 3` gives a default.
- `value?` hands the failure to the caller.
- `let Some(x) = value else { .. }` leaves early.
- `if let Some(x) = value { .. }` does something only when there is a value.
- `value.map(f)` changes a success and leaves a failure alone.
- `match` handles each case.

```vyrn
// `??` gives a default, `?` hands a failure on, and `map` changes a success
// without opening it.
import { parseInt64 } from "std/num"

fn number(text: String) -> Result<Int64, String> {
    let Some(n) = parseInt64(text.trim()) else { return Err("`\{text}` is not a number") }
    return Ok(n)
}

fn ratio(line: String) -> Result<Int64, String> {
    let parts = line.split("/")
    if parts.length != 2 {
        return Err("write one `/`")
    }
    let top = number(parts[0])?
    let bottom = number(parts[1])?
    if bottom == 0 {
        return Err("the bottom is 0")
    }
    return Ok(top / bottom)
}

fn show(r: Result<Int64, String>) -> String {
    return match r {
        Ok(n) => "= \{n}",
        Err(why) => "error: \{why}",
    }
}

export fn demo() -> String {
    let retries = parseInt64("many") ?? 3
    return String.join([
        show(ratio("84 / 2")),
        show(ratio("84 / x")),
        show(ratio("84 / 0").map(n -> n + 1)),
        "retries \{retries}",
    ], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
= 42
error: ` x` is not a number
error: the bottom is 0
retries 3
```

`?` changes nothing on the way. In a function that returns a `Result`, `?` works on a `Result` with the same error type. For an `Option`, write `let .. else` and say what went wrong.

## A failure you ignore

A `Result` that nothing reads is refused. When you do not care, say so: `let _ = removeFile("old.txt")`.

## Many problems at once

`?` stops at the first problem. A form or a config file should report all of them. That is `Validation<T>`: `Valid(value)`, or `Invalid(issues)` with a path and a message for each. [JSON and validation](https://vyrn-lang.github.io/guide/json.html) uses it.

## Panic

`panic("why")` ends the program with a message and exit code 1. Use it for what cannot happen, never for bad input. Nothing catches it.

An index out of range, a division by zero and a broken rule end the program in the same way. A server is the exception: there only the one request fails, with a 500.

## ? on your own type

`?` works through a protocol, `Fallible`. A type that has it says which values are a success and how to build a failed one.

```vyrn
// `?` works on your own type too: implement `Fallible`, say which side of the
// sum a value is on, how to read the success and the failure, and how to build
// a failed value. The operator resolves through it, and the failure reaches
// the caller with its payload intact.
import { panic } from "std/assert"

type NotFound = {}

type ServerError = { value: String }

type HttpError = NotFound | ServerError

type Body = { value: String }

type Failed = { value: HttpError }

type Http = Body | Failed

impl Fallible for Http {
    type Output = String
    type Failure = HttpError

    fn isSuccess(self) -> Bool {
        return match self {
            Body(b) => true,
            Failed(e) => false,
        }
    }

    // `?` calls `success` only after `isSuccess` answered true, and `failure`
    // only after it answered false, so the `panic` arms are unreachable.
    // `panic` is how an arm says it has no value.
    fn success(self) -> Output {
        return match self {
            Body(b) => b.copy(),
            Failed(e) => panic("success on Failed"),
        }
    }

    fn failure(self) -> Failure {
        return match self {
            Body(b) => panic("failure on Body"),
            Failed(e) => e.copy(),
        }
    }

    fn fail(f: consume Failure) -> Http {
        return Failed(f)
    }
}

fn fetch(code: Int64) -> Http {
    if code == 200 {
        return Body("hello")
    }
    if code == 404 {
        return Failed(NotFound)
    }
    return Failed(ServerError("upstream timed out"))
}

fn shout(code: Int64) -> Http {
    let body = fetch(code)?
    return Body(body + "!")
}

fn describeHttp(h: Http) -> String {
    return match h {
        Body(b) => "body " + b,
        Failed(e) => describeError(e),
    }
}

fn describeError(e: HttpError) -> String {
    return match e {
        NotFound => "not found",
        ServerError(m) => "server error: " + m,
    }
}

export fn demo() -> String {
    return String.join([describeHttp(shout(200)), describeHttp(shout(404)), describeHttp(shout(500))], "\n")
}

import { print } from "std/io"

fn main() -> Int64 {
    print(demo())
    return 0
}
```

Built output:

```
body hello!
not found
server error: upstream timed out
```

---

From https://vyrn-lang.github.io/guide/errors.html — generated by `site/export.vyrn` from the Vyrn repository.
