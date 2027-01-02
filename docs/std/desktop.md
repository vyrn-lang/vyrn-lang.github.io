# std/desktop

Shows a `.vyx` component in a window of its own. Vyrn draws it, without a browser.

```vyrn
import { app, readFonts } from "std/desktop"
import { el, text } from "std/html"

fn main() -> Int64 {
    let css = ["p { padding: 20px; color: navy }"]
    return await app("Hello", () -> el("p", [], [text("Hello from Vyrn")]), css, readFonts(["fonts/Inter.otf"]))
}
```

The view of a `.vyx` file goes in the same place: `components` of `std/vyx` makes a function of
each file in a directory, and `vyxCss` of their styles.

State, events, slots and `v-for` work as on a web page. Of CSS there is what `std/desktop/style`
reads. Pictures are PNG files, and `src` is a path from the folder the app runs in. Tables and
`v-html` are not there yet. `app` names whatever it cannot show on the standard error, and if
that is in the first view, it opens no window. An [`AppPage`](#e-AppPage) is the same app without a window, so a test clicks and types in it and
compares its pixels.

## AppFont

`type`, at line 46.

```vyrn
type AppFont = { export family: String, export weight: Int64, export font: Font }
```

A font of an app: the name `font-family` finds it by, and how bold it is.

## readFonts

`fn`, at line 50.

```vyrn
fn readFonts(paths: Array<String>) -> Array<AppFont>
```

The fonts in the files `paths`, each of weight 400. A file that is not there or is no font is
left out and named on the standard error.

## AppPage

`type`, at line 117.

```vyrn
type AppPage = {
    sheet: Sheet,
    canvas: Canvas,
    fonts: Array<Weighted>,
    layout: PlacedView,
    screen: Screen,
    scale: Float64,
    over: Option<Array<Int64>>,
    focus: Option<Array<Int64>>,
    held: Option<Array<Int64>>,
    keys: Bool,
    x: Float64,
    y: Float64,
    edit: Edit,
    written: Map<String, String>,
    pictures: Map<String, Png>,
    sized: Map<String, Png>,
    menu: Option<Menu>,
    /// What a copy took last and a paste writes. [`app`] keeps it equal to the system's.
    export clipboard: String,
}
```

An app without a window: a view, where its elements stand, and what the user did to them.

## AppPage.of

`fn`, at line 267.

```vyrn
fn of(css: Array<String>, fonts: Array<AppFont> where value.length > 0) -> AppPage
```

A page with the rules of `css` and the fonts to write with, of which there is one at least.

## AppPage.refused

`fn`, at line 305.

```vyrn
fn refused(self) -> Array<String>
```

What a window cannot show, a line for each: the CSS that `std/desktop/style` does not read, and
after `show` the elements of the view too.

## AppPage.name

`fn`, at line 309.

```vyrn
fn name(self, title: String, from: Int64) -> Int64
```

Prints what the app `title` cannot show, from line `from` of it on, and answers how many
lines there are.

## AppPage.picture

`fn`, at line 318.

```vyrn
fn picture(modify self, name: String, picture: consume Png)
```

Gives the page the picture that `src="\{name}"` of an `img` shows. [`app`](#e-app) reads it from the
file of that name.

## AppPage.missing

`fn`, at line 325.

```vyrn
fn missing(self) -> Array<String>
```

The pictures that the view names and the page does not have.

## AppPage.resize

`fn`, at line 339.

```vyrn
fn resize(modify self, wide: Float64, high: Float64, scale: Float64 = 1.0, dark: Bool = false)
```

Gives the page the size of a window, in units of `scale` pixels, and says whether it is dark.

## AppPage.show

`fn`, at line 345.

```vyrn
fn show(modify self, view: consume Html)
```

Places `view`. Call it with a new view after each thing the user did.

## AppPage.place

`fn`, at line 385.

```vyrn
fn place(modify self, view: Html)
```

## AppPage.under

`fn`, at line 396.

```vyrn
fn under(self) -> Option<Array<Int64>>
```

The element under the pointer.

## AppPage.boxAt

`fn`, at line 402.

```vyrn
fn boxAt(self, path: Array<Int64>) -> Int64
```

The element at `path`, or -1.

## AppPage.attribute

`fn`, at line 411.

```vyrn
fn attribute(self, b: Int64, name: String) -> Option<String>
```

## AppPage.kindOf

`fn`, at line 415.

```vyrn
fn kindOf(self, b: Int64) -> String
```

## AppPage.writes

`fn`, at line 418.

```vyrn
fn writes(self, b: Int64) -> Bool
```

Whether box `b` is a field to write in.

## AppPage.tall

`fn`, at line 425.

```vyrn
fn tall(self, b: Int64) -> Bool
```

Whether box `b` is a field with several lines.

## AppPage.chosen

`fn`, at line 429.

```vyrn
fn chosen(self, b: Int64) -> Int64
```

The option of the `select` in box `b` that is chosen: the view's, or the user's if the view
says nothing of it. It is -1 if there is none to choose.

## AppPage.valueOf

`fn`, at line 451.

```vyrn
fn valueOf(self, b: Int64) -> String
```

The value of a field: the view's, or what was written in one the view says nothing of.

## AppPage.enabled

`fn`, at line 459.

```vyrn
fn enabled(self, b: Int64) -> Bool
```

## AppPage.takesFocus

`fn`, at line 461.

```vyrn
fn takesFocus(self, b: Int64) -> Bool
```

## AppPage.around

`fn`, at line 474.

```vyrn
fn around(self, path: Array<Int64>, is: fn(AppPage, Int64) -> Bool) -> Int64
```

The element at or around `path` that `is` holds for, or -1.

## AppPage.focusOn

`fn`, at line 490.

```vyrn
fn focusOn(modify self, path: Option<Array<Int64>>, keys: Bool)
```

Gives the focus to `path`, or takes it from every element.

## AppPage.move

`fn`, at line 523.

```vyrn
fn move(modify self, x: Float64, y: Float64) -> Bool
```

The pointer moved to a place in the window. It is true if that changed how the page looks.

## AppPage.shape

`fn`, at line 553.

```vyrn
fn shape(self) -> String
```

The shape of the pointer where it is, by its name in CSS.

## AppPage.press

`fn`, at line 567.

```vyrn
fn press(modify self, x: Float64, y: Float64)
```

The main button of the pointer went down.

## AppPage.pointed

`fn`, at line 594.

```vyrn
fn pointed(self) -> Array<(String, String)>
```

## AppPage.release

`fn`, at line 603.

```vyrn
fn release(modify self, x: Float64, y: Float64)
```

The main button went up. Over what it went down on, that is a click.

## AppPage.click

`fn`, at line 631.

```vyrn
fn click(modify self, x: Float64, y: Float64)
```

A press and a release at one place.

## AppPage.activate

`fn`, at line 637.

```vyrn
fn activate(modify self, path: Array<Int64>, more: Array<(String, String)>)
```

Clicks the element at `path`, then does what its kind does by itself.

## AppPage.submit

`fn`, at line 690.

```vyrn
fn submit(modify self, path: Array<Int64>)
```

Sends the form around `path`, if there is one.

## AppPage.scroll

`fn`, at line 725.

```vyrn
fn scroll(modify self, down: Float64) -> Bool
```

The wheel turned by `down` units over the pointer. It is true if something scrolled.

## AppPage.write

`fn`, at line 753.

```vyrn
fn write(modify self, said: String)
```

Writes `said` where the caret is, over what is selected.

## AppPage.compose

`fn`, at line 785.

```vyrn
fn compose(modify self, said: String)
```

An input method shows `said` at the caret, not yet written.

## AppPage.tab

`fn`, at line 788.

```vyrn
fn tab(modify self, by: Int64)
```

The next element that takes the focus, in the order of the view.

## AppPage.key

`fn`, at line 812.

```vyrn
fn key(
        modify self,
        key: String,
        code: String = "",
        with: Modifiers = Modifiers { shift: false, control: false, alt: false, system: false },
        again: Bool = false
    )
```

A key went down. Text it writes comes by `write`.

## AppPage.selected

`fn`, at line 986.

```vyrn
fn selected(self) -> String
```

## AppPage.shown

`fn`, at line 995.

```vyrn
fn shown(self, b: Int64, value: String) -> String
```

`value` as the field `b` shows it.

## AppPage.inside

`fn`, at line 1009.

```vyrn
fn inside(self, b: Int64) -> Area
```

The inside of field `b`.

## AppPage.rows

`fn`, at line 1035.

```vyrn
fn rows(self, b: Int64, text: String) -> Array<Line>
```

The lines of `text` in field `b`. A field of one line has one, as long as it is.

## AppPage.lineEnds

`fn`, at line 1045.

```vyrn
fn lineEnds(self, b: Int64, text: String, at: Int64) -> (Int64, Int64)
```

The first and the last place of the caret in the line of `text` that `at` is in.

## AppPage.spanned

`fn`, at line 1055.

```vyrn
fn spanned(self, b: Int64, text: String, from: Int64, to: Int64) -> Float64
```

How wide the text from `from` to `to` is in field `b`.

## AppPage.caretPlace

`fn`, at line 1064.

```vyrn
fn caretPlace(self, b: Int64) -> (Float64, Float64)
```

Where the caret stands from the start of the text of field `b`, and how far down its line is.

## AppPage.hidden

`fn`, at line 1074.

```vyrn
fn hidden(self, b: Int64) -> Float64
```

How much of what box `b` holds is above or below it, for the wheel.

## AppPage.follow

`fn`, at line 1089.

```vyrn
fn follow(modify self, b: Int64)
```

Scrolls a field with several lines so that the caret is seen.

## AppPage.slid

`fn`, at line 1104.

```vyrn
fn slid(self, b: Int64) -> (Float64, Float64)
```

How far the text of field `b` is moved to the left and up.

## AppPage.caretAt

`fn`, at line 1113.

```vyrn
fn caretAt(self, b: Int64, x: Float64, y: Float64) -> Int64
```

The place in the text of field `b` that is nearest to a place in the window.

## AppPage.nearest

`fn`, at line 1120.

```vyrn
fn nearest(self, b: Int64, x: Float64, y: Float64) -> Int64
```

The place nearest to `x` in the line that is `y` below the top of the text of field `b`.

## AppPage.unfold

`fn`, at line 1147.

```vyrn
fn unfold(modify self, b: Int64)
```

Opens the list of the `select` in box `b`.

## AppPage.choicesOf

`fn`, at line 1164.

```vyrn
fn choicesOf(self, menu: Menu) -> Int64
```

## AppPage.choiceHigh

`fn`, at line 1170.

```vyrn
fn choiceHigh(self, b: Int64) -> Float64
```

How high an option in the list of box `b` is.

## AppPage.menuArea

`fn`, at line 1176.

```vyrn
fn menuArea(self, menu: Menu) -> (Area, Int64)
```

Where an open list stands, and how many options it shows: below its field, or above it if
there is more room.

## AppPage.inMenu

`fn`, at line 1206.

```vyrn
fn inMenu(self, x: Float64, y: Float64) -> Bool
```

## AppPage.choiceAt

`fn`, at line 1213.

```vyrn
fn choiceAt(self, x: Float64, y: Float64) -> Int64
```

The option of the open list at a place, or -1. One that is off is no answer.

## AppPage.beside

`fn`, at line 1226.

```vyrn
fn beside(self, b: Int64, at: Int64, by: Int64) -> Int64
```

The next option from `at` on that can be chosen, or `at` if there is none.

## AppPage.choose

`fn`, at line 1238.

```vyrn
fn choose(modify self, i: Int64)
```

Chooses option `i` of the open list and closes it.

## AppPage.pick

`fn`, at line 1245.

```vyrn
fn pick(modify self, b: Int64, i: Int64)
```

Gives the `select` in box `b` the value of option `i`.

## AppPage.seek

`fn`, at line 1261.

```vyrn
fn seek(modify self, b: Int64, said: String)
```

Goes to the next option of box `b` whose label starts with `said`.

## AppPage.point

`fn`, at line 1286.

```vyrn
fn point(modify self, i: Int64)
```

Marks option `i` of the open list and scrolls to it.

## AppPage.menuKey

`fn`, at line 1300.

```vyrn
fn menuKey(modify self, key: String) -> Bool
```

What `key` does to the open list. It is false if the key goes on to the page.

## AppPage.choices

`fn`, at line 1338.

```vyrn
fn choices(self) -> Array<(String, Area)>
```

The options that an open list shows, and where each stands.

## AppPage.paint

`fn`, at line 1362.

```vyrn
fn paint<D: Kernels>(modify self, dev: D) -> Array<UInt32>
```

The pixels of the page, each `0xRRGGBB`, in rows of `wide`.

## AppPage.wide

`fn`, at line 1381.

```vyrn
fn wide(self) -> Int64
```

How many pixels a row of `paint` has.

## AppPage.draw

`fn`, at line 1383.

```vyrn
fn draw(modify self, b: Int64, clip: Area, opacity: Float64)
```

## AppPage.drawPicture

`fn`, at line 1509.

```vyrn
fn drawPicture(modify self, b: Int64, corner: Float64, opacity: Float64)
```

Draws the picture of box `b` inside its border and its padding, as `object-fit` says.

## AppPage.drawField

`fn`, at line 1574.

```vyrn
fn drawField(modify self, b: Int64, opacity: Float64)
```

## AppPage.drawChosen

`fn`, at line 1675.

```vyrn
fn drawChosen(modify self, b: Int64, opacity: Float64)
```

Draws the chosen option of a `select` and the mark beside it.

## AppPage.drawMenu

`fn`, at line 1706.

```vyrn
fn drawMenu(modify self)
```

Draws the open list over the page.

## AppPage.caret

`fn`, at line 1761.

```vyrn
fn caret(self) -> Option<Area>
```

Where the caret is, for an input method, or `None` if no field has the focus.

## AppPage.areas

`fn`, at line 1779.

```vyrn
fn areas(self) -> Array<(String, Area)>
```

Where each element stands, by its path from the root, such as `0.2`.

## AppPage.words

`fn`, at line 1790.

```vyrn
fn words(self) -> String
```

The text the page shows, in order, with a space between two pieces of it.

## AppPage.find

`fn`, at line 1802.

```vyrn
fn find(self, name: String) -> Option<Area>
```

Where the first element with `name` as its `id` or one of its classes stands.

## app

`fn`, at line 1843.

```vyrn
fn app(
    title: String,
    view: fn() -> Html,
    css: Array<String>,
    fonts: Array<AppFont>,
    wide: Int64 = 800,
    high: Int64 = 600,
) -> Int64
```

Opens a window titled `title` and shows `view` in it until the user closes it, anew after each
event. The program's exit code is what it answers: 0, or 1 after a line on what is wrong. What
a later view has that a window cannot show is named too, and the app goes on.

---

From https://vyrn-lang.github.io/docs/std/desktop.html — generated by `site/export.vyrn` from the Vyrn repository.
