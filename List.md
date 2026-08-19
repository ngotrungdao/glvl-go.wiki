# List

Wraps an `lv_list` widget: a scrollable container of non-interactive text entries (e.g. section headers) and clickable buttons (optionally with an icon), used to build simple list UIs.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewList(parent *Obj) *List

list := lvgl.NewList(disp.ScreenActive())
```

## Methods

**Entries**

- `AddText(text string) *Obj` — adds a non-interactive text entry, e.g. a section header.
- `AddButton(icon, text string) *Obj` — adds a clickable button entry with an optional icon (a symbol string, e.g. an `LV_SYMBOL_*`-style constant, or `""` for none) and text.

**Button text**

- `ButtonText(btn *Obj) string` — returns a list button's text.
- `SetButtonText(btn *Obj, text string)` — changes a list button's text.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "list")

	list := lvgl.NewList(disp.ScreenActive())
	list.SetSize(200, 300)

	list.AddText("Settings")
	wifi := list.AddButton(lvgl.SymbolWifi, "Wi-Fi")
	list.AddButton(lvgl.SymbolBluetooth, "Bluetooth")
	list.SetButtonText(wifi, "Wi-Fi (connected)")

	lvgl.Run(disp)
}
```

## Notes

`lv_list` is deprecated upstream in favor of building the same layout from a flex column (a container with `SetFlexFlow(FlexFlowColumn)`). This wrapper still exposes `List` since it works and remains the simplest option, but prefer the flex-column approach for new code.

`AddButton`'s icon string is passed to LVGL as an image source, which stores the pointer rather than copying it. Since `AddButton` has no natural point to free it later, a non-empty icon string is intentionally never freed — a small, bounded leak per call, traded for correctness.
