# std/uikit

What the components in `std/uikit` share, and the folder itself.

A component of the folder reads the theme `std/uikit/ui.json` through `std/theme`. A field takes its label as a prop with no default, so a field without a name does not compile, and its `name` is its id, which the ids of its hint and its error follow.

```vyrn
import { componentsWith } from "std/vyx"
import { signup } from componentsWith("./components", "std/uikit")

```

## FieldKind

`type`, at line 16.

```vyrn
type FieldKind = String where value =~ "text|email|password|search|tel|url"
```

The kinds of `<input>` that take typed text.

## TimeText

`type`, at line 19.

```vyrn
type TimeText = String where value =~ "|([01][0-9]|2[0-3]):[0-5][0-9]"
```

A time of day as `HH:MM`, or "" for none.

## ColorText

`type`, at line 22.

```vyrn
type ColorText = String where value =~ "#[0-9a-fA-F]{6}"
```

A colour as `#` and six hexadecimal digits, the form `<input type="color">` takes.

## GroupLook

`type`, at line 25.

```vyrn
type GroupLook = String where value =~ "list|row|segments"
```

How the answers of a `<Group>` stand.

## Corner

`type`, at line 28.

```vyrn
type Corner = String where value =~ "(top|bottom)-(start|end)"
```

The corner of the window where `<Toasts>` stands.

## Side

`type`, at line 31.

```vyrn
type Side = String where value =~ "start|end|top|bottom"
```

The edge of the window a `<Drawer>` stands at.

## ButtonCommand

`type`, at line 35.

```vyrn
type ButtonCommand = String where value =~ "|show-modal|close|request-close|show-popover|hide-popover|toggle-popover|--[a-z0-9-]+"
```

What a `<Button>` tells the element its `target` names, "" for nothing: a command the browser runs, or `--name` for a script's own.

## PinLength

`type`, at line 38.

```vyrn
type PinLength = Int64 where value >= 4 && value <= 8
```

How many characters a `<PinInput>` takes.

## pinPattern

`fn`, at line 41.

```vyrn
fn pinPattern(length: PinLength, letters: Bool) -> String
```

The `pattern` of a code of `length` digits, or of digits and Latin letters.

## pinKeys

`fn`, at line 47.

```vyrn
fn pinKeys(letters: Bool) -> String
```

The keyboard a phone shows for a code.

## ratingChoices

`fn`, at line 52.

```vyrn
fn ratingChoices(labels: Array<String>) -> Array<Choice>
```

`labels` as the answers of a `<Rating>`, whose values count from 1.

## hintId

`fn`, at line 61.

```vyrn
fn hintId(name: String) -> String
```

The id of the hint of the field `name`.

## errorId

`fn`, at line 66.

```vyrn
fn errorId(name: String) -> String
```

The id of the error of the field `name`.

## listId

`fn`, at line 71.

```vyrn
fn listId(name: String) -> String
```

The id of the texts a `<Combobox>` named `name` offers.

## noted

`fn`, at line 77.

```vyrn
fn noted(name: String, hint: String, error: String) -> Option<String>
```

The value of `aria-describedby` on the field `name`: its error, then its hint, each where it has text.

## invalid

`fn`, at line 89.

```vyrn
fn invalid(error: String) -> Option<String>
```

The value of `aria-invalid` on a field whose error is `error`.

## switchRole

`fn`, at line 94.

```vyrn
fn switchRole(on: Bool) -> Option<String>
```

The role of a checkbox shown as a switch when `on`.

## TableRow

`type`, at line 100.

```vyrn
type TableRow = { export id: String, export cells: Array<String> }
```

One row of a `<Table>`: its `id` in the table, and a text per column, the first of which names the row.

## Cell

`type`, at line 103.

```vyrn
type Cell = { export at: Int64, export text: String }
```

A cell after a row's first, `at` its column.

## headOf

`fn`, at line 106.

```vyrn
fn headOf(row: TableRow) -> String
```

The text that names `row`.

## cellsOf

`fn`, at line 111.

```vyrn
fn cellsOf(row: TableRow) -> Array<Cell>
```

The cells of `row` after its first.

## countTo

`fn`, at line 124.

```vyrn
fn countTo(n: Int64) -> Array<Int64>
```

`0` to `n - 1`, one per line of a `<Skeleton>`.

## reached

`fn`, at line 136.

```vyrn
fn reached(value: Option<Int64>, max: Int64) -> Option<Int64>
```

The `value` of a `<progress>` held to `0` through `max`, or none while how much is left is unknown.

## PagePlace

`type`, at line 145.

```vyrn
type PagePlace = { export at: Int64, export gap: Bool }
```

One place in a `<Pagination>`: the page `at`, or a `gap` that stands for the pages from `at` to the next place.

## pagesAround

`fn`, at line 150.

```vyrn
fn pagesAround(page: Int64, count: Int64) -> Array<PagePlace>
```

The places a reader on `page` of `count` is shown: the first page, the last, `page` with one on each side, and a gap over two pages or more. A page left out alone is shown in place of its gap.

## StepState

`type`, at line 168.

```vyrn
type StepState = String where value =~ "done|current|ahead"
```

Where a step stands against the one being done.

## StepRow

`type`, at line 171.

```vyrn
type StepRow = { export at: Int64, export label: String, export state: StepState }
```

One step of a `<Steps>`, `at` its place in the list.

## stepsOf

`fn`, at line 174.

```vyrn
fn stepsOf(labels: Array<String>, current: Int64) -> Array<StepRow>
```

`labels` as steps, of which `current` is being done, counted from 0.

## currentStep

`fn`, at line 186.

```vyrn
fn currentStep(step: StepRow) -> Option<String>
```

The value of `aria-current` on `step`.

## Moment

`type`, at line 191.

```vyrn
type Moment = {
    export id: String,
    export date: String,
    export shown: String,
    export title: String,
    export body: String,
}
```

One entry of a `<Timeline>`: `date` as `datetime` reads it, and as it is `shown`.

## initials

`fn`, at line 212.

```vyrn
fn initials(name: String) -> String
```

The first letters of the first and the last word of `name`, in capitals.

---

From https://vyrn-lang.github.io/docs/std/uikit.html — generated by `site/export.vyrn` from the Vyrn repository.
