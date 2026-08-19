# ArcLabel

Wraps an `lv_arclabel` widget: text flowed along an arc.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewArcLabel(parent *Obj) *ArcLabel

al := lvgl.NewArcLabel(disp.ScreenActive())
```

## Types & constants

- `ArcLabelDir` — text flow direction: `ArcLabelDirClockwise`, `ArcLabelDirCounterClockwise`.
- `ArcLabelTextAlign` — alignment along/relative to the arc: `ArcLabelTextAlignDefault`, `ArcLabelTextAlignLeading`, `ArcLabelTextAlignCenter`, `ArcLabelTextAlignTrailing`.
- `ArcLabelOverflow` — how text longer than the arc is handled: `ArcLabelOverflowVisible`, `ArcLabelOverflowEllipsis`, `ArcLabelOverflowClip`.

## Methods

**Text**

- `SetText(text string)` — sets the label's text.
- `SetRecolor(enable bool)` / `Recolor() bool` — enables/reports inline `#color# text#` recoloring.

**Arc geometry**

- `SetAngleStart(start float32)` / `AngleStart() float32` — starting angle of the text arc, in degrees.
- `SetAngleSize(size float32)` / `AngleSize() float32` — angular length the text can span, in degrees.
- `TextAngle() float32` — the angular length the current text actually occupies.
- `SetRadius(radius uint32)` / `Radius() uint32` — radius of the text arc, in pixels.
- `SetCenterOffset(x, y uint32)` / `CenterOffset() (x, y uint32)` — offsets the arc's center point from the widget's own center, in pixels.
- `SetOffset(offset int32)` — offsets the text's starting position along the arc, in pixels.
- `SetDir(dir ArcLabelDir)` / `Dir() ArcLabelDir` — clockwise/counter-clockwise text flow.

**Alignment & overflow**

- `SetTextVerticalAlign(align ArcLabelTextAlign)` / `TextVerticalAlign() ArcLabelTextAlign` — alignment relative to the arc radius.
- `SetTextHorizontalAlign(align ArcLabelTextAlign)` / `TextHorizontalAlign() ArcLabelTextAlign` — alignment along the arc's length.
- `SetOverflow(overflow ArcLabelOverflow)` / `Overflow() ArcLabelOverflow` — how text longer than the arc is handled.
- `SetEndOverlap(overlap bool)` / `EndOverlap() bool` — allows/reports whether text can overlap itself if it wraps all the way around the arc.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "arc label")

	al := lvgl.NewArcLabel(disp.ScreenActive())
	al.SetText("Curved caption text")
	al.SetRadius(120)
	al.SetAngleStart(180)
	al.SetAngleSize(180)
	al.SetDir(lvgl.ArcLabelDirClockwise)
	al.SetTextHorizontalAlign(lvgl.ArcLabelTextAlignCenter)
	al.SetOverflow(lvgl.ArcLabelOverflowEllipsis)
	al.Center()

	lvgl.Run(disp)
}
```
