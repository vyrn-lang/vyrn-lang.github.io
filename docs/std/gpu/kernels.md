# std/gpu/kernels

A device that runs one function over many indexes, and the CPU's threads as one.

## Kernels

`protocol`, at line 10.

```vyrn
protocol Kernels {
    /// `f` of each index from 0 up to `n`, in order.
    fn fill<T>(self, n: Int64, f: fn(Int64) -> T effects trap + lane) -> Array<T>

    /// `f` of each element of `xs`, in order.
    fn map<T, R>(self, xs: Array<T>, f: fn(T) -> R effects trap + lane) -> Array<R>

    /// `xs` folded by `f` from `zero`: each run of 256 elements from its first,
    /// then `zero` and those answers in order. So a rounding `f` gives one answer
    /// on every device, and an associative `f` the fold of `xs`.
    fn reduce<T>(self, xs: Array<T>, zero: T, f: fn(T, T) -> T effects trap) -> T

    /// `fill` whose elements stay on the device, for its next kernels to read.
    fn keep<T>(self, n: Int64, f: fn(Int64) -> T effects trap + lane) -> DeviceArray<T>

    /// `fill` that returns while the device runs: the program goes on, and `finish` gives the
    /// elements. The CPU's threads, and a group of devices, are done when it returns.
    fn start<T>(self, n: Int64, f: fn(Int64) -> T effects trap + lane) -> Started<T>

    /// `xs` on the device, so each kernel that reads it finds it there.
    fn send<T>(self, xs: consume Array<T>) -> DeviceArray<T>

    /// `reduce` of an array on the device, which stays there.
    fn reduceKept<T>(self, xs: DeviceArray<T>, zero: T, f: fn(T, T) -> T effects trap) -> T

    /// The turns of a loop, from 0 up to `n`, for `parallel i in dev.lanes(n)`, or
    /// `await parallel i in dev.lanes(n)` if `dev` may be a GPU. A turn writes only
    /// its own elements of an array from outside the loop, so the turns may run at once, and
    /// the loop gives what it gives in order.
    fn lanes(self, n: Int64) -> Turns where value.count == n
}
```

A device that computes arrays by one function of an index or an element. Each
device gives the same results.

## Tensors

`protocol`, at line 43.

```vyrn
protocol Tensors: Kernels {
    /// The product of `a`, whose rows have `inner` elements, and `b`, which has `inner` rows. Each
    /// element of it is a sum of `inner` products that wraps to an `Int32`: up to 131,071 products
    /// it never does.
    fn matmul(self, a: DeviceArray<Int8>, b: DeviceArray<Int8>, inner: Int64) -> DeviceArray<Int32>
}
```

A device that multiplies matrices. A matrix is an array of its rows, one after another.

## DeviceKind

`type`, at line 60.

```vyrn
type DeviceKind = "discrete" | "integrated" | "virtual" | "software" | "other"
```

How a device is attached to the machine: `"other"` if its driver does not say.

## DeviceInfo

`type`, at line 64.

```vyrn
type DeviceInfo = {
    /// The name its driver gives it.
    export name: String,
    export kind: DeviceKind,
    /// The bytes of the largest array a kernel can read or return.
    export largestArray: Int64,
    /// The company that made it; `None` if std does not know its number.
    export maker: Option<String>,
    /// The driver and its version, as the driver writes them.
    export driver: Option<String>,
    /// A name that is the same after a restart, unless the card moved to another slot.
    export id: Option<String>,
    /// The bytes of its largest memory. An integrated device shares it with the CPU.
    export memory: Option<Int64>,
    /// The bytes of it the program may still take. Other programs change it.
    export freeMemory: Option<Int64>,
}
```

What a device says of itself. It says nothing about what a kernel may use: the device's type
does.

## Turns

`type`, at line 84.

```vyrn
type Turns = { export count: Int64 where value <= 2147483648, jobs: Int64 }
```

The turns of a loop that may run at once: at most 2^31, so that an index computed from a
turn's number does not wrap.

## DeviceArray

`type`, at line 122.

```vyrn
type DeviceArray<T> = { xs: Array<T> }
```

An array a device holds. A kernel of that device reads `a[i]` with no copy. Elsewhere
`await a.get(i)` brings one element back and `await a.toArray()` all of them. It never
changes, so where its elements are shows in the time alone.

## DeviceArray.get

`fn`, at line 213.

```vyrn
fn get(self, i: Int64) -> T
```

Element `i`, which comes back by itself if the device alone has the array.

## DeviceArray.toArray

`fn`, at line 233.

```vyrn
fn toArray(consume self) -> Array<T>
```

The elements as an array of the program's, and the end of the device's hold.

## Started

`type`, at line 242.

```vyrn
type Started<T> = { xs: DeviceArray<T> }
```

The elements a kernel computes since its `start`.

## Started.finish

`fn`, at line 247.

```vyrn
fn finish(consume self) -> Array<T>
```

The elements, once the kernel is done. If a lane failed a check, the program stops
here.

## Claimed

`type`, at line 271.

```vyrn
type Claimed<T> = { xs: Array<T>, marks: Array<UInt8>, writes: Int64 }
```

An array for a `parallel` loop whose turns write elements the compiler cannot prove to
be different ones: `out[to[i]] = x`. `take` then checks that no element was written
twice. A turn may not read it.

## Claimed.of

`fn`, at line 275.

```vyrn
fn of(n: Int64, v: T) -> Claimed<T>
```

`n` elements, each `v` until one is written.

## Claimed.take

`fn`, at line 286.

```vyrn
fn take(consume self) -> Array<T>
```

The elements, if none was written twice. Otherwise the program stops.

## reduceSize

`fn`, at line 315.

```vyrn
fn reduceSize() -> Int64
```

How many elements a device folds in one run of `reduce`. The answer depends on
it if `f` rounds.

## reduceRuns

`fn`, at line 320.

```vyrn
fn reduceRuns<T>(
    xs: Array<T>,
    from: Int64,
    out: consume Array<T>,
    f: fn(T, T) -> T effects alloc + trap + unbounded,
) -> Array<T>
```

Each run of `xs` from element `from` on folded by `f` from its first, after `out`.

## reduceEnd

`fn`, at line 342.

```vyrn
fn reduceEnd<T>(
    runs: Array<T>,
    zero: T,
    f: fn(T, T) -> T effects alloc + trap + unbounded,
) -> T
```

The answers of the runs folded by `f` from `zero`: what `reduce` answers.

## Shares

`protocol`, at line 402.

```vyrn
protocol Shares: Kernels {
    fn startTogether<T>(
        each: Array<Self>,
        n: Int64,
        f: fn(Int64) -> T effects trap + lane,
    ) -> Started<T>
    fn sendTogether<T>(each: Array<Self>, xs: consume Array<T>) -> DeviceArray<T>
    fn lanesTogether(each: Array<Self>, n: Int64) -> Turns where value.count == n
}
```

A device that can share one kernel with others of its type. Each member is one of `Kernels`
for all of `each` together, and gives what one of them would.

## DeviceGroup

`type`, at line 414.

```vyrn
type DeviceGroup<D: Shares> = { each: Array<D> }
```

Devices of one type that run each kernel together. A faster one takes more of the lanes, and
the results are those of one device.

## DeviceGroup.of

`fn`, at line 417.

```vyrn
fn of(each: Array<D> where value.length > 0) -> DeviceGroup<D>
```

## DeviceGroup.devices

`fn`, at line 422.

```vyrn
fn devices(read self) -> Array<D>
```

The devices in it.

## Cpu

`type`, at line 464.

```vyrn
type Cpu = { count: Int64 }
```

The CPU as a device.

## Cpu.threads

`fn`, at line 469.

```vyrn
fn threads() -> Cpu
```

The CPU's threads: as many as the host runs jobs on, or one if the host runs no
jobs.

---

From https://vyrn-lang.github.io/docs/std/gpu/kernels.html — generated by `site/export.vyrn` from the Vyrn repository.
