# Calendar

Wraps an `lv_calendar` widget: a month-view calendar with a "today" marker, a shown month/year, and optional highlighted dates.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewCalendar(parent *Obj) *Calendar

cal := lvgl.NewCalendar(disp.ScreenActive())
```

## Types & constants

- `CalendarDate` — a plain `{Year uint16; Month, Day uint8}` struct (Month is 1-12, Day is 1-31) used by the date-related methods below.

## Methods

**"Today" marker**

- `SetTodayDate(year, month, day uint32)` — marks the given date as "today".
- `SetTodayYear(year uint32)` / `SetTodayMonth(month uint32)` / `SetTodayDay(day uint32)` — set a single component of "today".
- `TodayDate() CalendarDate` — returns the date currently marked as "today".

**Shown month**

- `SetMonthShown(year, month uint32)` — sets which year/month is currently displayed.
- `SetShownYear(year uint32)` / `SetShownMonth(month uint32)` — set a single component of the displayed month.
- `ShowedDate() CalendarDate` — returns the year/month currently displayed.

**Highlighted dates**

- `SetHighlightedDates(dates []CalendarDate)` — sets the list of dates to highlight (e.g. dates with events); pass `nil` to clear. LVGL keeps a pointer to this array rather than copying it, so it's pinned on the C heap like `Style`/`GridDsc` and freed automatically on replacement or on `Delete`.

**Interaction**

- `PressedDate() (date CalendarDate, ok bool)` — the date the user last pressed, if any.

**Header addons**

- `AddHeaderArrow() *Obj` — adds a header with previous/next month arrow buttons.
- `AddHeaderDropdown() *Obj` — adds a header with dropdowns to pick the year/month directly.

**Internals**

- `BtnMatrix() *Obj` — returns the internal button matrix used to draw the day grid.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "calendar")

	cal := lvgl.NewCalendar(disp.ScreenActive())
	cal.SetTodayDate(2026, 8, 19)
	cal.SetMonthShown(2026, 8)
	cal.SetHighlightedDates([]lvgl.CalendarDate{
		{Year: 2026, Month: 8, Day: 25},
		{Year: 2026, Month: 8, Day: 31},
	})
	cal.AddHeaderDropdown()
	cal.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		if d, ok := cal.PressedDate(); ok {
			_ = d
		}
	})
	cal.SetSize(300, 300)
	cal.Center()

	lvgl.Run(disp)
}
```

## Notes

`lv_calendar_header_arrow.h` and `lv_calendar_header_dropdown.h` are wrapped here as `AddHeaderArrow()`/`AddHeaderDropdown()` addon methods rather than as separate widget types, since they extend an existing calendar rather than being standalone widgets — both return the generic `*Obj` for the created header. There's no separate `Delete` for just the highlighted dates array; call `SetHighlightedDates(nil)` to clear and free it, or it's freed when the `Calendar` itself is deleted.
