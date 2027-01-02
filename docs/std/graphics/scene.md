# std/graphics/scene

Draws triangles on a GPU into a window, with shaders that are functions of the program.

A pipeline is made of two functions before the first frame. The first places a corner of a
triangle, and the second colors a pixel inside it. Each draw hands them one record.

## Placed

`protocol`, at line 65.

```vyrn
protocol Placed {
    /// The place, seen by a [`View`] or made with [`flat`].
    fn place(self) -> Vec4
}
```

A type whose value has a place on the screen: what the function for a corner answers.

## Pixel

`type`, at line 72.

```vyrn
type Pixel = { export x: Float32, export y: Float32, export front: Bool }
```

A pixel, as the function that colors it gets it: where it is, in pixels from the top left, and
whether the triangle shows its front there.

## Pixel.dx

`fn`, at line 78.

```vyrn
fn dx(self, v: Float32) -> Float32
```

How much `v` grows from this pixel to the next on the right. It is 0 on the CPU. The GPU
compares pixels side by side, so a slope inside an `if`, or after one that
returns, is refused.

## Pixel.dy

`fn`, at line 81.

```vyrn
fn dy(self, v: Float32) -> Float32
```

How much `v` grows from this pixel to the next below.

## Picture

`type`, at line 93.

```vyrn
type Picture = { n: UInt32 }
```

A picture on the GPU, for a shader to read: a field of the record a draw hands over. It lives as
long as its renderer. A place in it goes from 0 to 1, `x` from the left and `y` from the top. What is
outside has the color of the nearest edge. On the CPU every picture is black.

A picture belongs to the renderer that made it. `frame.into` stops the program at one of another,
but a shader cannot know: it reads the picture its own renderer made as the same one in order.

`n` is from its low bits up the way to read it (2 bits), its place in the renderer's list (6) and
the renderer.

## Picture.at

`fn`, at line 98.

```vyrn
fn at(self, x: Float32, y: Float32, pixel: Pixel) -> Vec4
```

The color at a place, in linear light and with its alpha as `w`. It is the mean of what a pixel of
the screen covers, which the GPU finds as `pixel.dx` does, so the same rule holds for an `if`.

## Picture.sharp

`fn`, at line 101.

```vyrn
fn sharp(self, x: Float32, y: Float32) -> Vec4
```

The color at a place in the picture's full size. Any shader may read it, also inside an `if`.

## Picture.crisp

`fn`, at line 104.

```vyrn
fn crisp(self) -> Picture
```

The same picture, whose pixels stay squares from near. Else a place has the mean of the four around it.

## Picture.tiled

`fn`, at line 107.

```vyrn
fn tiled(self) -> Picture
```

The same picture, which starts again outside 0 to 1, as tiles do.

## Parts

`type`, at line 112.

```vyrn
type Parts = "colors" | "numbers"
```

What the parts of a pixel are: a color in sRGB, as in a file, or numbers from 0 to 1 that a
shader reads as they are, such as the directions of a normal map.

## Ink

`type`, at line 115.

```vyrn
type Ink = {
    color: Vec3,
    alpha: Float32,
    kept: Bool,
    second: Vec4,
    third: Vec4,
    fourth: Vec4,
}
```

The color of a pixel, or none, and what goes into further pictures.

## ink

`fn`, at line 126.

```vyrn
fn ink(color: Vec3, alpha: Float32 = 1.0) -> Ink
```

The color `color`, its parts from 0 to 1 in linear light. `alpha` counts in a pipeline that is
`seeThrough` or `glowing`.

## Ink.beside

`fn`, at line 134.

```vyrn
fn beside(
        self,
        second: Vec4,
        third: Vec4 = vec4(0.0, 0.0, 0.0, 0.0),
        fourth: Vec4 = vec4(0.0, 0.0, 0.0, 0.0)
    ) -> Ink
```

The same color, with numbers for the pictures after the first that `frame.intoAll` names. The
pipeline has the style `layers`. A picture holds each number as a `Float16`.

## nothing

`fn`, at line 152.

```vyrn
fn nothing() -> Ink
```

No color: the pixel keeps what it had.

## Size

`type`, at line 192.

```vyrn
type Size = { export corners: Int64, export triangles: Int64 }
```

How many corners and triangles a patch has, 64 of each at most. What is over is left out.

## Triangle

`type`, at line 195.

```vyrn
type Triangle = { export a: Int64, export b: Int64, export c: Int64 }
```

The numbers of the three corners of a triangle in its patch, against the clock.

## Shader

`type`, at line 279.

```vyrn
type Shader = {}
```

The code that a GPU runs to draw. It rounds a `Float32` in its own way.

## Shader.runs

`fn`, at line 284.

```vyrn
fn runs<A>(f: A effects trap) -> Bool
```

Whether a shader may be `f` or call it: `where Shader.runs(f)` after the result type of `f` says so
to its readers, and the compiler refuses a change that breaks it.

## DrawStyle

`type`, at line 288.

```vyrn
type DrawStyle = { bits: Int32 }
```

How a pipeline draws. See [`solid`](#e-solid).

## solid

`fn`, at line 291.

```vyrn
fn solid() -> DrawStyle
```

Triangles that hide what is behind them, drawn if their corners run against the clock.

## DrawStyle.seeThrough

`fn`, at line 295.

```vyrn
fn seeThrough(self) -> DrawStyle
```

Mixed with what is behind, by its alpha. Draw such things last, the farthest first.

## DrawStyle.glowing

`fn`, at line 298.

```vyrn
fn glowing(self) -> DrawStyle
```

Added to what is behind, as light is.

## DrawStyle.bothSides

`fn`, at line 301.

```vyrn
fn bothSides(self) -> DrawStyle
```

Drawn from both sides.

## DrawStyle.onTop

`fn`, at line 304.

```vyrn
fn onTop(self) -> DrawStyle
```

Drawn over everything before it, near or far.

## DrawStyle.layers

`fn`, at line 307.

```vyrn
fn layers(self, count: Int32 where 1 <= value <= 4) -> DrawStyle
```

Drawn into `count` pictures at once, which `frame.intoAll` names. See `ink.beside`.

## DrawStyle.sparse

`fn`, at line 315.

```vyrn
fn sparse(self) -> DrawStyle
```

For `patches` of which fewer than one in ten has a triangle, such as those in sight of a large
world. The GPU then asks for 64 sizes at once before it starts a patch. With more triangles
it is slower: a frame of a million patches took 0.8 ms and not 1.9 ms on a Tesla T4 if one in
a hundred had triangles, and 30 ms and not 7 ms if all had.

## Pipeline

`type`, at line 320.

```vyrn
type Pipeline<S, C> = { scene: Int64, at: Int32, each: Int64 }
```

Two shaders and how they draw, ready to use. `S` is the record each draw hands them, and `C`
what a corner hands to the pixels.

## SceneRefused

`type`, at line 323.

```vyrn
type SceneRefused = { export why: String }
```

Why there is no renderer or no pipeline.

## Sync

`type`, at line 335.

```vyrn
type Sync = "on" | "latest" | "off"
```

When a frame is shown. `on` waits for the screen, so no picture tears. `latest` also shows only
whole pictures, but draws as many as the GPU can. `off` shows each at once, and it may tear.

## Samples

`type`, at line 338.

```vyrn
type Samples = Int64 where value == 1 || value == 2 || value == 4 || value == 8
```

How many samples of a pixel are taken, which smooths the edges of triangles.

## Renderer

`type`, at line 341.

```vyrn
type Renderer = { at: Int64, window: Int64 }
```

Draws on a GPU, into a window or into a picture of its own.

## Renderer.of

`fn`, at line 405.

```vyrn
fn of<F>(
        gpu: Gpu<F>,
        window: Window,
        samples: Samples = 4,
        sync: Sync = "on",
        bright: Bool = false,
    ) -> Result<Renderer, SceneRefused>
```

A renderer that draws into `window`. `window.show` is false from here on. If the program lets go of
the window first, it closes for the user, and the renderer's frames are shown to no one.
With `bright`, a part of a color above 1 is brighter than white, up to `headroom`, if the screen
has HDR. Otherwise it is as bright as 1.

## Renderer.hidden

`fn`, at line 422.

```vyrn
fn hidden<F>(
        gpu: Gpu<F>,
        wide: Int64 where value > 0,
        high: Int64 where value > 0,
        samples: Samples = 4,
    ) -> Result<Renderer, SceneRefused>
```

A renderer that draws `wide` by `high` pixels no window shows. `pixels` reads them. It is refused if
a side is longer than the GPU's pictures may be, which is 4096 pixels or more.

## Renderer.pipeline

`fn`, at line 432.

```vyrn
fn pipeline<S, C: Placed>(
        self,
        corner: fn(S, Int64) -> C effects trap + lane,
        color: fn(S, C, Pixel) -> Ink effects trap + lane,
        style: DrawStyle = solid()
    ) -> Result<Pipeline<S, C>, SceneRefused>
```

Makes a pipeline, which takes the driver some milliseconds, up to about 100, so do it before the first frame.

## Renderer.patches

`fn`, at line 446.

```vyrn
fn patches<S, C: Placed>(
        self,
        size: fn(S, Int64) -> Size effects trap + lane,
        joins: fn(S, Int64, Int64) -> Triangle effects trap + lane,
        corner: fn(S, Int64, Int64) -> C effects trap + lane,
        color: fn(S, C, Pixel) -> Ink effects trap + lane,
        style: DrawStyle = solid()
    ) -> Result<Pipeline<S, C>, SceneRefused>
```

Makes a pipeline that draws patches, small meshes whose triangles share corners. `size` says how
many a patch has, `joins` which corners the triangle `t` has, and `corner` makes the corner `i`:
`corner(s, patch, i)`. On a GPU with mesh shaders each corner is made once, else once for each
triangle.

## Renderer.made

`fn`, at line 466.

```vyrn
fn made<S, C>(self, at: Int32, each: Int64) -> Result<Pipeline<S, C>, SceneRefused>
```

## Renderer.meshes

`fn`, at line 475.

```vyrn
fn meshes(self) -> Bool
```

Whether the GPU has mesh shaders.

## Renderer.picture

`fn`, at line 480.

```vyrn
fn picture(
        self,
        pixels: Array<UInt32>,
        across: Int64,
        parts: Parts = "colors"
    ) -> Result<Picture, SceneRefused>
```

A picture of the pixels `0xAARRGGBB` in rows of `across`, with smaller copies for the distance. Make
it before the first frame, since it waits for the GPU. A renderer has at most 1023 pictures,
and fewer on a GPU whose shaders read fewer.

## Renderer.target

`fn`, at line 490.

```vyrn
fn target(self, wide: Int64, high: Int64) -> Result<Picture, SceneRefused>
```

A picture to draw into, with `frame.into`. It is black until then.

## Renderer.next

`fn`, at line 496.

```vyrn
fn next(self) -> Option<Frame>
```

The next frame, which is shown when the program lets go of it. This waits while the GPU is
two frames behind. `None` if the GPU failed: `failure` says why.

## Renderer.light

`fn`, at line 511.

```vyrn
fn light(self) -> (Float64, Float64)
```

## Renderer.headroom

`fn`, at line 517.

```vyrn
fn headroom(self) -> Float32
```

How many times brighter than white the screen can be now. It is 1 without HDR or `bright`, and it
changes when the window moves to another screen.

## Renderer.stop

`fn`, at line 520.

```vyrn
fn stop(self)
```

Stops the program if a check of a shader failed, as it stops where a check of the CPU does.

## Renderer.failure

`fn`, at line 527.

```vyrn
fn failure(self) -> String
```

Why the last call failed.

## Renderer.sync

`fn`, at line 530.

```vyrn
fn sync(self) -> Sync
```

The way frames are shown, which is `on` if the screen has no other.

## Renderer.samples

`fn`, at line 539.

```vyrn
fn samples(self) -> Int64
```

The samples of a pixel, fewer than asked if the GPU takes no more.

## Renderer.pixels

`fn`, at line 542.

```vyrn
fn pixels(self) -> Option<Array<UInt32>>
```

The last frame of a `hidden` renderer, `0xRRGGBB` for each pixel. `None` for one with a window.

## Frame

`type`, at line 554.

```vyrn
type Frame = {
    scene: Int64,
    export wide: Int64,
    export high: Int64,
    export seconds: Float64,
    export step: Float32,
}
```

One picture being drawn. `step` is the seconds since the frame before, and `seconds` those since the first.

## Frame.into

`fn`, at line 578.

```vyrn
fn into(self, target: Picture, color: Vec3)
```

Turns to `target`, a picture `renderer.target` made, and fills it with `color`. The next draws go
into it, up to `background` or the next `into`, and later draws read it. A shader that reads the
picture it draws into gets black. The top of a [`View`](#e-View) is the picture's top.

## Frame.intoAll

`fn`, at line 583.

```vyrn
fn intoAll(self, targets: Array<Picture>, color: Vec3)
```

Turns to several pictures of one size, for a pipeline whose style has as many `layers`. The
first starts with `color`, and the others with zeros. Later draws read them, so a scene with
many lights is drawn once and lit in one draw more.

## Frame.background

`fn`, at line 605.

```vyrn
fn background(self, color: Vec3)
```

Fills the frame with `color`, over what was drawn. It is black otherwise. After `into` the draws
go into the frame again.

## Frame.draw

`fn`, at line 615.

```vyrn
fn draw<S, C>(self, pipeline: Pipeline<S, C>, count: Int64 where value >= 0, s: S)
```

Draws the triangles of the corners 0 to `count - 1`, three each, or the patches 0 to `count - 1`,
and hands `s` to the shaders. A draw has at most 4294967295 corners, and a patch counts as 192 on
a GPU without mesh shaders. The program stops if the GPU cannot take the draw, such as for
want of memory.

## Frame.ratio

`fn`, at line 631.

```vyrn
fn ratio(self) -> Float32
```

Its width divided by its height.

## View

`type`, at line 635.

```vyrn
type View = { right: Vec4, up: Vec4, deep: Vec4, away: Vec4 }
```

Where a scene is looked at from. A shader calls `place`.

## View.from

`fn`, at line 644.

```vyrn
fn from(
        eye: Vec3,
        at: Vec3,
        up: Vec3,
        degrees: Float64,
        ratio: Float32,
        near: Float32 = 0.1,
    ) -> View
```

What an eye at `eye` sees that looks at `at`, `degrees` from the bottom to the top of the
frame. `ratio` is the frame's. What is nearer than `near` is cut off. Nothing is too far.

## View.flat

`fn`, at line 665.

```vyrn
fn flat(eye: Vec3, at: Vec3, up: Vec3, wide: Float32, high: Float32, deep: Float32) -> View
```

The same with nothing smaller in the distance, as light of the sun falls: `wide` by `high` around
`at`, and `deep` beyond `eye`.

## View.place

`fn`, at line 678.

```vyrn
fn place(self, p: Vec3) -> Vec4
```

The place of the point `p` on the screen.

## flat

`fn`, at line 686.

```vyrn
fn flat(x: Float32, y: Float32) -> Vec4
```

A place on the screen by itself, for a picture with no depth: `x` from -1 on the left to 1, `y` from
-1 at the bottom to 1.

---

From https://vyrn-lang.github.io/docs/std/graphics/scene.html — generated by `site/export.vyrn` from the Vyrn repository.
