# SpanGroup

Wraps an `lv_spangroup` widget: a container of independently styled text runs ("spans") flowed together, e.g. for rich/mixed-style text within a single block.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewSpanGroup(parent *Obj) *SpanGroup

sg := lvgl.NewSpanGroup(disp.ScreenActive())
```

## Types & constants

- `SpanOverflow` — mirrors `lv_span_overflow_t`, how text longer than the group's area is handled.
  - `SpanOverflowClip` — text is clipped at the group's edge.
  - `SpanOverflowEllipsis` — text is truncated with an ellipsis.
- `SpanMode` — mirrors `lv_span_mode_t`, how the group's own size responds to its text content.
  - `SpanModeFixed` — the group's size doesn't change with its content.
  - `SpanModeExpand` — the group grows to fit its content, ignoring line breaks.
  - `SpanModeBreak` — the group wraps text within its set width.
- `Span` — wraps `lv_span_t`, a single styled text run within a `SpanGroup`. It does not embed `Obj` — it's a lightweight handle owned by the `SpanGroup` it was added to, created via `SpanGroup.AddSpan()`, not its own constructor.

## Methods

**Group layout**

- `SetAlign(align TextAlign)` — sets the horizontal alignment of the flowed text.
- `SetOverflow(overflow SpanOverflow)` — sets how text longer than the group's area is handled.
- `SetIndent(indent int32)` — sets the first-line indent, in pixels.
- `SetMode(mode SpanMode)` — sets how the group's own size responds to its text content.
- `SetMaxLines(lines int32)` — caps how many lines are shown (only relevant in `SpanModeBreak`).

**Span management**

- `AddSpan() *Span` — appends a new, empty span to the group.
- `DeleteSpan(s *Span)` — removes a span from the group.
- `Refresh()` — must be called after modifying spans for the changes to take effect (`lv_spangroup_refresh`).

**Span (per-run) methods**

- `(s *Span) SetText(text string)` — sets the span's text.
- `(s *Span) Text() string` — returns the span's current text.
- `(s *Span) SetStyle(style *Style)` — attaches a style to this span's text run.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "spangroup")

	sg := lvgl.NewSpanGroup(disp.ScreenActive())
	sg.SetSize(300, 100)
	sg.SetMode(lvgl.SpanModeBreak)
	sg.SetAlign(lvgl.TextAlignLeft)
	sg.SetIndent(10)

	bold := lvgl.NewStyle()
	bold.SetTextColor(lvgl.ColorHex(0xff8800))

	title := sg.AddSpan()
	title.SetText("Warning: ")
	title.SetStyle(bold)

	body := sg.AddSpan()
	body.SetText("disk space is low.")

	sg.Refresh()
	sg.Center()

	lvgl.Run(disp)
}
```

## Notes

`Span` is not a positionable widget on its own — it has no `Obj` embedding and no `New`-style constructor; it's only obtained via `SpanGroup.AddSpan()` and lives for as long as it's attached to its group (or until `DeleteSpan`). After adding, removing, or editing spans (text or style), call `SpanGroup.Refresh()` to re-flow and re-render the group.
