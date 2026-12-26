# std/time

Wall-clock time at the host boundary, the calendar, and dates as text.

`now()` and `monotonic()` are host effects, so generators and comptime code cannot call them; the parity harness fixes the clock with `VYRN_FIXED_TIME`. Everything else is pure. The calendar is the Gregorian one, before 1582 too, and it reads UTC: `std/zone` gives the clocks of a time zone. No locale.

## Instant

`type`, at line 13.

```vyrn
type Instant = Int64 where value >= -8640000000000000 && value <= 8640000000000000
```

Milliseconds since the Unix epoch, UTC, negative before 1970: a hundred million days either way, as in JavaScript. A distinct type, so a timestamp does not mix with a plain count.

## Civil

`type`, at line 16.

```vyrn
type Civil = { export year: Int64, export month: Int64, export day: Int64 }
```

A calendar date.

## DateTime

`type`, at line 19.

```vyrn
type DateTime = {
    export date: Civil,
    export hour: Int64,
    export minute: Int64,
    export second: Int64,
    export millis: Int64,
}
```

A date and a time of day, with no time zone: what a wall clock shows.

## now

`fn`, at line 35.

```vyrn
fn now() -> Instant
```

The current wall-clock instant.

## monotonic

`fn`, at line 41.

```vyrn
fn monotonic() -> Int64
```

Monotonic nanoseconds, for durations: `now()` jumps when the wall clock is set.

## toMillis

`fn`, at line 45.

```vyrn
fn toMillis(i: Instant) -> Int64
```

## fromMillis

`fn`, at line 50.

```vyrn
fn fromMillis(n: Int64) -> Instant
```

An instant from epoch milliseconds; traps outside the range of `Instant`.

## civilOfDay

`fn`, at line 56.

```vyrn
fn civilOfDay(n: Int64) -> Civil
```

The date `n` days after 1970-01-01, or before it where `n` is negative, by Howard Hinnant's `civil_from_days`.

## dayNumber

`fn`, at line 72.

```vyrn
fn dayNumber(c: Civil) -> Int64
```

The days from 1970-01-01 to `c`, the inverse of `civilOfDay`. The difference of two dates' numbers is the days between them.

## weekday

`fn`, at line 82.

```vyrn
fn weekday(c: Civil) -> Int64
```

The day of the week of `c`, 0 for Sunday to 6 for Saturday.

## isLeapYear

`fn`, at line 86.

```vyrn
fn isLeapYear(year: Int64) -> Bool
```

## daysInMonth

`fn`, at line 91.

```vyrn
fn daysInMonth(year: Int64, month: Int64) -> Int64
```

The number of days in a month (1..12) of a year.

## addDays

`fn`, at line 99.

```vyrn
fn addDays(c: Civil, n: Int64) -> Civil
```

The date `n` days after `c`, or before it where `n` is negative.

## addMonths

`fn`, at line 105.

```vyrn
fn addMonths(c: Civil, n: Int64) -> Civil
```

The date `n` months after `c`, or before it where `n` is negative. A day the month does not have is its last: a month after January 31 is February 28.

## dateTime

`fn`, at line 114.

```vyrn
fn dateTime(i: Instant) -> DateTime
```

The UTC date and time of an instant.

## instantOf

`fn`, at line 128.

```vyrn
fn instantOf(t: DateTime) -> Instant
```

The instant at which a UTC clock shows `t`, the inverse of `dateTime`. A field past its range carries into the next: hour 24 is the next day's 0.

## civil

`fn`, at line 139.

```vyrn
fn civil(i: Instant) -> Civil
```

The UTC calendar date (year/month/day) of an instant.

## year

`fn`, at line 144.

```vyrn
fn year(i: Instant) -> Int64
```

The UTC year of an instant.

## month

`fn`, at line 149.

```vyrn
fn month(i: Instant) -> Int64
```

The UTC month of an instant (1..12).

## day

`fn`, at line 154.

```vyrn
fn day(i: Instant) -> Int64
```

The UTC day-of-month of an instant (1..31).

## hour

`fn`, at line 159.

```vyrn
fn hour(i: Instant) -> Int64
```

The UTC hour of an instant (0..23).

## minute

`fn`, at line 164.

```vyrn
fn minute(i: Instant) -> Int64
```

The UTC minute of an instant (0..59).

## second

`fn`, at line 169.

```vyrn
fn second(i: Instant) -> Int64
```

The UTC second of an instant (0..59).

## formatDate

`fn`, at line 191.

```vyrn
fn formatDate(c: Civil) -> String
```

`YYYY-MM-DD`.

## formatDateTime

`fn`, at line 196.

```vyrn
fn formatDateTime(t: DateTime) -> String
```

`YYYY-MM-DDTHH:MM:SS`, with `.mmm` where the milliseconds are not zero.

## format

`fn`, at line 202.

```vyrn
fn format(i: Instant) -> String
```

UTC timestamp `YYYY-MM-DD HH:MM:SS`.

## formatIso

`fn`, at line 209.

```vyrn
fn formatIso(i: Instant) -> String
```

The ISO-8601 UTC timestamp `parseIso` reads back: `YYYY-MM-DDTHH:MM:SSZ`, with `.mmm` before the `Z` where the milliseconds are not zero.

## formatHttp

`fn`, at line 219.

```vyrn
fn formatHttp(i: Instant) -> String
```

The date of an HTTP header, as RFC 9110 writes it: `Thu, 01 Jan 1970 00:00:00 GMT`.

## parseDate

`fn`, at line 338.

```vyrn
fn parseDate(s: String) -> Option<Civil>
```

The date `YYYY-MM-DD` that `s` writes; `None` for any other text and for a date the calendar does not have.

## parseDateTime

`fn`, at line 347.

```vyrn
fn parseDateTime(s: String) -> Option<DateTime>
```

The wall-clock time `YYYY-MM-DDTHH:MM` that `s` writes, with `:SS` and `.mmm` where it has them, and no zone: what `<input type="datetime-local">` sends. A `Zone` of `std/zone` gives its instant.

## parseIso

`fn`, at line 361.

```vyrn
fn parseIso(s: String) -> Option<Instant>
```

The instant that an ISO-8601 or RFC 3339 timestamp names: `2024-02-29T12:30:00Z`, `2024-02-29 12:30:00.250+02:00`, or a date alone, which is its UTC midnight. A time with no `Z` or offset names no instant, so it is `None`: `parseDateTime` reads it.

## parseHttp

`fn`, at line 380.

```vyrn
fn parseHttp(s: String) -> Option<Instant>
```

The instant that the date of an HTTP or mail header names: `Thu, 01 Jan 1970 00:00:00 GMT`, the weekday optional and not compared, or an offset such as `+0200` for `GMT`. The two date forms RFC 9110 calls obsolete are `None`.

---

From https://vyrn-lang.github.io/docs/std/time.html — generated by `site/export.vyrn` from the Vyrn repository.
