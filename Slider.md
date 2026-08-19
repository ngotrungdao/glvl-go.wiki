# Slider

Wraps `lv_slider` — a draggable value control, supporting normal, symmetrical, and range (two-handle) modes, in either orientation.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewSlider(parent *Obj) *Slider

slider := lvgl.NewSlider(disp.ScreenActive())
```

## Types & constants

`SliderMode` (`SetMode`/`Mode`):
- `SliderModeNormal`
- `SliderModeSymmetrical` — fills from the midpoint outward
- `SliderModeRange` — two handles, a low and high value

`SliderOrientation` (`SetOrientation`/`Orientation`):
- `SliderOrientationAuto`, `SliderOrientationHorizontal`, `SliderOrientationVertical`

## Methods

**Value**
- `SetValue(value int32, animate bool)`
- `SetStartValue(value int32, animate bool)` — the lower handle, only meaningful in `SliderModeRange`
- `Value() int32` / `LeftValue() int32` (range mode's lower value)
- `IsDragged() bool`

**Range**
- `SetRange(min, max int32)`, `SetMinValue(min int32)`, `SetMaxValue(max int32)`
- `MinValue() int32` / `MaxValue() int32`

**Mode / orientation**
- `SetMode(mode SliderMode)` / `Mode() SliderMode`
- `SetOrientation(o SliderOrientation)` / `Orientation() SliderOrientation`

**Data binding**
- `BindValue(subject *Subject) *Observer` — two-way: dragging the slider updates the subject, and changing the subject moves the slider.

## Example

```go
package main

import (
	"fmt"

	"lvgl"
)

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "slider")

	slider := lvgl.NewSlider(disp.ScreenActive())
	slider.SetRange(0, 100)
	slider.SetValue(50, false)
	slider.SetWidth(200)
	slider.Center()

	slider.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		fmt.Println("slider:", slider.Value())
	})

	lvgl.Run(disp)
}
```
