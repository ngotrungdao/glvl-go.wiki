# Canvas

Wraps an `lv_canvas` widget: a raster surface that can be drawn into pixel-by-pixel.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewCanvas(parent *Obj) *Canvas

cv := lvgl.NewCanvas(disp.ScreenActive())
```

## Methods

**Buffer**

- `SetBuffer(w, h int32)` — allocates an ARGB8888 (4 bytes/pixel) buffer of the given pixel size and assigns it as the canvas's draw target. Like `Style`/`GridDsc`, LVGL stores a pointer to the buffer rather than copying it, so this pins the allocation on the C heap for the widget's lifetime, freeing any previous buffer on replacement.

**Drawing**

- `SetPixel(x, y int32, color Color, opa Opa)` — sets a single pixel's color and opacity. The canvas must have a buffer assigned via `SetBuffer` first.
- `FillBg(color Color, opa Opa)` — fills the entire canvas with a solid color.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "canvas")

	cv := lvgl.NewCanvas(disp.ScreenActive())
	cv.SetBuffer(200, 200)
	cv.FillBg(lvgl.ColorHex(0x202020), lvgl.OpaCover)
	for i := int32(0); i < 100; i++ {
		cv.SetPixel(i, i, lvgl.ColorHex(0xff8800), lvgl.OpaCover)
	}
	cv.Center()

	lvgl.Run(disp)
}
```

## Notes

`SetBuffer` must be called (and a buffer assigned) before `SetPixel` will have anywhere to draw. This wrapper only exposes buffer allocation and per-pixel/fill drawing — LVGL's lower-level raw draw-layer functions (drawing shapes/images/text directly onto the canvas via a draw layer) are not wrapped.
