# Button

Wraps `lv_button`. It has no dedicated API beyond the base `Obj` — the typical pattern is creating a child (usually a `Label`) inside it and listening for `EventClicked`.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewButton(parent *Obj) *Button

btn := lvgl.NewButton(disp.ScreenActive())
```

## Methods

None beyond the shared `Obj` API — see [Widget Basics](Widget-Basics).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "button")

	btn := lvgl.NewButton(disp.ScreenActive())
	btn.SetSize(120, 40)
	btn.Center()

	label := lvgl.NewLabel(btn.Obj)
	label.SetText("Click me")
	label.Center()

	btn.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		label.SetText("Clicked!")
	})

	lvgl.Run(disp)
}
```

## Notes

Since `Button` has no widget-specific setters/getters, its whole "API" is really: create it, put a `Label` (or `Image`, etc.) inside it as a child, position/style it via the shared `Obj` methods, and react to `lvgl.EventClicked`.
