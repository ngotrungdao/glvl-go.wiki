# Scale

Wraps an `lv_scale` widget: a ruler/gauge of tick marks and labels, often paired with an `Arc` or `Line` "needle" to build gauge-style UIs.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewScale(parent *Obj) *Scale

scale := lvgl.NewScale(disp.ScreenActive())
```

## Types & constants

- `ScaleMode` — mirrors `lv_scale_mode_t`, the scale's orientation/shape.
  - `ScaleModeHorizontalTop`, `ScaleModeHorizontalBottom` — horizontal ruler, ticks above/below the line.
  - `ScaleModeVerticalLeft`, `ScaleModeVerticalRight` — vertical ruler, ticks left/right of the line.
  - `ScaleModeRoundInner`, `ScaleModeRoundOuter` — circular gauge, ticks pointing inward/outward.
- `ScaleSection` — wraps `lv_scale_section_t`: a value sub-range of the scale that can be styled differently (e.g. a red "danger zone"). It does not embed `Obj` — it's a lightweight handle owned by the `Scale` it was added to, created via `Scale.AddSection()`.

## Methods

**Mode & range**

- `SetMode(mode ScaleMode)` — sets the scale's orientation/shape.
- `SetRange(min, max int32)` — sets the scale's min/max value range.
- `SetMinValue(min int32)` / `SetMaxValue(max int32)` — set the range endpoints individually.
- `RangeMinValue() int32` / `RangeMaxValue() int32` — return the current range endpoints.

**Ticks**

- `SetTotalTickCount(n uint32)` — sets how many ticks are drawn in total.
- `SetMajorTickEvery(n uint32)` — sets how often (every Nth tick) a major tick is drawn.
- `TotalTickCount() int32` / `MajorTickEvery() int32` — return the current tick counts.
- `SetDrawTicksOnTop(enable bool)` — enables/disables drawing ticks above section styling.
- `SetPostDraw(enable bool)` — enables/disables drawing the scale's ticks/labels after (on top of) its children, instead of before.

**Labels**

- `SetLabelShow(show bool)` — enables/disables tick value labels.
- `LabelShow() bool` — reports whether tick value labels are shown.

**Angle & rotation (round modes)**

- `SetAngleRange(degrees uint32)` — sets the angular span, in degrees, for round modes.
- `AngleRange() uint32` — returns the angular span.
- `SetRotation(rotation int32)` — rotates a round scale by the given degrees.
- `Rotation() int32` — returns the current rotation.

**Needles**

- `SetLineNeedleValue(needle *Line, length int32, value int32)` — points a `Line` widget's endpoint at the given value, as a needle of the given pixel length from the scale's pivot.
- `SetImageNeedleValue(needle *Image, value int32)` — rotates an `Image` widget around the scale's pivot to point at the given value.

**Sections**

- `AddSection() *ScaleSection` — adds a new, unstyled section (returns `nil` if creation fails).
- `SetSectionRange(sec *ScaleSection, min, max int32)` — sets a section's value sub-range.
- `SetSectionStyleMain(sec *ScaleSection, style *Style)` — style applied to the scale's main line within the section's range.
- `SetSectionStyleIndicator(sec *ScaleSection, style *Style)` — style applied to major ticks within the section's range.
- `SetSectionStyleItems(sec *ScaleSection, style *Style)` — style applied to minor ticks within the section's range.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "scale")

	scale := lvgl.NewScale(disp.ScreenActive())
	scale.SetMode(lvgl.ScaleModeRoundInner)
	scale.SetSize(200, 200)
	scale.SetRange(0, 100)
	scale.SetTotalTickCount(21)
	scale.SetMajorTickEvery(5)
	scale.SetLabelShow(true)
	scale.SetAngleRange(270)
	scale.SetRotation(135)

	danger := scale.AddSection()
	scale.SetSectionRange(danger, 80, 100)

	needle := lvgl.NewLine(scale.Obj)
	scale.SetLineNeedleValue(needle, 80, 62)
	scale.Center()

	lvgl.Run(disp)
}
```

## Notes

Tick configuration is two independent counts, not a single "step" value: `SetTotalTickCount` sets how many ticks are drawn in total, while `SetMajorTickEvery` sets the interval (every Nth tick) at which a tick is promoted to "major" (typically longer/labeled). `ScaleSection`s let you style a value sub-range's main line, major ticks, and minor ticks independently — useful for gauge zones like "normal"/"warning"/"danger" — and are owned by the `Scale`, with no separate `Delete()` of their own in this API.
