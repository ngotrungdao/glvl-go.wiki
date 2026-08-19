# Image

Wraps an `lv_image` widget: displays a bitmap from a file path or built-in symbol string, with support for offset, rotation, scaling, and blend mode.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewImage(parent *Obj) *Image

img := lvgl.NewImage(disp.ScreenActive())
```

## Types & constants

- `BlendMode uint32` — mirrors `lv_blend_mode_t`, used by `SetBlendMode`:
  - `BlendModeNormal`
  - `BlendModeAdditive`
  - `BlendModeSubtractive`
  - `BlendModeMultiply`
  - `BlendModeDifference`

- `ImageAlign uint32` — mirrors `lv_image_align_t`: how the image is positioned/scaled within the widget's area, used by `SetInnerAlign` (also reused by `FFmpeg.SetInnerAlign` and `GStreamer.SetInnerAlign`, which are `lv_image` subclasses at the C level):
  - `ImageAlignDefault`
  - `ImageAlignTopLeft`
  - `ImageAlignTopMid`
  - `ImageAlignTopRight`
  - `ImageAlignBottomLeft`
  - `ImageAlignBottomMid`
  - `ImageAlignBottomRight`
  - `ImageAlignLeftMid`
  - `ImageAlignRightMid`
  - `ImageAlignCenter`
  - `ImageAlignStretch`
  - `ImageAlignTile`
  - `ImageAlignContain`
  - `ImageAlignContainDownscale`

## Methods

**Source**

- `SetSrcPath(path string)` — sets the image source to a file path or a built-in symbol string (e.g. an `LV_SYMBOL_*` constant). Image sources backed by a compiled-in `lv_image_dsc_t` aren't supported by this wrapper yet.
- `SrcPath() string` — returns the current source string (path or symbol).
- `SrcWidth() int32` / `SrcHeight() int32` — return the source image's native (unscaled) size.
- `TransformedWidth() int32` / `TransformedHeight() int32` — return the image's size after rotation/scaling.

**Transform**

- `SetOffset(x, y int32)` / `Offset() (x, y int32)` — pixel offset applied to the image content.
- `SetRotation(angle int32)` / `Rotation() int32` — rotation in tenths of a degree.
- `SetPivot(x, y int32)` / `Pivot() Point` — the point rotation/scaling is applied around, relative to the image's top-left corner.
- `SetScale(zoom uint32)` / `Scale() int32` — overall zoom factor; 256 means no scaling.
- `SetScaleX(zoom uint32)` / `ScaleX() int32` — horizontal-only zoom factor.
- `SetScaleY(zoom uint32)` / `ScaleY() int32` — vertical-only zoom factor.

**Appearance**

- `SetBlendMode(mode BlendMode)` / `BlendMode() BlendMode` — how the image's pixels blend with what's beneath them.
- `SetAntialias(enable bool)` / `Antialias() bool` — antialiasing when the image is rotated/scaled.
- `SetInnerAlign(align ImageAlign)` / `InnerAlign() ImageAlign` — how the image content is positioned/scaled within the widget's own area.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "image")
	screen := disp.ScreenActive()

	img := lvgl.NewImage(screen)
	img.SetSrcPath("/images/logo.png")
	img.SetScale(384) // 1.5x
	img.SetRotation(450) // 45 degrees
	img.SetAntialias(true)
	img.SetInnerAlign(lvgl.ImageAlignContain)
	img.Center()

	lvgl.Run(disp)
}
```

## Notes

`lv_image_set_src` does not copy the path/symbol string it's given — it stores the pointer as-is. `SetSrcPath` therefore keeps the C string alive on the C heap for as long as it's the current source, freeing the previous one (if any) automatically when replaced. Per the README, this same C-heap-pinning rule applies to image-source/bitmap-mask string properties on `Style`/`Obj` (e.g. `SetBgImageSrc`), and to other widgets that take path/symbol strings such as `Dropdown.SetSymbol`, `Gif.SetSrcPath`, and `ImageButton.SetSrc`.
