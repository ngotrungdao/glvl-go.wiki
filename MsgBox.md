# MsgBox

Wraps an `lv_msgbox` widget: a modal-style message box built compositionally — create it, then add a title, header buttons, body text, and footer buttons as needed.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewMsgBox(parent *Obj) *MsgBox

mb := lvgl.NewMsgBox(disp.ScreenActive())
```

## Methods

**Header**

- `AddTitle(title string) *Obj` — adds a title to the message box's header.
- `AddCloseButton() *Obj` — adds a close ("X") button to the header.
- `AddHeaderButton(icon string) *Obj` — adds an icon-only button (e.g. a `Symbol*` constant) to the header.
- `Header() *Obj` — returns the header container.
- `Title() *Obj` — returns the title label.

**Content**

- `AddText(text string) *Obj` — adds a paragraph of body text.
- `Content() *Obj` — returns the body content container.

**Footer**

- `AddFooterButton(text string) *Obj` — adds a labeled button to the footer.
- `Footer() *Obj` — returns the footer container.

**Closing**

- `Close()` — closes and deletes the message box immediately.
- `CloseAsync()` — schedules the message box to close on the next event-loop iteration; safe to call from within one of its own event callbacks.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "msgbox")

	mb := lvgl.NewMsgBox(disp.ScreenActive())
	mb.AddTitle("Confirm")
	mb.AddCloseButton()
	mb.AddText("Are you sure you want to continue?")
	ok := mb.AddFooterButton("OK")
	ok.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		mb.CloseAsync()
	})
	mb.Center()

	lvgl.Run(disp)
}
```

## Notes

`AddHeaderButton`'s icon string is stored by LVGL as a pointer, not copied. Since a message box can have multiple header buttons, each icon string is intentionally never freed — a small, bounded leak per call, traded for correctness (the same pattern used by `List.AddButton`).
