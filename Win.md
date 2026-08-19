# Win

Wraps an `lv_win` widget: window chrome with a header bar (title + buttons) and a content area.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewWin(parent *Obj) *Win

win := lvgl.NewWin(disp.ScreenActive())
```

## Methods

**Header**

- `AddTitle(text string) *Obj` — adds a title label to the window's header.
- `AddButton(icon string, btnWidth int32) *Obj` — adds a button (e.g. a symbol icon) to the window's header, `btnWidth` pixels wide.
- `Header() *Obj` — returns the window's header container.

**Content**

- `Content() *Obj` — returns the window's content container, to which children should be added.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "win")
	screen := disp.ScreenActive()

	win := lvgl.NewWin(screen)
	win.AddTitle("My Window")
	closeBtn := win.AddButton(lvgl.SymbolClose, 40)
	closeBtn.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		win.Delete()
	})

	body := win.Content()
	label := lvgl.NewLabel(body)
	label.SetText("Window content goes here")

	lvgl.Run(disp)
}
```

## Notes

`lv_win` is deprecated upstream in favor of building the same layout from a flex column (`SetFlexFlow(FlexFlowColumn)`); this wrapper still exposes it as `Win` since it works and remains the simplest option, but prefer a flex-column container for new code. Like `Image.SetSrcPath`, the `icon` string passed to `AddButton` is handed to LVGL as an image source pointer rather than copied, and since `AddButton` has no natural point to free it later, that string is intentionally never freed — a small, bounded leak traded for correctness.
