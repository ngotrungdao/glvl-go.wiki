# Dropdown

Wraps an `lv_dropdown` widget: a closed field that shows a selected value and, when opened, presents a list of selectable text options.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewDropdown(parent *Obj) *Dropdown

dd := lvgl.NewDropdown(disp.ScreenActive())
```

## Types & constants

- `DropdownPosLast uint32` — pass to `AddOption` to insert the new option at the end of the list (`LV_DROPDOWN_POS_LAST`).

## Methods

**Options**

- `SetOptions(options string)` — sets the full list of selectable options, newline-separated.
- `AddOption(option string, pos uint32)` — inserts a single option at `pos` (or `DropdownPosLast` to append).
- `ClearOptions()` — removes all options.
- `Options() string` — returns the newline-separated option list.
- `OptionCount() uint32` — returns how many options there are.
- `OptionIndex(option string) int32` — returns the index of the given option text, or -1 if not found.

**Selection**

- `SetSelected(idx uint32)` — selects the option at the given index.
- `Selected() uint32` — returns the index of the currently selected option.
- `SelectedStr() string` — returns the text of the currently selected option.

**Appearance**

- `SetText(text string)` — sets fixed text shown on the closed dropdown, independent of the selected option; leave unset to show the selected option's text.
- `Text() string` — returns the fixed text set via `SetText`, if any.
- `SetSymbol(symbol string)` — sets the icon shown on the closed dropdown (e.g. an `LV_SYMBOL_*`/`Symbol*` constant), or `""` to remove it.
- `Symbol() string` — returns the icon set via `SetSymbol`, if any.
- `SetDir(dir Dir)` — sets which direction the option list opens in.
- `SetSelectedHighlight(enable bool)` — enables/disables highlighting the selected option in the open list.
- `SelectedHighlight() bool` — reports whether the selected option is highlighted.

**Popup list**

- `List() *Obj` — returns the popup list object shown while the dropdown is open.
- `Open()` — opens the option list.
- `Close()` — closes the option list.
- `IsOpen() bool` — reports whether the option list is currently open.

**Data binding**

- `BindValue(subject *Subject) *Observer` — links the dropdown's selected index to an int `Subject`.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "dropdown")
	screen := disp.ScreenActive()

	dd := lvgl.NewDropdown(screen)
	dd.SetOptions("Red\nGreen\nBlue")
	dd.AddOption("Yellow", lvgl.DropdownPosLast)
	dd.SetSelected(1)
	dd.SetPos(20, 20)

	dd.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		println("selected:", dd.SelectedStr())
	})

	lvgl.Run(disp)
}
```

## Notes

`SetOptions` takes a single newline-separated string, not a slice — each `\n`-delimited segment becomes one selectable option. Like `Image.SetSrcPath`, the string passed to `SetSymbol` is stored by LVGL as a raw pointer rather than copied, so the wrapper pins it on the C heap for the dropdown's lifetime and frees the previous one automatically when replaced.
