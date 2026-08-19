# Bar

Wraps `lv_bar` — a progress-bar-style value indicator, supporting normal, symmetrical, and range (two-value) modes, in either orientation.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewBar(parent *Obj) *Bar

bar := lvgl.NewBar(disp.ScreenActive())
```

## Types & constants

`BarMode` (`SetMode`/`Mode`):
- `BarModeNormal`, `BarModeSymmetrical`, `BarModeRange`

`BarOrientation` (`SetOrientation`/`Orientation`):
- `BarOrientationAuto`, `BarOrientationHorizontal`, `BarOrientationVertical`

## Methods

**Value**
- `SetValue(v int32, animate bool)`
- `SetStartValue(v int32, animate bool)` — lower value in `BarModeRange`
- `Value() int32` / `StartValue() int32`

**Range**
- `SetRange(min, max int32)`, `SetMinValue(min int32)`, `SetMaxValue(max int32)`
- `MinValue() int32` / `MaxValue() int32`

**Mode / orientation**
- `SetMode(mode BarMode)` / `Mode() BarMode`
- `SetOrientation(o BarOrientation)` / `Orientation() BarOrientation`

**Data binding**
- `BindValue(subject *Subject) *Observer`

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "bar")

	bar := lvgl.NewBar(disp.ScreenActive())
	bar.SetRange(0, 100)
	bar.SetWidth(200)
	bar.Center()
	bar.SetValue(70, true) // animate=true

	// Range mode, two handles worth of fill:
	bar.SetMode(lvgl.BarModeRange)
	bar.SetStartValue(20, true)
	bar.SetValue(80, true)

	lvgl.Run(disp)
}
```
