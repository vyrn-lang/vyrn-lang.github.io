# std/graphics/window

Windows of the desktop, and what a person does in them.

```vyrn
import { print } from "std/io"
import { Area, Canvas, Color } from "std/graphics/draw"
import { Cpu } from "std/gpu/kernels"
import { Closed, PointerDown, Window, windowEvents } from "std/graphics/window"

fn main() -> Int64 {
    let Ok(window) = Window.open("Hello", 320, 200) else {
        print("no window")
        return 1
    }
    let mut page = Canvas.of()
    let mut on = false
    let mut open = true
    while open {
        for event in windowEvents() {
            if let Closed = event.what { open = false }
            if let PointerDown(_, _, _) = event.what { on = !on }
        }
        let (wide, high) = window.size()
        page.begin(wide, high, window.scale(), Color.of(0xf3f4f8))
        let ink = Color.of(if on { 0x4f46e5 } else { 0xdfe2ea })
        page.fill(Area { x: 20.0, y: 20.0, wide: 80.0, high: 40.0 }, ink, 20.0)
        window.show(page.paint(Cpu.threads()), page.wide)
    }
    return 0
}
```

A window shows an array of pixels, which `std/graphics/draw` makes of boxes and text. Each other length
and place is in units, the same size to the eye on every screen, and `window.scale()` is how
many pixels a unit takes.

The windows are SDL's, version 3.4 or later, which a program finds beside itself or among the
system's libraries when it opens its first window. A native program and `vyrn run` open
windows, a page and a wasm module do not.

## NoWindowLibrary

`type`, at line 94.

```vyrn
type NoWindowLibrary = {}
```

The machine has no SDL 3.

## NoScreen

`type`, at line 97.

```vyrn
type NoScreen = { export why: String }
```

The machine has no screen the program may use, and why.

## WindowRefused

`type`, at line 100.

```vyrn
type WindowRefused = { export why: String }
```

The system refused the window, and why.

## WindowError

`type`, at line 102.

```vyrn
type WindowError = NoWindowLibrary | NoScreen | WindowRefused
```

## Window

`type`, at line 115.

```vyrn
type Window = { at: Int64 }
```

A window. Its release closes it.

## Closed

`type`, at line 125.

```vyrn
type Closed = {}
```

The user asks to close the window, or to end the program. The window stays until the program
releases it.

## Resized

`type`, at line 128.

```vyrn
type Resized = { export wide: Float64, export high: Float64, export scale: Float64 }
```

The window has a new size or scale, or its first.

## Focused

`type`, at line 131.

```vyrn
type Focused = { export on: Bool }
```

The window's keys go to this program from now on, or no longer.

## Themed

`type`, at line 134.

```vyrn
type Themed = { export dark: Bool }
```

The user turned the system dark or light.

## Modifiers

`type`, at line 137.

```vyrn
type Modifiers = {
    export shift: Bool,
    export control: Bool,
    export alt: Bool,
    export system: Bool,
}
```

The keys that change what others do. `system` is the Windows key, or Command on a Mac.

## KeyPlace

`type`, at line 146.

```vyrn
type KeyPlace = String
    where value =~ "Key[A-Z]|Digit[0-9]|F([1-9]|1[0-9]|2[0-4])|Arrow(Left|Right|Up|Down)|(Control|Shift|Alt|Meta)(Left|Right)|Enter|Escape|Backspace|Tab|Space|Minus|Equal|Bracket(Left|Right)|Backslash|Semicolon|Quote|Backquote|Comma|Period|Slash|CapsLock|PrintScreen|ScrollLock|Pause|Insert|Home|PageUp|Delete|End|PageDown|NumLock|Numpad([0-9]|Divide|Multiply|Subtract|Add|Enter|Decimal|Equal)|IntlBackslash|ContextMenu|Power|Unidentified"
```

The place of a key, by what a US keyboard has there. These are the names of `KeyboardEvent.code`,
and `"Unidentified"` is any other key. A comparison with a name that is not here does not compile.

## KeyDown

`type`, at line 151.

```vyrn
type KeyDown = {
    export key: String,
    export code: KeyPlace,
    export with: Modifiers,
    export again: Bool,
}
```

A key went down. `key` is what it means to this user, `"a"`, `"?"` or `"ArrowLeft"`, and `code` is
its place. `again` is true for a key that is held.

## KeyUp

`type`, at line 159.

```vyrn
type KeyUp = { export key: String, export code: KeyPlace, export with: Modifiers }
```

A key went up.

## Typed

`type`, at line 162.

```vyrn
type Typed = { export text: String }
```

The user wrote `text`, by keys or an input method.

## Composing

`type`, at line 166.

```vyrn
type Composing = { export text: String }
```

An input method composes `text`, which is not written yet: the program shows it where the
caret is. An empty one ends it.

## Mouse

`type`, at line 168.

```vyrn
type Mouse = {}
```

## Finger

`type`, at line 169.

```vyrn
type Finger = {}
```

## Pen

`type`, at line 170.

```vyrn
type Pen = {}
```

## PointerKind

`type`, at line 173.

```vyrn
type PointerKind = Mouse | Finger | Pen
```

What points at the window.

## Pointer

`type`, at line 177.

```vyrn
type Pointer = {
    export kind: PointerKind,
    export id: Int64,
    export x: Float64,
    export y: Float64,
    export pressure: Float64,
}
```

A mouse, a finger or a pen at a place. Each finger has an `id` of its own while it is down.
`pressure` is 0 to 1, and 0.5 for a pressed button.

## PointerMoved

`type`, at line 185.

```vyrn
type PointerMoved = { export pointer: Pointer }
```

## PointerDown

`type`, at line 189.

```vyrn
type PointerDown = { export pointer: Pointer, export button: Int64, export clicks: Int64 }
```

`button` is 1 for the left one, 2 for the middle and 3 for the right. `clicks` is 2 for the
second press of a double click.

## PointerUp

`type`, at line 191.

```vyrn
type PointerUp = { export pointer: Pointer, export button: Int64, export clicks: Int64 }
```

## PointerLeft

`type`, at line 194.

```vyrn
type PointerLeft = { export pointer: Pointer }
```

The pointer left the window, or the system took the touch away.

## Scrolled

`type`, at line 197.

```vyrn
type Scrolled = {
    export x: Float64,
    export y: Float64,
    export right: Float64,
    export down: Float64,
}
```

The user scrolled at a place by lines to the right and down. A touchpad gives parts of a line.

## FileDropped

`type`, at line 205.

```vyrn
type FileDropped = { export path: String, export x: Float64, export y: Float64 }
```

The user dropped the file of `path` on the window. A folder is one too.

## TextDropped

`type`, at line 207.

```vyrn
type TextDropped = { export text: String, export x: Float64, export y: Float64 }
```

## PadAdded

`type`, at line 210.

```vyrn
type PadAdded = { export pad: Int64, export name: String }
```

A gamepad was connected. `pad` is its number in every event of it.

## PadRemoved

`type`, at line 212.

```vyrn
type PadRemoved = { export pad: Int64 }
```

## PadButton

`type`, at line 216.

```vyrn
type PadButton = String
    where value =~ "south|east|west|north|back|guide|start|(left|right)-(stick|shoulder)|up|down|left|right|share|(left|right)-paddle-[12]|touchpad|other"
```

A button of a gamepad, by its place on a pad of any maker. The four on the right are `"south"`,
`"east"`, `"west"` and `"north"`, which are A, B, X and Y of an Xbox pad.

## PadAxis

`type`, at line 220.

```vyrn
type PadAxis = String where value =~ "(left|right)-[xy]|(left|right)-trigger|other"
```

A direction of a stick, or a trigger.

## PadPressed

`type`, at line 223.

```vyrn
type PadPressed = { export pad: Int64, export button: PadButton, export down: Bool }
```

A button went down or up.

## PadMoved

`type`, at line 227.

```vyrn
type PadMoved = { export pad: Int64, export axis: PadAxis, export to: Float64 }
```

A stick or a trigger moved. `to` is -1 for left and up and 1 for right and down, and 0 to 1 for a
trigger.

## PadTouched

`type`, at line 230.

```vyrn
type PadTouched = {
    export pad: Int64,
    export finger: Int64,
    export down: Bool,
    export x: Float64,
    export y: Float64,
    export pressure: Float64,
}
```

A finger on the touchpad of a gamepad, at parts of its width and height.

## PadTurned

`type`, at line 240.

```vyrn
type PadTurned = {
    export pad: Int64,
    export x: Float64,
    export y: Float64,
    export z: Float64,
}
```

How a gamepad turns, in radians a second around its three axes.

## PadPushed

`type`, at line 248.

```vyrn
type PadPushed = {
    export pad: Int64,
    export x: Float64,
    export y: Float64,
    export z: Float64,
}
```

What pushes a gamepad along its three axes, in meters a second squared, gravity included.

## FilesChosen

`type`, at line 256.

```vyrn
type FilesChosen = { export paths: Array<String> }
```

The answer to `askFiles`, `askSave` or `askFolder`: an empty list if the user cancelled.

## NoFileDialog

`type`, at line 259.

```vyrn
type NoFileDialog = {}
```

The system could show no dialog for files.

## TrayChosen

`type`, at line 262.

```vyrn
type TrayChosen = { export entry: Int64, export on: Bool }
```

The user chose the entry at place `entry` of the tray's menu. `on` is whether it is checked now.

## WindowInput

`type`, at line 264.

```vyrn
type WindowInput = Closed
    | Resized
    | Focused
    | Themed
    | KeyDown
    | KeyUp
    | Typed
    | Composing
    | PointerMoved
    | PointerDown
    | PointerUp
    | PointerLeft
    | Scrolled
    | FileDropped
    | TextDropped
    | PadAdded
    | PadRemoved
    | PadPressed
    | PadMoved
    | PadTouched
    | PadTurned
    | PadPushed
    | FilesChosen
    | NoFileDialog
    | TrayChosen
```

## WindowEvent

`type`, at line 291.

```vyrn
type WindowEvent = { export window: Int64, export what: WindowInput }
```

What happened, and in which window: its `id()`, or 0 for the whole program.

## FileKind

`type`, at line 295.

```vyrn
type FileKind = { export name: String, export endings: Array<String> }
```

What a dialog for files lists: a name for the user and the endings of such files, as in
`FileKind { name: "Pictures", endings: ["png", "jpg"] }`. The ending `"*"` is every file.

## TrayEntry

`type`, at line 299.

```vyrn
type TrayEntry = { export label: String, export checked: Option<Bool>, export enabled: Bool }
```

An entry of the tray's menu. `checked` is `None` for one that is never checked. An empty
`label` is a rule between entries.

## Window.open

`fn`, at line 358.

```vyrn
fn open(
        title: String,
        wide: Int64 where value > 0,
        high: Int64 where value > 0,
        resizable: Bool = true,
    ) -> Result<Window, WindowError>
```

A window titled `title`, whose inside is `wide` by `high` units. The window appears with its first picture.

## Window.id

`fn`, at line 379.

```vyrn
fn id(self) -> Int64
```

The number the window's events have.

## Window.size

`fn`, at line 382.

```vyrn
fn size(self) -> (Float64, Float64)
```

How many units its inside is wide and high.

## Window.scale

`fn`, at line 387.

```vyrn
fn scale(self) -> Float64
```

How many pixels a unit takes on the screen the window is on: 1, or 1.5 or 2 on a dense one.

## Window.show

`fn`, at line 392.

```vyrn
fn show(self, pixels: Array<UInt32>, wide: Int64 where value > 0) -> Bool
```

Shows `pixels`, each `0xRRGGBB`, in rows of `wide`. The picture stays until the next. It
is stretched if the window has another size. This waits for the screen, so a program that
draws without a pause draws once for each picture the screen shows.

## Window.setTitle

`fn`, at line 396.

```vyrn
fn setTitle(self, title: String) -> Bool
```

## Window.setFullScreen

`fn`, at line 399.

```vyrn
fn setFullScreen(self, on: Bool) -> Bool
```

Gives the window the whole screen, or takes it back.

## Window.setIcon

`fn`, at line 402.

```vyrn
fn setIcon(self, pixels: Array<UInt32>, wide: Int64 where value > 0) -> Bool
```

The window's icon: pixels of `0xAARRGGBB`, in rows of `wide`.

## Window.setTyping

`fn`, at line 408.

```vyrn
fn setTyping(self, on: Bool) -> Bool
```

Whether keys write text, as they do at first. A game turns it off, so that an input
method leaves its keys alone.

## Window.setCaret

`fn`, at line 411.

```vyrn
fn setCaret(self, x: Float64, y: Float64, wide: Float64, high: Float64) -> Bool
```

Says where the caret is, so that an input method opens its list beside it.

## Window.askFiles

`fn`, at line 418.

```vyrn
fn askFiles(self, kinds: Array<FileKind>, many: Bool = false, from: String = "") -> Bool
```

Asks the user for a file to open, or for several with `many`. The program goes on, and
the answer is the event `FilesChosen` of this window. `kinds` may be empty, and `from` is a
path the dialog begins at.

## Window.askSave

`fn`, at line 423.

```vyrn
fn askSave(self, kinds: Array<FileKind>, from: String = "") -> Bool
```

Asks the user where to save a file. `from` may name it.

## Window.askFolder

`fn`, at line 428.

```vyrn
fn askFolder(self, from: String = "") -> Bool
```

Asks the user for a folder.

## Tray

`type`, at line 464.

```vyrn
type Tray = { shown: Bool }
```

The program's icon in the system's tray. A program has one, and it is there for as long as this value
is: keep it in a name.

## Tray.open

`fn`, at line 473.

```vyrn
fn open(
        pixels: Array<UInt32>,
        wide: Int64 where value > 0,
        tip: String,
        entries: Array<TrayEntry>,
    ) -> Result<Tray, WindowError>
```

Shows an icon of `0xAARRGGBB` pixels in rows of `wide`, with `tip` for a pointer that rests on
it and a menu of `entries`. On Linux it needs GTK 3 and the library of app indicators.

## Tray.setEntries

`fn`, at line 499.

```vyrn
fn setEntries(self, entries: Array<TrayEntry>) -> Bool
```

Gives the menu other entries.

## useGamepads

`fn`, at line 505.

```vyrn
fn useGamepads() -> Bool
```

Adds gamepads to `windowEvents` from here on, first a `PadAdded` for each connected one.

## rumble

`fn`, at line 508.

```vyrn
fn rumble(pad: Int64, heavy: Float64, light: Float64, time: Duration) -> Bool
```

Shakes gamepad `pad` for `time` with its heavy and its light motor, each 0 to 1.

## setMotion

`fn`, at line 514.

```vyrn
fn setMotion(pad: Int64, on: Bool) -> Bool
```

Turns the events `PadTurned` and `PadPushed` of gamepad `pad` on or off. It is false for a pad
without motion sensors.

## windowEvents

`fn`, at line 521.

```vyrn
fn windowEvents(within: Duration = Duration.days(106751)) -> Array<WindowEvent>
```

What happened in the program's windows since the last call. If nothing did, it waits for up
to `within`, and without one until something does. Of moves and sizes that follow each other
only the last is kept.

## PointerShape

`type`, at line 706.

```vyrn
type PointerShape = String
    where value =~ "default|text|wait|crosshair|progress|nwse-resize|nesw-resize|ew-resize|ns-resize|move|not-allowed|pointer"
```

The shape of a pointer, by its name in CSS.

## setPointerShape

`fn`, at line 710.

```vyrn
fn setPointerShape(shape: PointerShape) -> Bool
```

Gives the pointer the shape `shape`.

## isDark

`fn`, at line 715.

```vyrn
fn isDark() -> Bool
```

Whether the user's system is dark.

## copyText

`fn`, at line 720.

```vyrn
fn copyText(text: String) -> Bool
```

Puts `text` on the clipboard.

## pastedText

`fn`, at line 725.

```vyrn
fn pastedText() -> String
```

The text on the clipboard, empty if it holds none.

---

From https://vyrn-lang.github.io/docs/std/graphics/window.html — generated by `site/export.vyrn` from the Vyrn repository.
