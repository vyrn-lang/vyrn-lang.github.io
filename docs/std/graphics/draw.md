# std/graphics/draw

Draws boxes, outlines, shadows, pictures and text into pixels, by a GPU or by threads.

```vyrn
import { print } from "std/io"
import { Area, Canvas, Color } from "std/graphics/draw"
import { Cpu } from "std/gpu/kernels"

fn main() -> Int64 {
    let mut page = Canvas.of()
    page.begin(320.0, 200.0, 1.0, Color.of(0xf3f4f8))
    let card = Area { x: 20.0, y: 20.0, wide: 280.0, high: 60.0 }
    page.shadow(card, Color.of(0x000000).faded(0.2), 12.0, 10.0)
    page.fill(card, Color.of(0xffffff), 10.0)
    let pixels = page.paint(Cpu.threads())
    print("\{pixels.length} pixels, the first \{pixels[0]}")
    return 0
}
```

Each length is in units, of which `begin` says how many pixels they take, so a page is sharp
on every screen. One Vyrn function computes each pixel from the shapes that touch it, with
integers alone, so every device gives the same pixels.

## Color

`type`, at line 32.

```vyrn
type Color = {
    export red: UInt8,
    export green: UInt8,
    export blue: UInt8,
    export alpha: UInt8,
}
```

A color of 8 bits a channel. An `alpha` of 0 is not seen, and one of 255 hides what is under it.

## Color.of

`fn`, at line 41.

```vyrn
fn of(hex: Int64) -> Color
```

The color `0xRRGGBB`.

## Color.faded

`fn`, at line 51.

```vyrn
fn faded(self, part: Float64) -> Color
```

The color with `part` of its alpha, 0 to 1.

## Color.word

`fn`, at line 61.

```vyrn
fn word(self) -> UInt32
```

## Area

`type`, at line 70.

```vyrn
type Area = {
    export x: Float64,
    export y: Float64,
    export wide: Float64,
    export high: Float64,
}
```

A rectangle: its left and top, and how wide and high it is.

## Face

`type`, at line 78.

```vyrn
type Face = { n: Int64 }
```

A font of a canvas, as `font` gives it.

## Canvas

`type`, at line 121.

```vyrn
type Canvas = {
    export wide: Int64,
    export high: Int64,
    export scale: Float64,
    back: UInt32,
    inside: Sides,
    outer: Array<Sides>,
    shapes: Array<Shape>,
    ink: Array<UInt8>,
    texels: Array<UInt32>,
    fonts: Array<Font>,
    glyphs: Map<Int64, Glyph>,
}
```

A page to draw on. It keeps its fonts and the glyphs it drew from one `begin` to the next, and
has no pixels before the first. `outer` holds the clips that hold again after `inside`.

## Canvas.of

`fn`, at line 160.

```vyrn
fn of() -> Canvas
```

A canvas with no fonts and no size.

## Canvas.begin

`fn`, at line 178.

```vyrn
fn begin(modify self, wide: Float64, high: Float64, scale: Float64, back: Color)
```

Clears the canvas to `back` and gives it a size in units, each `scale` pixels. A window
has both: `window.size()` and `window.scale()`.

## Canvas.font

`fn`, at line 199.

```vyrn
fn font(modify self, font: consume Font) -> Face
```

Takes a font to write with.

## Canvas.sides

`fn`, at line 204.

```vyrn
fn sides(self, a: Area) -> Sides
```

## Canvas.put

`fn`, at line 214.

```vyrn
fn put(
        modify self,
        kind: Int32,
        box: Sides,
        radius: Int32,
        by: Int32,
        color: UInt32,
        at: Int64,
        across: Int64,
        down: Int64
    )
```

## Canvas.fill

`fn`, at line 246.

```vyrn
fn fill(modify self, area: Area, color: Color, radius: Float64 = 0.0)
```

A box of `color`, whose corners are rounded by `radius`.

## Canvas.outline

`fn`, at line 251.

```vyrn
fn outline(modify self, area: Area, color: Color, by: Float64, radius: Float64 = 0.0)
```

The edge of a box, `by` wide and inside it.

## Canvas.shadow

`fn`, at line 265.

```vyrn
fn shadow(modify self, area: Area, color: Color, blur: Float64, radius: Float64 = 0.0)
```

The shadow of a box, which fades over `blur` around its edge.

## Canvas.picture

`fn`, at line 281.

```vyrn
fn picture(
        modify self,
        area: Area,
        pixels: Array<UInt32>,
        across: Int64 where value > 0,
        radius: Float64 = 0.0,
        opacity: Float64 = 1.0
    )
```

A picture of `0xAARRGGBB` pixels in rows of `across`, stretched over `area`. Its corners are
rounded by `radius`, and `opacity` is how much of it is seen.

## Canvas.clip

`fn`, at line 308.

```vyrn
fn clip(modify self, area: Area)
```

Draws only inside `area` from here on, until `unclip`.

## Canvas.unclip

`fn`, at line 320.

```vyrn
fn unclip(modify self)
```

Ends the last `clip`.

## Canvas.text

`fn`, at line 328.

```vyrn
fn text(
        modify self,
        face: Face,
        text: String,
        x: Float64,
        y: Float64,
        size: Float64,
        color: Color
    ) -> Float64
```

Writes `text` in one line from `x` on, with its baseline at `y` and `size` units an em.
It answers where the pen ends.

## Canvas.glyph

`fn`, at line 372.

```vyrn
fn glyph(modify self, face: Face, g: Int64, sixteenths: Int64, quarter: Int64) -> Glyph
```

Glyph `g`, moved right by `quarter` of a pixel.

## Canvas.span

`fn`, at line 387.

```vyrn
fn span(self, face: Face, text: String, size: Float64) -> Float64
```

How far `text` moves the pen, its last spaces included.

## Canvas.measured

`fn`, at line 405.

```vyrn
fn measured(self, face: Face, text: String) -> Paragraph
```

`text` measured in a font, to break it into lines.

## Canvas.reach

`fn`, at line 410.

```vyrn
fn reach(self, face: Face, size: Float64) -> (Float64, Float64)
```

How far a line of `face` reaches above its baseline and below it, at `size`.

## Canvas.paint

`fn`, at line 419.

```vyrn
fn paint<D: Kernels>(self, dev: D) -> Array<UInt32>
```

The pixels, each `0xRRGGBB`, in rows of `wide`: a kernel of `dev` computes them.

---

From https://vyrn-lang.github.io/docs/std/graphics/draw.html — generated by `site/export.vyrn` from the Vyrn repository.
