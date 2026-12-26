# std/math

Numbers: `min`, `max` and `clamp` of any ordered type, whole-number helpers such as `gcd`, and the `Float64` functions of a pocket calculator.

Every function is written in Vyrn and gives the same bits on every engine. The rounding functions are exact, and each other `Float64` function states its error in ulps against the exact result.

## min

`fn`, at line 11.

```vyrn
fn min<T: Ord>(a: T, b: T) -> T
```

The lesser of two values, `a` where they are equal.

## max

`fn`, at line 16.

```vyrn
fn max<T: Ord>(a: T, b: T) -> T
```

The greater of two values, `a` where they are equal.

## clamp

`fn`, at line 21.

```vyrn
fn clamp<T: Ord>(x: T, lo: T, hi: T) -> T
```

`x` where it lies between `lo` and `hi`, and the nearer of them otherwise.

## Magnitude

`protocol`, at line 26.

```vyrn
protocol Magnitude {
    fn magnitude(self) -> Self
}
```

A number with a sign: what `abs` takes.

## abs

`fn`, at line 50.

```vyrn
fn abs<T: Magnitude>(x: T) -> T
```

`x` without its sign. `abs(Int64.min)` saturates to `Int64.max`: the language wraps, so `0 - x` would return the minimum itself.

## floorDiv

`fn`, at line 55.

```vyrn
fn floorDiv(a: Int64, b: Int64 where value > 0) -> Int64
```

`a / b` rounded down, where `/` rounds toward zero: `floorDiv(-1, 7)` is -1.

## floorMod

`fn`, at line 61.

```vyrn
fn floorMod(a: Int64, b: Int64 where value > 0) -> Int64
```

What `floorDiv` leaves, from 0 up to `b`: `floorMod(-1, 7)` is 6.

## gcd

`fn`, at line 68.

```vyrn
fn gcd(a: Int64, b: Int64) -> Int64
```

The greatest number that divides both `a` and `b`, never negative; 0 where both are 0.

## lcm

`fn`, at line 81.

```vyrn
fn lcm(a: Int64, b: Int64) -> Int64
```

The least number that both `a` and `b` divide, never negative; 0 where either is 0. Wraps past `Int64`, as `*` does.

## isNaN

`fn`, at line 87.

```vyrn
fn isNaN(x: Float64) -> Bool
```

Whether `x` is NaN, which is the one `Float64` that no `==` finds.

## isFinite

`fn`, at line 92.

```vyrn
fn isFinite(x: Float64) -> Bool
```

Whether `x` is neither an infinity nor NaN.

## pi

`fn`, at line 97.

```vyrn
fn pi() -> Float64
```

Pi, to the last bit a `Float64` holds.

## trunc

`fn`, at line 103.

```vyrn
fn trunc(x: Float64) -> Float64
```

`x` rounded toward zero to a whole number. Exact. A zero keeps its sign, and an infinity or a NaN is returned as it is.

## floor

`fn`, at line 120.

```vyrn
fn floor(x: Float64) -> Float64
```

The greatest whole number at or below `x`. Exact, with `trunc`'s zeros, infinities and NaN.

## ceil

`fn`, at line 129.

```vyrn
fn ceil(x: Float64) -> Float64
```

The least whole number at or above `x`. Exact; `ceil(-0.5)` is `-0.0`.

## round

`fn`, at line 139.

```vyrn
fn round(x: Float64) -> Float64
```

`x` rounded to the nearest whole number, a half away from zero: `round(2.5)` is `3.0` and `round(-0.5)` is `-1.0`. Exact.

## exp

`fn`, at line 167.

```vyrn
fn exp(x: Float64) -> Float64
```

e raised to `x`. Within 1 ulp. NaN gives NaN, and `x` above 709.78 gives infinity; below -745.13, zero.

## log

`fn`, at line 213.

```vyrn
fn log(x: Float64) -> Float64
```

The natural logarithm of `x`. Within 1 ulp. Zero gives -infinity, a negative `x` or NaN gives NaN, and infinity gives infinity.

## pow

`fn`, at line 254.

```vyrn
fn pow(x: Float64, y: Float64) -> Float64
```

`x` raised to `y`. Within 1 ulp, and exact where the result is a whole number a `Float64` holds. `pow(x, 0.0)` and `pow(1.0, y)` are 1 even for NaN; a negative `x` to a fractional `y` is NaN; otherwise the C99 rules for zeros and infinities hold.

## sin

`fn`, at line 457.

```vyrn
fn sin(x: Float64) -> Float64
```

Sine of `x` radians. Within 1 ulp at every finite `x`; an infinity or NaN gives NaN.

## cos

`fn`, at line 463.

```vyrn
fn cos(x: Float64) -> Float64
```

Cosine of `x` radians. Within 1 ulp at every finite `x`; an infinity or NaN gives NaN.

## tan

`fn`, at line 503.

```vyrn
fn tan(x: Float64) -> Float64
```

Tangent of `x` radians. Within 1 ulp at every finite `x`; an infinity or NaN gives NaN.

## atan2

`fn`, at line 523.

```vyrn
fn atan2(y: Float64, x: Float64) -> Float64
```

The angle of the point (`x`, `y`) from the positive x axis, in radians within [-pi, pi]. Within 2 ulps. The signs of zeros and infinities pick the quadrant as C99 states: `atan2(0.0, -1.0)` is pi and `atan2(-0.0, -1.0)` is -pi. NaN in either gives NaN.

## atan

`fn`, at line 586.

```vyrn
fn atan(x0: Float64) -> Float64
```

The angle whose tangent is `x`, within [-pi/2, pi/2]. Within 1 ulp.

## asin

`fn`, at line 634.

```vyrn
fn asin(x: Float64) -> Float64
```

The angle whose sine is `x`, within [-pi/2, pi/2]. Within 2 ulps. NaN outside [-1, 1].

## acos

`fn`, at line 640.

```vyrn
fn acos(x: Float64) -> Float64
```

The angle whose cosine is `x`, within [0, pi]. Within 2 ulps. NaN outside [-1, 1].

## expm1

`fn`, at line 645.

```vyrn
fn expm1(x: Float64) -> Float64
```

`exp(x) - 1`, which keeps its digits where `x` is near zero. Within 2 ulps.

## log1p

`fn`, at line 656.

```vyrn
fn log1p(x: Float64) -> Float64
```

`log(1 + x)`, which keeps its digits where `x` is near zero. Within 2 ulps.

## sinh

`fn`, at line 665.

```vyrn
fn sinh(x: Float64) -> Float64
```

The hyperbolic sine. Within 3 ulps.

## cosh

`fn`, at line 680.

```vyrn
fn cosh(x: Float64) -> Float64
```

The hyperbolic cosine. Within 2 ulps.

## tanh

`fn`, at line 687.

```vyrn
fn tanh(x: Float64) -> Float64
```

The hyperbolic tangent. Within 3 ulps.

## log2

`fn`, at line 709.

```vyrn
fn log2(x: Float64) -> Float64
```

The logarithm of `x` to base 2, exact at the powers of 2. Within 2 ulps. `log2` and `log10` give what `log` does at zero, below it, at infinity and at NaN.

## log10

`fn`, at line 718.

```vyrn
fn log10(x: Float64) -> Float64
```

The logarithm of `x` to base 10, exact at the powers of 10. Within 2 ulps.

## cbrt

`fn`, at line 729.

```vyrn
fn cbrt(x: Float64) -> Float64
```

The cube root of `x`, which may be negative. Within 1 ulp.

## hypot

`fn`, at line 744.

```vyrn
fn hypot(x: Float64, y: Float64) -> Float64
```

The length of the vector (`x`, `y`), `sqrt(x * x + y * y)` with no overflow on the way. Within 1 ulp. An infinity in either gives infinity, even beside a NaN.

---

From https://vyrn-lang.github.io/docs/std/math.html — generated by `site/export.vyrn` from the Vyrn repository.
