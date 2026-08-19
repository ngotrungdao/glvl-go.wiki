# Roller

Wraps an `lv_roller` widget: a scrollable, spinner-style picker that shows a small window of a longer list of text options, snapping to one selected option.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewRoller(parent *Obj) *Roller

roller := lvgl.NewRoller(disp.ScreenActive())
```

## Types & constants

- `RollerMode` — mirrors `lv_roller_mode_t`.
  - `RollerModeNormal` — the roller stops at the first/last option.
  - `RollerModeInfinite` — the option list wraps around continuously.

## Methods

**Options**

- `SetOptions(options string, mode RollerMode)` — sets the list of selectable options, newline-separated. The C string is pinned on the C heap for as long as it's current, and the previous one (if any) is freed on replacement.
- `Options() string` — returns the newline-separated option list.
- `OptionCount() uint32` — returns how many options there are.

**Selection**

- `SetSelected(idx uint32, animate bool)` — selects the option at the given index.
- `Selected() uint32` — returns the index of the currently selected option.
- `SelectedStr() string` — returns the text of the currently selected option.

**Display**

- `SetVisibleRowCount(count uint32)` — sets how many rows are shown at once.

**Data binding**

- `BindValue(subject *Subject) *Observer` — links the roller's selected index to an int `Subject` (see `core_observer.go`).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "roller")

	roller := lvgl.NewRoller(disp.ScreenActive())
	roller.SetOptions("Small\nMedium\nLarge\nX-Large", lvgl.RollerModeNormal)
	roller.SetVisibleRowCount(3)
	roller.SetSelected(1, true)
	roller.Center()

	roller.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		_ = roller.SelectedStr()
	})

	lvgl.Run(disp)
}
```

## Notes

Options passed to `SetOptions` are a single newline-separated string (`"Small\nMedium\nLarge"`), not a Go slice — one option per line.
