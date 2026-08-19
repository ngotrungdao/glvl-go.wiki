# Spinner

Wraps an `lv_spinner` widget: an indeterminate loading indicator, drawn as a continuously rotating arc.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewSpinner(parent *Obj) *Spinner

sp := lvgl.NewSpinner(disp.ScreenActive())
```

## Methods

**Animation**

- `SetAnimDuration(ms uint32)` — sets how long, in milliseconds, one full rotation takes.
- `AnimDuration() uint32` — returns the current rotation duration, in milliseconds.
- `SetArcSweep(degrees uint32)` — sets the angular length, in degrees, of the spinning arc.
- `ArcSweep() uint32` — returns the current arc sweep, in degrees.
- `SetAnimParams(durationMs, sweepDegrees uint32)` — sets rotation duration and arc sweep together in one call.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "spinner")
	screen := disp.ScreenActive()

	sp := lvgl.NewSpinner(screen)
	sp.SetAnimParams(1000, 90)
	sp.SetSize(50, 50)
	sp.Center()

	lvgl.Run(disp)
}
```

## Notes

`Spinner` is typically used as a loading/busy indicator: create it while an operation is in progress and `Delete()` it (via the shared `Obj` API) once the operation completes — it has no notion of "done" on its own, it just spins continuously based on `SetAnimDuration`/`SetArcSweep`.
