# Arc

Wraps `lv_arc` — a circular/partial-circle value control with a draggable knob, its own background track, and configurable start/end angles.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewArc(parent *Obj) *Arc

arc := lvgl.NewArc(disp.ScreenActive())
```

## Types & constants

`ArcMode` (`SetMode`/`Mode`):
- `ArcModeNormal`, `ArcModeSymmetrical`, `ArcModeReverse`

## Methods

**Value / range**
- `SetValue(v int32)` / `Value() int32`
- `SetRange(min, max int32)`, `SetMinValue(min int32)`, `SetMaxValue(max int32)`
- `MinValue() int32` / `MaxValue() int32`

**Angles**
- `SetAngles(start, end float32)` / `AngleStart() float32` / `AngleEnd() float32` — the arc itself
- `SetBgAngles(start, end float32)` / `BgAngleStart() float32` / `BgAngleEnd() float32` — the background track
- `SetRotation(rotation int32)` / `Rotation() int32` — rotates the whole arc

**Behavior**
- `SetMode(mode ArcMode)` / `Mode() ArcMode`
- `SetChangeRate(rate uint32)` / `ChangeRate() uint32` — limits value units/second while dragging
- `SetKnobOffset(offset int32)` / `KnobOffset() int32`

**Data binding**
- `BindValue(subject *Subject) *Observer`

## Example

```go
package main

import (
	"fmt"

	"lvgl"
)

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "arc")

	arc := lvgl.NewArc(disp.ScreenActive())
	arc.SetRange(0, 100)
	arc.SetBgAngles(135, 45) // three-quarter circle
	arc.SetValue(30)
	arc.SetSize(150, 150)
	arc.Center()

	arc.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		fmt.Println("arc:", arc.Value())
	})

	lvgl.Run(disp)
}
```
