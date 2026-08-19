# Label

Wraps `lv_label` — LVGL's plain text display widget, with support for long-text handling (wrap/scroll/clip/dots), inline recoloring, text selection highlighting, and reactive text binding.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewLabel(parent *Obj) *Label

label := lvgl.NewLabel(disp.ScreenActive())
```

## Types & constants

`LabelLongMode` controls what happens when text doesn't fit the label's size (`SetLongMode`):

- `LabelLongModeWrap` — wrap onto multiple lines
- `LabelLongModeDots` — truncate with `...`
- `LabelLongModeScroll` — scroll back and forth
- `LabelLongModeScrollCircular` — scroll continuously in one direction
- `LabelLongModeClip` — clip without any indicator

## Methods

**Text**
- `SetText(text string)` / `Text() string`
- `SetRecolor(enable bool)` / `Recolor() bool` — enables inline `` `#color# text#` `` markup
- `SetLongMode(mode LabelLongMode)`
- `SetMaxLines(lines int32)` / `MaxLines() int32` — 0 means unlimited

**Text selection** (needs `LV_LABEL_TEXT_SELECTION` enabled in the underlying `lv_conf`)
- `SetTextSelectionStart(index uint32)` / `TextSelectionStart() uint32`
- `SetTextSelectionEnd(index uint32)` / `TextSelectionEnd() uint32`

**Data binding**
- `BindText(subject *Subject, fmt string) *Observer` — links the label's text to a `Subject`; `fmt` is a printf-style format string with one verb (e.g. `"%d%%"`), or `""` to use the subject's value directly (only meaningful for a string `Subject`).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "label")
	screen := disp.ScreenActive()

	label := lvgl.NewLabel(screen)
	label.SetLongMode(lvgl.LabelLongModeDots)
	label.SetWidth(200)
	label.SetText("This is a long line of text that will be truncated with dots.")
	label.Center()

	// or, reactively:
	subject := lvgl.NewSubjectInt(0)
	defer subject.Delete()
	countLabel := lvgl.NewLabel(screen)
	countLabel.SetPos(0, 40)
	countLabel.BindText(subject, "Count: %d")

	lvgl.Run(disp)
}
```
