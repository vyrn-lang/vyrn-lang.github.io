# std/desktop/layout

Places the elements of a view in a window: blocks, rows and columns of flexbox, and lines
of text, by the styles `std/desktop/style` gives them.

`std/desktop` shows what this module places. A length is in units (`std/graphics/window`).

## Weighted

`type`, at line 14.

```vyrn
type Weighted = { export family: String, export weight: Int64, export face: Face }
```

A font of an app: its family, how bold it is as `font-weight` counts, and its place in the canvas.

## Pointed

`type`, at line 17.

```vyrn
type Pointed = {
    export over: Option<Array<Int64>>,
    export focus: Option<Array<Int64>>,
    export pressed: Bool,
    export keys: Bool,
}
```

What the user points at and has chosen: child indexes from the root to an element.

## Box

`type`, at line 27.

```vyrn
type Box = {
    export tag: String,
    export style: Style,
    export attrs: Array<(String, String)>,
    export path: Array<Int64>,
    export kids: Array<Int64>,
    export text: String,
    export lines: Array<Line>,
    export face: Face,
    export area: Area,
    export content: Float64,
    export base: Float64,
    measured: Int64,
    /// How wide and high the picture in the box is by itself, or `None` if the box holds none.
    export picture: Option<(Float64, Float64)>,
    /// What a `select` offers.
    export choices: Array<Offered>,
    /// How wide a field is if its style does not say.
    own: Float64,
}
```

An element, a text or a row of them as it stands in the window. `path` are the child indexes
that lead to the element, or to the one a text is in. `content` is how high what it holds is, and in
a text how wide a space is. A padding in parts is measured by `base`, the width of the box around.

## Offered

`type`, at line 49.

```vyrn
type Offered = {
    export value: String,
    export label: String,
    export off: Bool,
    export chosen: Bool,
}
```

An `option` of a `select`. One that is `off` cannot be chosen.

## Shown

`type`, at line 57.

```vyrn
type Shown = { export box: Int64, export clip: Area, export opacity: Float64 }
```

A box in the order of drawing: what of the window it may color, and how much of it is seen.

## PlacedView

`type`, at line 60.

```vyrn
type PlacedView = {
    export boxes: Array<Box>,
    export order: Array<Shown>,
    export scrolled: Map<String, Float64>,
    spread: Array<Int64>,
    paragraphs: Array<Paragraph>,
    known: Map<String, Int64>,
    /// The width and height of each picture that an `img` may name.
    export pictures: Map<String, (Int64, Int64)>,
}
```

The boxes of a view. `scrolled` says how far each element is scrolled, by its path.

## pathName

`fn`, at line 72.

```vyrn
fn pathName(path: Array<Int64>) -> String
```

A path as one word, such as `0.2`.

## leadsTo

`fn`, at line 81.

```vyrn
fn leadsTo(path: Array<Int64>, leaf: Array<Int64>) -> Bool
```

Whether the element at `path` is at `leaf` or around it.

## attrsOf

`fn`, at line 94.

```vyrn
fn attrsOf(attrs: Array<Attr>) -> Array<(String, String)>
```

The attributes of an element as names and values.

## attrOf

`fn`, at line 109.

```vyrn
fn attrOf(attrs: Array<(String, String)>, name: String) -> Option<String>
```

The value of attribute `name`.

## unshown

`fn`, at line 138.

```vyrn
fn unshown(tag: String, attrs: Array<(String, String)>) -> Option<String>
```

What to say of an element that a window cannot show.

## PlacedView.of

`fn`, at line 220.

```vyrn
fn of() -> PlacedView
```

## PlacedView.show

`fn`, at line 234.

```vyrn
fn show(
        modify self,
        view: Html,
        sheet: modify Sheet,
        screen: Screen,
        at: Pointed,
        fonts: Array<Weighted>,
        page: Canvas
    )
```

Places `view` in a window of the size of `screen`. `sheet.refused` gains a line for each
thing in it that a window cannot show.

## PlacedView.gather

`fn`, at line 279.

```vyrn
fn gather(modify self, page: Canvas)
```

Gives each element whose words stand in the row around it the area of those words.

## PlacedView.build

`fn`, at line 311.

```vyrn
fn build(
        modify self,
        node: Html,
        sheet: modify Sheet,
        around: Style,
        path: modify Array<Styled>,
        place: modify Array<Int64>,
        index: Int64,
        count: Int64,
        screen: Screen,
        at: Pointed,
        fonts: Array<Weighted>,
        page: Canvas
    ) -> Int64
```

The box of `node`, or -1 if it shows nothing. `place` leads to it, and `path` to its parent.

## PlacedView.choice

`fn`, at line 481.

```vyrn
fn choice(modify self, b: Int64, node: Html, sheet: modify Sheet, face: Face, page: Canvas)
```

Adds what `node` in the `select` of box `b` offers.

## PlacedView.pictureOf

`fn`, at line 508.

```vyrn
fn pictureOf(self, attrs: Array<(String, String)>) -> Option<(Float64, Float64)>
```

The size of the picture that an `img` names. Its `width` and `height` count instead of
those of the file, and one of them gives the other.

## PlacedView.pictured

`fn`, at line 523.

```vyrn
fn pictured(self, i: Int64, wide: Float64, high: Float64) -> Float64
```

How wide box `i` is when its picture has the height the style asks for.

## PlacedView.worded

`fn`, at line 539.

```vyrn
fn worded(
        modify self,
        said: String,
        around: Style,
        face: Face,
        place: Array<Int64>,
        page: Canvas
    ) -> Int64
```

The box of a text in an element of `style`.

## PlacedView.blank

`fn`, at line 577.

```vyrn
fn blank(self, k: Int64) -> Bool
```

## PlacedView.grouped

`fn`, at line 583.

```vyrn
fn grouped(
        modify self,
        inside: Array<Int64>,
        style: Style,
        face: Face,
        place: Array<Int64>,
        page: Canvas
    ) -> Array<Int64>
```

`inside` with each run of texts and inline elements in a row of its own, as a block holds
them. In a flexbox each stands by itself, and white space between them is nothing.

## PlacedView.flowing

`fn`, at line 651.

```vyrn
fn flowing(modify self, k: Int64, out: modify Array<Int64>, page: Canvas)
```

Adds box `k` of a row to `out`: a text and plain inline elements word by word, so that a
line may end in them.

## PlacedView.flows

`fn`, at line 702.

```vyrn
fn flows(self, i: Int64) -> Array<Int64>
```

## PlacedView.natural

`fn`, at line 714.

```vyrn
fn natural(self, i: Int64, most: Bool) -> Float64
```

How wide box `i` is by what it holds: on one line if `most`, else with each line as
short as it goes.

## PlacedView.ends

`fn`, at line 764.

```vyrn
fn ends(self, i: Int64) -> Float64
```

How wide the spaces at the ends of a text are.

## PlacedView.fit

`fn`, at line 776.

```vyrn
fn fit(modify self, i: Int64, wide: Float64, high: Float64, whole: Float64, page: Canvas)
```

Gives box `i` the width `wide` and places what is in it. `high` is its height, or -1 if what
it holds says so. `whole` is the height a part is measured against, or -1.

## PlacedView.corner

`fn`, at line 858.

```vyrn
fn corner(self, i: Int64) -> (Float64, Float64)
```

Where the content of box `i` starts.

## PlacedView.across

`fn`, at line 867.

```vyrn
fn across(self, k: Int64, inner: Float64, stretch: Bool) -> Float64
```

The width of box `k` in a column `inner` wide: all of it if `stretch`.

## PlacedView.fills

`fn`, at line 892.

```vyrn
fn fills(self, k: Int64) -> Bool
```

Whether box `k` is as wide as the block around it when its style gives no width.

## PlacedView.aside

`fn`, at line 898.

```vyrn
fn aside(modify self, k: Int64, x: Float64, free: Float64, inner: Float64, how: String)
```

Moves box `k` to `x`, where margins of `auto` share the `free` units beside it.

## PlacedView.stack

`fn`, at line 919.

```vyrn
fn stack(modify self, i: Int64, inner: Float64, tall: Float64, page: Canvas) -> Float64
```

Places the boxes in `i` one below the other. The margins between two are one: the larger.

## PlacedView.column

`fn`, at line 944.

```vyrn
fn column(modify self, i: Int64, inner: Float64, tall: Float64, page: Canvas) -> Float64
```

## PlacedView.share

`fn`, at line 1023.

```vyrn
fn share(
        self,
        kids: Array<Int64>,
        lengths: modify Array<Float64>,
        least: Array<Float64>,
        room: Float64,
        a: Int64,
        b: Int64,
        whole: Float64
    )
```

Lets each of `kids` grow into `free` units of room, or shrink out of them.

## PlacedView.row

`fn`, at line 1113.

```vyrn
fn row(modify self, i: Int64, inner: Float64, tall: Float64, page: Canvas) -> Float64
```

## PlacedView.leans

`fn`, at line 1286.

```vyrn
fn leans(self, k: Int64, items: String) -> String
```

## PlacedView.baseline

`fn`, at line 1295.

```vyrn
fn baseline(self, i: Int64, page: Canvas) -> Float64
```

How far below its top the first line of box `i` stands.

## PlacedView.settle

`fn`, at line 1321.

```vyrn
fn settle(
        modify self,
        i: Int64,
        x: Float64,
        y: Float64,
        clip: Area,
        held: Area,
        opacity: Float64,
        page: Canvas
    )
```

Moves box `i` and all in it to their places in the window, and puts them in order. `held` is
the box that those with a place of their own in it are measured by.

## PlacedView.pinned

`fn`, at line 1395.

```vyrn
fn pinned(modify self, k: Int64, held: Area, page: Canvas)
```

Gives box `k` its place in `held` by its `inset`.

## PlacedView.hit

`fn`, at line 1436.

```vyrn
fn hit(self, x: Float64, y: Float64) -> Int64
```

The topmost box at a place, or -1.

## lineReach

`fn`, at line 1485.

```vyrn
fn lineReach(page: Canvas, face: Face, size: Float64) -> (Float64, Float64)
```

How far a line reaches above its baseline and below it, in whole units as in Chrome.

---

From https://vyrn-lang.github.io/docs/std/desktop/layout.html — generated by `site/export.vyrn` from the Vyrn repository.
