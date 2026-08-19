# Line

Wraps an `lv_line` widget: draws straight segments connecting a sequence of points.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewLine(parent *Obj) *Line

line := lvgl.NewLine(disp.ScreenActive())
```

## Methods

**Points**

- `SetPoints(points []Point)` — sets the sequence of points the line connects. LVGL keeps a reference to the points array rather than copying it, so this pins a freshly allocated array on the C heap and frees the previously pinned one on replacement.
- `PointCount() uint32` — returns how many points the line currently has.

**Orientation**

- `SetYInvert(enable bool)` — flips the line vertically within its own coordinate space.
- `YInvert() bool` — reports whether the line is vertically flipped.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "line")

	line := lvgl.NewLine(disp.ScreenActive())
	line.SetPoints([]lvgl.Point{
		{X: 0, Y: 0},
		{X: 40, Y: 60},
		{X: 80, Y: 10},
		{X: 120, Y: 60},
	})
	line.SetYInvert(false)
	line.Center()

	lvgl.Run(disp)
}
```

## Notes

`Point` (`X, Y int32`) is the shared coordinate type defined in `draw_color.go`, not something this file declares. `Line` is vector-drawn rather than image-cached, so — per the README's known limitations — it renders correctly even in builds where `QRCode`/`Barcode` fail due to an undersized `LV_CACHE_DEF_SIZE`.
