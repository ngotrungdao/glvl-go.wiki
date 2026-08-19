# Switch

Wraps `lv_switch` — an on/off toggle, visually a sliding switch rather than a checkbox.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewSwitch(parent *Obj) *Switch

sw := lvgl.NewSwitch(disp.ScreenActive())
```

## Methods

- `On() bool` — shorthand for `sw.HasState(lvgl.StateChecked)`

## Example

```go
package main

import (
	"fmt"

	"lvgl"
)

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "switch")

	sw := lvgl.NewSwitch(disp.ScreenActive())
	sw.Center()

	sw.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		fmt.Println("switch on:", sw.On())
	})

	lvgl.Run(disp)
}
```

## Notes

Like `Checkbox`, there's no dedicated setter — toggle it programmatically via the shared `Obj` state methods (`AddState`/`RemoveState(lvgl.StateChecked)`, see [Widget Basics](Widget-Basics)), or bind it to a `Subject` with `BindChecked` (defined on the base `Obj`).
