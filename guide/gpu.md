# Run it on the GPU

Fill an array on the GPU if one exists, otherwise on the CPU.

## Fill an array

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels } from "std/gpu/kernels"

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let squares = await device.fill(1000, i -> i * i)
    print("\{squares.length} squares, the last is \{squares[999]}")
    return 0
}
```

Built output:

```
1000 squares, the last is 998001
```

1. `Gpu.open()` The GPU, or `None` on a machine without one. `Cpu.threads()` is the replacement.
2. `await` Waits for the result. Other tasks of the program run meanwhile.
3. `device.fill` Calls the function with 0, 1, 2 and so on up to 999, and stores the results in order.

The program is the same with and without a GPU

1. `fill(1000, f)` (one call for each index)
2. GPU (many calls at the same time) or CPU, if there is no GPU (a share of the calls on each core)
3. `Array<Int64>` (the same 1,000 numbers from both)

## Work on an array

`map` and `reduce` take an array that already exists:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels } from "std/gpu/kernels"

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let squares = await device.fill(1000, i -> i * i)
    print("\{squares.length} squares, the last is \{squares[999]}")

    let odd = await device.map(squares, x -> x % 2)
    let count = await device.reduce(odd, 0, (a, b) -> a + b)
    print("\{count} of them are odd")
    return 0
}
```

Built output:

```
1000 squares, the last is 998001
500 of them are odd
```

1. `device.map` Calls the function with each element. The result has one number for each square.
2. `device.reduce` Combines all elements into one value, here their sum. `0` is the sum of an empty array.

## Fill an array of records

The function can also return a record:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels } from "std/gpu/kernels"

type Colour = { red: UInt8, green: UInt8, blue: UInt8 }

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let picture = await device.fill(
        256 * 256,
        i -> Colour { red: UInt8(i % 256), green: UInt8(i / 256), blue: 80 },
    )
    let last = picture[65535]
    print("\{picture.length} pixels, the last is \{last.red}, \{last.green}, \{last.blue}")
    return 0
}
```

Built output:

```
65536 pixels, the last is 255, 255, 80
```

1. `Colour` A record of numbers. Its fields can be integers, `Bool`, `Float32` and other records.
2. `device.fill` Returns an `Array<Colour>` with one record for each pixel.

## When the GPU is faster

A GPU wins when each element takes a lot of work and there are many elements. Each call has a fixed cost of about half a millisecond, plus the time to copy the result back.

Shorter is faster. Each group has its own scale. RTX 3060 and Ryzen 5 9600X

- 200 loop turns for each of 4,000,000 elements: GPU 4.0 ms, 12 threads 49 ms, 1 thread 371 ms
- 200 loop turns for each of 16,000 elements: GPU 0.6 ms, 12 threads 0.4 ms, 1 thread 1.2 ms
- One multiplication and one addition for each of 4,000,000: GPU 4.3 ms, 12 threads 11 ms, 1 thread 5.1 ms
- `reduce` that adds 4,000,000 numbers: GPU 22 ms, 12 threads 13 ms, 1 thread 0.5 ms

The 1,000 squares above are faster on the CPU. To compare the two on your machine, run a program a second time with `VYRN_GPU=off`.

## Go on while the GPU works

`start` returns at once, and the program waits for the result later:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels } from "std/gpu/kernels"

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let running = device.start(1000, i -> i * i)
    print("the GPU is at work")
    let squares = await running.finish()
    print("\{squares.length} squares, the last is \{squares[999]}")
    return 0
}
```

Built output:

```
the GPU is at work
1000 squares, the last is 998001
```

1. `device.start` Hands the work to the GPU. On the CPU, the work is done when `start` returns.
2. `await running.finish()` Waits for the GPU and returns the array.

## Multiply matrices

`matmul` multiplies two matrices of `Int8`, the numbers of a quantized AI model:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels, Tensors } from "std/gpu/kernels"

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let weights: Array<Int8> = [1, 2, 3, 4, 5, 6]
    let input: Array<Int8> = [10, 20, 30]
    let product = await device.matmul(device.send(weights), device.send(input), 3)
    print("\{await product.toArray()}")
    return 0
}
```

Built output:

```
[140, 320]
```

1. `device.send` Copies an array to the GPU, where it can be used many times.
2. `3` The size both matrices share: the columns of `weights` and the rows of `input`. Each array holds its rows one after another.
3. `await product.toArray()` Copies the product back, an array of `Int32`.

A GPU with a matrix unit uses it, with the same result.

## Use several GPUs

`Gpu.all()` returns every GPU of the machine, the fastest kind first. `DeviceGroup.of` combines them into one device:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, DeviceGroup, Kernels } from "std/gpu/kernels"

fn squares<D: Kernels>(device: D) -> Array<Int64> {
    return await device.fill(1000, i -> i * i)
}

fn main() -> Int64 {
    let gpus = Gpu.all()
    let results = if gpus.length > 1 {
        await squares(DeviceGroup.of(gpus))
    } else {
        await squares(Gpu.open() ?? Cpu.threads())
    }
    print("\{results.length} squares, the last is \{results[999]}")
    return 0
}
```

Built output:

```
1000 squares, the last is 998001
```

1. `<D: Kernels>` Accepts one GPU, a group and the CPU.
2. `Gpu.all()` Each GPU can also be used by itself, with a `start` of its own.
3. `DeviceGroup.of(gpus)` Splits each call between the GPUs. A faster GPU computes more of the elements.

Each GPU receives its own copy of the arrays that the function reads. Several GPUs therefore help when each element takes a lot of work.

## Read what a GPU is

`gpu.info()` returns what the driver reports about one GPU:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"

fn main() -> Int64 {
    for gpu in Gpu.all() {
        let info = gpu.info()
        print("\{info.name}: \{info.kind}")
        print("largest array: \{info.largestArray / 1048576} MiB")
        if let Some(bytes) = info.memory {
            print("memory: \{bytes / 1048576} MiB")
        }
    }
    return 0
}
```

1. `info.kind` Is `"discrete"`, `"integrated"`, `"virtual"`, `"software"` or `"other"`.
2. `info.largestArray` The largest array, in bytes, that a function can read or return on this GPU.
3. `info.memory` Is `None` if the driver does not report it.

A call with a larger array stops the program, and the error names the size and the limit.

## What the function can contain

The compiler checks each function that is passed to a device:

| Allowed | A compile error |
| --- | --- |
| integers, `Bool`, `Float32` | `Float64` |
| records of these | a record with a `String` or an array in it, unions |
| reading an array of these | building a string or an array |
| `for turn in 0..200` | a `while` loop the compiler cannot prove to end |

This function builds a string:

```console
$ vyrn check site/refused/gputext.vyrn
site/refused/gputext.vyrn:10:0: `fill` takes a `f` whose effects are at most `trap`, `lane`, and the function given here also has `alloc`; the lambda calls `digits` at line 10, which allocates at line 5 via `toString`
  fix: do that work before or after the call, or give a parameter passed on here an `effects` clause of its own
```

An index out of bounds inside the function stops the program with the usual index error.

## Keep a function ready for the GPU

A `where` clause after the result type states that a GPU can run the function:

```vyrn
import { print } from "std/io"
import { Gpu } from "std/gpu"
import { Cpu, Kernels } from "std/gpu/kernels"

fn square(n: Int64) -> Int64 where Gpu.runs(square) {
    return n * n
}

fn main() -> Int64 {
    let device = Gpu.open() ?? Cpu.threads()
    let squares = await device.fill(1000, square)
    print("\{squares.length} squares, the last is \{squares[999]}")
    return 0
}
```

Built output:

```
1000 squares, the last is 998001
```

1. `where Gpu.runs(square)` Is checked at compile time, without a GPU. The function still runs on the CPU too.

A later change that a GPU cannot run is an error at the function:

```console
$ vyrn check site/refused/gpupromise.vyrn
site/refused/gpupromise.vyrn:3:0: `square` breaks its `where` clause: a device cannot run `square`: it has a `Float64`, which no kernel holds, at line 4
```

`Gpu<Float32>.runs` is the check for a function that computes with `Float32`.

## Float32

Some GPU drivers round `Float32` differently from the CPU. A function that computes with it therefore needs a GPU opened for it:

- `Gpu.open<Float32>()` returns `None` if the driver does not guarantee the CPU's rounding.
- `vyrn build --set std/gpu/spirv.nativeFloat=true` skips that check. Use it when a different last digit is acceptable.

## Pick a GPU

The GPU needs an installed driver for Vulkan 1.2 or later. Environment variables select it:

| Variable | Effect |
| --- | --- |
| `VYRN_GPU=off` | `Gpu.open()` returns `None` |
| `VYRN_GPU=Radeon` | uses only GPUs whose name contains `Radeon` |
| `VYRN_GPU_SHARE=0` | copies each array, even if the GPU can read the program's memory |
| `VYRN_GPU_LOG=1` | prints the device that ran each call |

## Use the GPU in a web page

The same program runs its integer kernels on the GPU in a web page, through WebGPU. Serve `vyrn-gpu.js` beside `wasi-min.js`.

If the browser has no WebGPU, `Gpu.open()` returns `None`.

WebGPU does not guarantee the CPU's rounding, so `Gpu.open<Float32>()` always returns `None` in a page.

---

From https://vyrn-lang.github.io/guide/gpu.html — generated by `site/export.vyrn` from the Vyrn repository.
