# ImageButton

Wraps an `lv_imagebutton` widget: a button rendered from up to three source images (left/mid/right) per state, instead of a styled rectangle.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewImageButton(parent *Obj) *ImageButton

btn := lvgl.NewImageButton(disp.ScreenActive())
```

## Types & constants

- `ImageButtonState uint32` — mirrors `lv_imagebutton_state_t`, the per-state source slots:
  - `ImageButtonStateReleased`
  - `ImageButtonStatePressed`
  - `ImageButtonStateDisabled`
  - `ImageButtonStateCheckedReleased`
  - `ImageButtonStateCheckedPressed`
  - `ImageButtonStateCheckedDisabled`

## Methods

**Source images**

- `SetSrc(state ImageButtonState, left, mid, right string)` — sets the left/mid/right source images (file paths or symbol strings) used while the button is in the given state; pass `""` for any of left/mid/right not used in that state.
- `SetSrcLeft(state ImageButtonState, src string)` — sets just the left source image for the given state.
- `SetSrcMid(state ImageButtonState, src string)` — sets just the middle source image for the given state.
- `SetSrcRight(state ImageButtonState, src string)` — sets just the right source image for the given state.
- `SrcLeft(state ImageButtonState) string` — returns the left source image set for the given state.
- `SrcMid(state ImageButtonState) string` — returns the middle source image set for the given state.
- `SrcRight(state ImageButtonState) string` — returns the right source image set for the given state.

**State**

- `SetState(state ImageButtonState)` — forces the button into a specific visual state (by default it follows the widget's own pressed/checked/disabled state automatically).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "image button")
	screen := disp.ScreenActive()

	btn := lvgl.NewImageButton(screen)
	btn.SetSrc(lvgl.ImageButtonStateReleased, "", "/images/btn_released.png", "")
	btn.SetSrc(lvgl.ImageButtonStatePressed, "", "/images/btn_pressed.png", "")
	btn.Center()

	btn.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		println("image button clicked")
	})

	lvgl.Run(disp)
}
```

## Notes

Like `Image.SetSrcPath`, source paths passed to `SetSrc`/`SetSrcLeft`/`SetSrcMid`/`SetSrcRight` are stored by LVGL as raw pointers rather than copied. Unlike `Image`, `ImageButton` does not free the previous string when a new one is set for the same state — the wrapper keeps every pinned C string alive on the C heap for the button's lifetime, which is a small, bounded leak if `SetSrc` is called repeatedly for the same state, traded for correctness.
