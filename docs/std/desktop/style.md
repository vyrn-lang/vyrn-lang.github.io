# std/desktop/style

Reads the part of CSS a desktop app draws, and gives each element of a view its style.

```vyrn
import { print } from "std/io"
import { Screen, Sheet, Style, elementOf } from "std/desktop/style"

fn main() -> Int64 {
    let mut sheet = Sheet.read([".card { padding: 0.5rem 1rem; color: #4f46e5 } .card:hover { opacity: 0.5 }"])
    let card = elementOf("div", [("class", "card")])
    let style = sheet.styleOf([card], Style.of(), Screen { wide: 800.0, high: 600.0, dark: false })
    print("\{style.padding[3].px} units at the left, opacity \{style.opacity}")
    return 0
}
```

A property, a value or a selector outside that part is never skipped in silence:
`sheet.refused` has a line for each. A value that comes through `var(..)` is read when an element
uses it, so its line is there after `styleOf`.

## Length

`type`, at line 24.

```vyrn
type Length = { export px: Float64, export part: Float64 }
```

A length: `px` units and `part` of the length it is measured against, 1 for `100%`.

## Length.within

`fn`, at line 28.

```vyrn
fn within(self, whole: Float64) -> Float64
```

The length in units, measured against `whole`.

## Shadow

`type`, at line 32.

```vyrn
type Shadow = {
    export x: Float64,
    export y: Float64,
    export blur: Float64,
    export grown: Float64,
    export color: Color,
}
```

A shadow: how far it is moved, how wide it fades, how much it is grown, and its color.

## Screen

`type`, at line 41.

```vyrn
type Screen = { export wide: Float64, export high: Float64, export dark: Bool }
```

What a view is shown on, for `@media`, `vw` and `vh`.

## Style

`type`, at line 45.

```vyrn
type Style = {
    export display: String,
    export direction: String,
    export wrap: Bool,
    export grow: Float64,
    export shrink: Float64,
    export basis: Option<Length>,
    export rowGap: Length,
    export columnGap: Length,
    export items: String,
    export own: String,
    export justify: String,
    export width: Option<Length>,
    export height: Option<Length>,
    export minWidth: Option<Length>,
    export minHeight: Option<Length>,
    export maxWidth: Option<Length>,
    export maxHeight: Option<Length>,
    export borderBox: Bool,
    export margin: Array<Option<Length>>,
    export padding: Array<Length>,
    export border: Array<Float64>,
    export borderColor: Color,
    export radius: Length,
    export position: String,
    export inset: Array<Option<Length>>,
    export overflow: String,
    export back: Color,
    export ink: Color,
    export opacity: Float64,
    export shadows: Array<Shadow>,
    export visible: Bool,
    export outline: Float64,
    export outlineColor: Color,
    export outlineOffset: Float64,
    export size: Float64,
    export weight: Int64,
    export family: String,
    export line: Float64,
    export align: String,
    export underline: Bool,
    export strike: Bool,
    export nowrap: Bool,
    export cursor: String,
    export touchable: Bool,
    export fit: String,
    variables: Map<String, String>,
}
```

The style of an element. The four sides are the top, the right, the bottom and the left. A
size of `None` is `auto`, and as a greatest size `none`.

## Style.of

`fn`, at line 100.

```vyrn
fn of() -> Style
```

The style an element starts from: a box with text of 16 units in black.

## Style.settle

`fn`, at line 152.

```vyrn
fn settle(modify self)
```

Drops what only the elements below need, once they have their styles.

## Style.below

`fn`, at line 155.

```vyrn
fn below(self) -> Style
```

What a child of an element of this style starts from.

## Styled

`type`, at line 177.

```vyrn
type Styled = {
    export tag: String,
    export classes: Array<String>,
    export attrs: Array<(String, String)>,
    export states: Array<String>,
}
```

An element as selectors see it. `states` are the pseudo-classes it has now, such as
`"hover"`.

## elementOf

`fn`, at line 185.

```vyrn
fn elementOf(tag: String, attrs: Array<(String, String)>) -> Styled
```

The element `tag` with `attrs`, whose `class` gives its classes.

## Sheet

`type`, at line 227.

```vyrn
type Sheet = { rules: Array<Rule>, export refused: Array<String> }
```

The rules of an app.

## Sheet.read

`fn`, at line 322.

```vyrn
fn read(chunks: Array<String>) -> Sheet
```

The rules of `chunks` in order, such as the `vyxCss()` of a components module.

## Sheet.refuse

`fn`, at line 331.

```vyrn
fn refuse(modify self, what: String)
```

Adds a line to `refused`, once.

## Sheet.block

`fn`, at line 338.

```vyrn
fn block(modify self, css: String, only: Array<String>)
```

The rules in `css`, which hold where every query of `only` does.

## Sheet.rule

`fn`, at line 373.

```vyrn
fn rule(modify self, head: String, body: String, only: Array<String>)
```

## Sheet.styleOf

`fn`, at line 426.

```vyrn
fn styleOf(modify self, path: Array<Styled>, around: Style, screen: Screen) -> Style
```

The style of the last element of `path`, which leads to it from the root. `around` is its
parent's. A declaration whose variables make no value of its property sets nothing, and
`refused` gains a line for it.

---

From https://vyrn-lang.github.io/docs/std/desktop/style.html — generated by `site/export.vyrn` from the Vyrn repository.
