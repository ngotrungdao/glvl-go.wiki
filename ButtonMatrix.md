# ButtonMatrix

Wraps an `lv_buttonmatrix` widget: a grid of buttons defined by a text map.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewButtonMatrix(parent *Obj) *ButtonMatrix

bm := lvgl.NewButtonMatrix(disp.ScreenActive())
```

## Types & constants

- `ButtonMatrixCtrl` — per-button control bit flags: `ButtonMatrixCtrlNone`, `ButtonMatrixCtrlHidden`, `ButtonMatrixCtrlNoRepeat`, `ButtonMatrixCtrlDisabled`, `ButtonMatrixCtrlCheckable`, `ButtonMatrixCtrlChecked`, `ButtonMatrixCtrlClickTrig`, `ButtonMatrixCtrlPopover`, `ButtonMatrixCtrlRecolor`.
- `ButtonMatrixWidth(w uint8) ButtonMatrixCtrl` — helper function that packs a button's relative width (1-15) within its row into control bits.

## Methods

**Layout**

- `SetMap(rows [][]string)` — sets the button matrix's layout: each row is a slice of button labels. LVGL keeps a live pointer to the map array rather than copying it (a well-known LVGL requirement), so this builds and pins a NUL-terminated C string array on the C heap, freeing the previous one on replacement.

**Per-button control**

- `SetButtonCtrl(btnID uint32, ctrl ButtonMatrixCtrl)` / `ClearButtonCtrl(btnID uint32, ctrl ButtonMatrixCtrl)` — set/clear control flags on a single button.
- `SetButtonCtrlAll(ctrl ButtonMatrixCtrl)` / `ClearButtonCtrlAll(ctrl ButtonMatrixCtrl)` — set/clear control flags on every button.
- `HasButtonCtrl(btnID uint32, ctrl ButtonMatrixCtrl) bool` — reports whether all the given control flags are set on a button.
- `SetButtonWidth(btnID, width uint32)` — sets a button's relative width within its row (1-15).

**Selection**

- `SetOneChecked(enable bool)` / `OneChecked() bool` — restricts the matrix to at most one checked button at a time (radio-button behavior), when buttons are checkable.
- `SelectedButton() uint32` — index of the last pressed/selected button.
- `ButtonText(btnID uint32) string` — text of the button at the given index.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "button matrix")

	bm := lvgl.NewButtonMatrix(disp.ScreenActive())
	bm.SetMap([][]string{
		{"1", "2", "3"},
		{"4", "5", "6"},
		{"0", "OK"},
	})
	bm.SetButtonCtrl(9, lvgl.ButtonMatrixCtrlCheckable) // "OK" button, index 9
	bm.SetOneChecked(true)
	bm.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		id := bm.SelectedButton()
		_ = bm.ButtonText(id)
	})
	bm.Center()

	lvgl.Run(disp)
}
```

## Notes

`SetMap` uses a Go-friendly `[][]string` API (a "\n" is appended after the last label in each row except the final row) instead of LVGL's raw flat C string array. The advanced `ctrl_map` array setter (bulk-setting every button's control bits at once) is not wrapped — use the per-button/all-button control methods above instead.
