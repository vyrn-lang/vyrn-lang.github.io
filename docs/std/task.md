# std/task

Waiting for the host: `sleep`, the host's timer, and the run queue.

A function that reaches a wait waits itself, and each call of it is marked `await` (language.md, Waiting).

## sleep

`fn`, at line 46.

```vyrn
fn sleep(ms: Int64)
```

Waits while the host runs other tasks, until `ms` milliseconds after the deadline of the wake this task runs in, or after the start of the program or of the request: the time the task computes before it counts against it.

## Both

`type`, at line 51.

```vyrn
type Both<A, B> = { export first: A, export second: B }
```

The results of the two tasks of a `both`, in argument order.

## First

`type`, at line 53.

```vyrn
type First<A> = { export value: A }
```

## Second

`type`, at line 55.

```vyrn
type Second<B> = { export value: B }
```

## Race

`type`, at line 58.

```vyrn
type Race<A, B> = First<A> | Second<B>
```

The task of a `race` that returned first, and its result.

## Done

`type`, at line 60.

```vyrn
type Done<T> = { export value: T }
```

## Cancelled

`type`, at line 62.

```vyrn
type Cancelled<T> = { export value: Task<T> }
```

## Joined

`type`, at line 66.

```vyrn
type Joined<T> = Done<T> | Cancelled<T>
```

What `joinOr` answers: the task's result, or its handle when the caller was cancelled while it waited.

## join

`fn`, at line 70.

```vyrn
fn join<T>(t: consume Task<T>) -> T
```

Waits for `t` to end and returns its result. If `t` is cancelled, the caller is cancelled where it waits.

## joinOr

`fn`, at line 89.

```vyrn
fn joinOr<T>(t: consume Task<T>) -> Joined<T>
```

Waits for `t` as `join` does, but a cancellation of the caller while it waits here answers `Cancelled(t)`, and the caller runs on: it decides to cancel, keep or hand on `t`, and returns. Any other wait the caller reaches after that ends it there. If `t` is cancelled, the caller is cancelled where it waits.

## settled

`fn`, at line 108.

```vyrn
fn settled<T>(t: consume Task<T>) -> Option<T>
```

Waits for `t` to end: its result, or `None` when it was cancelled or a trap ended it. A trap ends one task alone only where the program serves (`std/serve`) or a page calls it; elsewhere it ends the program.

## runningTask

`fn`, at line 124.

```vyrn
fn runningTask() -> Int64
```

The number of the running task, from 1 in start order, 0 outside every task.

## cancel

`fn`, at line 130.

```vyrn
fn cancel<T>(t: consume Task<T>)
```

Ends `t` where it waits, releasing what it holds, or releases its result when it returned. Does not wait.

## stopTask

`fn`, at line 137.

```vyrn
fn stopTask(task: Int64)
```

Cancels task `task`, whose number `runningTask` answered there, where it waits. One that ended is left as it is. Does not wait.

## Bell

`type`, at line 150.

```vyrn
type Bell = { id: Int64 }
```

A bell that tasks wait at until another task rings it. It is a plain value, so module state and a forked task may hold it; what the bell is about, the program keeps beside it:

```vyrn
while inbox.length == 0 {
    await awaitBell(news)
}

```

No other task runs between the test and the wait, so no ring is lost there.

## newBell

`fn`, at line 152.

```vyrn
fn newBell() -> Bell
```

## awaitBell

`fn`, at line 157.

```vyrn
fn awaitBell(b: Bell)
```

Waits until the next `ringBell` of `b`.

## ringBell

`fn`, at line 177.

```vyrn
fn ringBell(b: Bell)
```

Wakes every task that waits at `b`, in the order they came. Does not wait: they run once the running task waits or ends.

## Task

`type`, at line 218.

```vyrn
intrinsic type Task<T>
```

A handle the scheduler gives for a forked call, whose result `join` takes.

## both

`fn`, at line 241.

```vyrn
fn both<A, B>(first: consume Task<A>, second: consume Task<B>) -> Both<A, B>
```

Waits for both tasks: their results, in argument order. If one is cancelled, `both` cancels the other and is cancelled. If the caller is cancelled while it waits here, `both` cancels both tasks.

## race

`fn`, at line 267.

```vyrn
fn race<A, B>(first: consume Task<A>, second: consume Task<B>) -> Race<A, B>
```

The first task to return, in argument order once both started, and its result: `await race(fork f(a), fork sleep(500))`. The other is cancelled where it waits, or released if it returned. If the first to end was cancelled, `race` is cancelled. If the caller is cancelled while it waits here, `race` cancels both tasks.

## timeout

`fn`, at line 289.

```vyrn
fn timeout<T>(ms: Int64, t: consume Task<T>) -> Option<T>
```

`Some` of `t`'s result if it returns within `ms` milliseconds, else `None`, and `t` is cancelled where it waits.

## joinAll

`fn`, at line 299.

```vyrn
fn joinAll<T>(ts: consume Array<Task<T>>) -> Array<T>
```

Waits for every task: the results, in index order. If one is cancelled, or the caller is cancelled while it waits here, `joinAll` cancels the rest and is cancelled.

## Group

`type`, at line 309.

```vyrn
type Group<T> = { tasks: Array<Task<T>>, ids: Array<Int64>, limit: Int64 }
```

Tasks of one result type, at most `limit` of them running at once, joined or cancelled together; `ids` holds their run queue ids in the same order.

## group

`fn`, at line 313.

```vyrn
fn group<T>(limit: Int64 where value >= 1) -> Group<T>
```

An empty group whose tasks run at most `limit` at once. A limit below 1 traps at the call, because `room` would wait forever.

## room

`fn`, at line 321.

```vyrn
fn room<T>(g: modify Group<T>)
```

Waits until fewer than the limit of `g`'s tasks run: call it before each `fork` the group will hold. If one was cancelled, or the caller is cancelled while it waits here, `room` cancels the group's tasks and is cancelled.

## add

`fn`, at line 345.

```vyrn
fn add<T>(g: modify Group<T>, t: consume Task<T>)
```

Adds `t` to `g`.

## joinGroup

`fn`, at line 351.

```vyrn
fn joinGroup<T>(g: consume Group<T>) -> Array<T>
```

Waits for every task of `g`: the results, in the order they were added.

## cancelGroup

`fn`, at line 368.

```vyrn
fn cancelGroup<T>(g: consume Group<T>)
```

Cancels every task of `g` where it waits.

---

From https://vyrn-lang.github.io/docs/std/task.html — generated by `site/export.vyrn` from the Vyrn repository.
