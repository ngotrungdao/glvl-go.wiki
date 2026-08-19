# Gif

Wraps an `lv_gif` widget: plays an animated GIF from a file path.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewGif(parent *Obj) *Gif

g := lvgl.NewGif(disp.ScreenActive())
```

## Types & constants

- `ColorFormat uint32` — mirrors `lv_color_format_t` (a subset of the common ones), used by `SetColorFormat`:
  - `ColorFormatA8`
  - `ColorFormatRGB565`
  - `ColorFormatRGB888`
  - `ColorFormatARGB8888`
  - `ColorFormatNative`

## Methods

**Source**

- `SetSrcPath(path string)` — sets the GIF source to a file path.

**Playback control**

- `Restart()` — restarts the animation from the first frame.
- `Pause()` — pauses the animation.
- `Resume()` — resumes a paused animation.
- `SetLoopCount(count int32)` — sets how many times the GIF repeats (a negative count loops forever).
- `SetAutoPauseInvisible(enable bool)` — enables/disables automatically pausing playback while the widget is not visible on screen.

**Decoding**

- `SetColorFormat(format ColorFormat)` — sets the pixel format used to decode frames into.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "gif")
	screen := disp.ScreenActive()

	g := lvgl.NewGif(screen)
	g.SetSrcPath("/path/to/animation.gif")
	g.SetLoopCount(-1) // loop forever
	g.SetAutoPauseInvisible(true)
	g.Center()

	lvgl.Run(disp)
}
```

## Notes

Like `Image.SetSrcPath`, the path passed to `SetSrcPath` is stored by LVGL as a raw pointer rather than copied, so the wrapper pins it on the C heap for the widget's lifetime and frees the previous one automatically when replaced.
