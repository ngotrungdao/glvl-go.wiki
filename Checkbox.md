# Checkbox

Wraps `lv_checkbox` — a labeled checkbox toggle.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewCheckbox(parent *Obj) *Checkbox

cb := lvgl.NewCheckbox(disp.ScreenActive())
```

## Methods

- `SetText(text string)` / `Text() string`
- `Checked() bool` — shorthand for `cb.HasState(lvgl.StateChecked)`

## Example

```go
package main

import (
	"fmt"

	"lvgl"
)

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "checkbox")

	cb := lvgl.NewCheckbox(disp.ScreenActive())
	cb.SetText("Enable notifications")
	cb.Center()

	cb.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		fmt.Println("checked:", cb.Checked())
	})

	lvgl.Run(disp)
}
```

## Notes

There's no `SetChecked`/toggle setter on `Checkbox` itself — use the shared `Obj` state methods (`AddState(lvgl.StateChecked)` / `RemoveState(lvgl.StateChecked)`, see [Widget Basics](Widget-Basics)) to set it programmatically. `Checkbox` also has a `BindChecked`-style binding available via the base `Obj` API for wiring it to a `Subject`.
