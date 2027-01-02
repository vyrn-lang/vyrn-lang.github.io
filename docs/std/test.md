# std/test

How `vyrn test` runs a test: marks that skip, retry or time one, and hooks around each.

A mark is an annotation on a `test` block. A test marked with a hook, such as
`@BeforeEach`, is no test of its own: it runs around the others.

```vyrn
import { assert, assertEq } from "std/assert"
import { BeforeEach, Retry, Skip } from "std/test"
import { refund, statusOf } from "./shop"

let mut cart: Array<String> = []

@BeforeEach
test "an empty cart" {
    cart = []
}

@Retry { times: 3 }
test "the server answers" {
    assertEq(statusOf("/health"), 200)
}

@Skip { reason: "waits for the new API" }
test "a refund" {
    assert(refund(7))
}
```

A mark of your own joins in with one member. It may read the machine it runs on:

```vyrn
type NeedsKey = { name: String }

impl TestMark for NeedsKey {
    fn mark(self, plan: modify TestPlan) {
        if isNone(env(self.name)) {
            plan.skip = Some("\{self.name} is not set")
        }
    }
}
```

## BeforeAll

`type`, at line 48.

```vyrn
type BeforeAll = {}
```

Runs once, before the first test. If it fails, no test runs.

## BeforeEach

`type`, at line 51.

```vyrn
type BeforeEach = {}
```

Runs before each test. If it fails, the test fails without running.

## AfterEach

`type`, at line 54.

```vyrn
type AfterEach = {}
```

Runs after each test, whether the test passed or failed.

## AfterAll

`type`, at line 57.

```vyrn
type AfterAll = {}
```

Runs once, after the last test.

## OwnTest

`type`, at line 60.

```vyrn
type OwnTest = {}
```

A test of its own, which a block without a hook's mark is.

## TestPhase

`type`, at line 63.

```vyrn
type TestPhase = OwnTest | BeforeAll | BeforeEach | AfterEach | AfterAll
```

When a `test` block runs.

## TestPlan

`type`, at line 66.

```vyrn
type TestPlan = {
    export phase: TestPhase,
    /// Why the test does not run.
    export skip: Option<String>,
    /// Whether the test is still to be written or fixed. It does not run.
    export todo: Bool,
    /// Whether the test must fail to pass.
    export fails: Bool,
    /// Whether the file's tests without this mark are left out.
    export only: Bool,
    /// How many times to run it at most, until it passes.
    export attempts: Int64,
    /// How many times it must pass in a row.
    export runs: Int64,
    /// The most real time a run may take; `None` sets no limit.
    export timeout: Option<Duration>,
}
```

How `vyrn test` runs one `test` block. Each mark on the block changes it.

## TestMark

`protocol`, at line 85.

```vyrn
protocol TestMark {
    fn mark(self, plan: modify TestPlan)
}
```

A value that changes how the `test` block it marks runs.

## Skip

`type`, at line 114.

```vyrn
type Skip = { export reason: String }
```

Leaves the test out and prints why.

## SkipIf

`type`, at line 123.

```vyrn
type SkipIf = { export when: Bool, export reason: String }
```

Leaves the test out where `when` holds.

## Todo

`type`, at line 134.

```vyrn
type Todo = {}
```

Lists the test as still to do, without running it.

## Only

`type`, at line 143.

```vyrn
type Only = {}
```

Runs only the tests of the file that carry this mark.

## Fails

`type`, at line 153.

```vyrn
type Fails = {}
```

Passes when the test fails, such as one that shows a known bug, and fails when it
passes.

## Retry

`type`, at line 162.

```vyrn
type Retry = { export times: Int64 }
```

Runs a failed test up to `times` more times and passes once a run does.

## Repeat

`type`, at line 171.

```vyrn
type Repeat = { export times: Int64 }
```

Runs the test `times` times and fails if any run fails.

## Timeout

`type`, at line 180.

```vyrn
type Timeout = { export limit: Duration }
```

Fails a run that takes longer than `limit` of real time.

## planning

`fn`, at line 204.

```vyrn
fn planning() -> Bool
```

Whether a marked block states its plan and returns. The compiler writes the call.

## planWith

`fn`, at line 210.

```vyrn
fn planWith<T: TestMark>(m: T)
```

Applies the mark `m` to the plan. The compiler writes the call for each mark of a block,
in source order.

## planBegin

`fn`, at line 215.

```vyrn
fn planBegin()
```

Makes the next call of a marked block state its plan. `vyrn test` calls it.

## planText

`fn`, at line 230.

```vyrn
fn planText() -> String
```

The plan the block stated since [`planBegin`](#e-planBegin), as JSON.

## mock

`fn`, at line 282.

```vyrn
fn mock<F>(f: F, with: F)
```

Runs `with` in place of `f` until the test ends, whoever calls `f`.

```vyrn
import { assertEq } from "std/assert"
import { calls, mock } from "std/test"
import { sendMail, signUp } from "./mail"

test "a new user gets one mail" {
    mock(sendMail, (to, text) -> Ok(1))
    signUp("ann@example.com")
    assertEq(calls(sendMail).length, 1)
    assertEq(calls(sendMail)[0].0, "ann@example.com")
}
```

`f` is a declared function or a method, `Users.find`, of any module, std's too.
`with` is a lambda or a function of `f`'s types that reads its arguments. A second
`mock` of `f` replaces the first. A mock set in a `@BeforeEach` holds for its test,
and one set in a `@BeforeAll` or `@AfterAll` for that hook alone.

`mock` stands for no function that is generic or takes a function, alone or in a
record: mock one that calls it.

## calls

`fn`, at line 288.

```vyrn
fn calls<F, C>(f: F) -> Array<C>
```

The arguments of each call of `f` since the test began, mocked or not: a value for
a function of one parameter, a tuple for one of more, and `true` for one of none.

---

From https://vyrn-lang.github.io/docs/std/test.html — generated by `site/export.vyrn` from the Vyrn repository.
