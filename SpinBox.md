# SpinBox

Wraps an `lv_spinbox` widget: a numeric input with a fixed digit format, a value range, and stepping via `StepNext`/`StepPrev` (typically driven by +/- buttons or an encoder).

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewSpinBox(parent *Obj) *SpinBox

sb := lvgl.NewSpinBox(disp.ScreenActive())
```

## Methods

**Value**

- `SetValue(v int32)` — sets the numeric value.
- `Value() int32` — returns the current numeric value.

**Range**

- `SetRange(min, max int32)` — sets the min/max value range in one call.
- `SetMinValue(min int32)` — sets the minimum value.
- `SetMaxValue(max int32)` — sets the maximum value.
- `MinValue() int32` — returns the minimum value.
- `MaxValue() int32` — returns the maximum value.
- `SetRollover(enable bool)` — enables/disables wrapping from max back to min (and vice versa) when stepping past the range.
- `Rollover() bool` — reports whether rollover is enabled.

**Digit format**

- `SetDigitFormat(digitCount, sepPos uint32)` — sets the total digit count and the decimal separator's position from the right (0 = no decimal point) in one call.
- `SetDigitCount(count uint32)` — sets the total number of digits shown.
- `DigitCount() uint32` — returns the total number of digits shown.
- `SetDecPointPos(pos uint32)` — sets the decimal separator's position from the right.
- `DecPointPos() uint32` — returns the decimal separator's position.
- `SetCursorPos(pos uint32)` — moves the cursor to the given digit position.
- `SetDigitStepDirection(dir Dir)` — sets which direction (left/right) the cursor moves after a `StepNext`/`StepPrev`.

**Stepping**

- `SetStep(step uint32)` — sets how much `StepNext`/`StepPrev` change the value by.
- `Step() int32` — returns the current step amount.
- `StepNext()` — increments the value by one step.
- `StepPrev()` — decrements the value by one step.

**Data binding**

- `BindValue(subject *Subject) *Observer` — links the spinbox's value to an int `Subject`.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "spinbox")
	screen := disp.ScreenActive()

	sb := lvgl.NewSpinBox(screen)
	sb.SetDigitFormat(4, 2) // e.g. "12.34"
	sb.SetRange(-1000, 1000)
	sb.SetStep(1)
	sb.SetValue(0)
	sb.Center()

	sb.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		println("value:", sb.Value())
	})

	lvgl.Run(disp)
}
```

## Notes

The digit format (`SetDigitFormat`/`SetDigitCount`/`SetDecPointPos`) controls how many digits are displayed and where the decimal point sits, independently of `SetRange`, which controls the underlying integer bounds — set both to get a sensible display (e.g. 4 digits with the separator 2 from the right displays values like `12.34`, so `SetRange` should be given in the same hundredths units).
