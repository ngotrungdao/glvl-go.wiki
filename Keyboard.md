# Keyboard

Wraps an `lv_keyboard` widget: an on-screen keyboard that types into a linked `TextArea`.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewKeyboard(parent *Obj) *Keyboard

kb := lvgl.NewKeyboard(disp.ScreenActive())
```

## Types & constants

- `KeyboardMode uint32` — mirrors `lv_keyboard_mode_t`, used by `SetMode`:
  - `KeyboardModeTextLower`
  - `KeyboardModeTextUpper`
  - `KeyboardModeSpecial`
  - `KeyboardModeNumber`

## Methods

**Linked text area**

- `SetTextArea(ta *TextArea)` — links the keyboard to the text area it types into.
- `TextArea() *Obj` — returns the linked text area, if any (as a base `*Obj`).

**Layout**

- `SetMode(mode KeyboardMode)` — switches between the lowercase/uppercase/special/number layouts.
- `SetPopovers(enable bool)` / `Popovers() bool` — enables/disables showing a popover with the pressed key's character while typing.

**Key state**

- `SelectedButton() uint32` — returns the index of the currently selected key.
- `ButtonText(btnID uint32) string` — returns the label text of the key at the given index.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "keyboard")
	screen := disp.ScreenActive()

	ta := lvgl.NewTextArea(screen)
	ta.SetSize(300, 40)
	ta.SetPos(20, 20)

	kb := lvgl.NewKeyboard(screen)
	kb.SetTextArea(ta)
	kb.SetMode(lvgl.KeyboardModeTextLower)
	kb.SetPopovers(true)

	lvgl.Run(disp)
}
```

## Notes

`Keyboard` is meant to be paired with a `TextArea`: call `SetTextArea` to link the two so key presses are typed into that text area. `TextArea()` returns the link back as a base `*Obj` rather than a `*TextArea`.
