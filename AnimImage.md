# AnimImage

Wraps an `lv_animimg` widget: a flipbook-style animation shown by cycling through a list of image sources.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewAnimImage(parent *Obj) *AnimImage

anim := lvgl.NewAnimImage(disp.ScreenActive())
```

## Methods

**Source**

- `SetSrc(paths []string)` — sets the ordered list of image sources (file paths) to cycle through. Like `Image.SetSrcPath`, the array is pinned on the C heap for the widget's lifetime (LVGL keeps a pointer, not a copy), and the previous array is freed on replacement.

**Timing**

- `SetDuration(ms uint32)` — how long, in milliseconds, one full cycle through the image list takes.
- `Duration() uint32` — returns the current cycle duration.
- `SetReverseDuration(ms uint32)` — how long the reverse playback leg takes (0 disables reverse playback).
- `SetReverseDelay(ms uint32)` — delay before reverse playback starts.
- `SetRepeatCount(count uint32)` — how many times the animation repeats, or `AnimRepeatInfinite`.
- `RepeatCount() uint32` — returns the current repeat count.

**Playback**

- `Start()` — begins playing the animation (some LVGL versions auto-start on source assignment, but calling this is always safe).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "anim image")

	anim := lvgl.NewAnimImage(disp.ScreenActive())
	anim.SetSrc([]string{"A:/frames/f1.png", "A:/frames/f2.png", "A:/frames/f3.png"})
	anim.SetDuration(600)
	anim.SetRepeatCount(lvgl.AnimRepeatInfinite)
	anim.Start()
	anim.Center()

	lvgl.Run(disp)
}
```
