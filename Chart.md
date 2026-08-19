# Chart

Wraps an `lv_chart` widget: plots one or more data series as a line, curve, bar, stacked, or scatter chart, with optional crosshair cursors.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewChart(parent *Obj) *Chart

chart := lvgl.NewChart(disp.ScreenActive())
```

## Types & constants

- `ChartType` — how series data is rendered: `ChartTypeNone`, `ChartTypeLine`, `ChartTypeCurve`, `ChartTypeBar`, `ChartTypeStacked`, `ChartTypeScatter`.
- `ChartAxis` — which axis a series/range applies to: `ChartAxisPrimaryY`, `ChartAxisSecondaryY`, `ChartAxisPrimaryX`, `ChartAxisSecondaryX`.
- `ChartUpdateMode` — how new points are added: `ChartUpdateModeShift` (shifts old points out), `ChartUpdateModeCircular` (overwrites circularly).
- `ChartSeries` — wraps `lv_chart_series_t`. Owned by the `Chart` it was added to; there's no separate `Delete` — use `Chart.RemoveSeries` instead.
- `ChartCursor` — wraps `lv_chart_cursor_t`. Owned by the `Chart` it was added to; there's no separate `Delete` — use `Chart.RemoveCursor` instead.

## Methods

**Chart setup**

- `SetType(t ChartType)` — sets how series data is rendered.
- `SetPointCount(n uint32)` / `PointCount() uint32` — number of data points each series holds.
- `SetAxisRange(axis ChartAxis, min, max int32)` — sets the min/max value range for the given axis.
- `SetUpdateMode(mode ChartUpdateMode)` — whether new points shift old ones out or overwrite circularly.
- `SetDivLineCount(hor, ver uint32)` — number of horizontal/vertical division lines.
- `Refresh()` — forces the chart to redraw from current data.
- `PressedPoint() uint32` — index of the point currently under the press/cursor, or an LVGL-internal "not found" sentinel.

**Series**

- `AddSeries(color Color, axis ChartAxis) *ChartSeries` — adds a new data series.
- `RemoveSeries(s *ChartSeries)` — removes a data series.
- `HideSeries(s *ChartSeries, hide bool)` — shows/hides a series without removing it.
- `SetSeriesColor(s *ChartSeries, color Color)` / `SeriesColor(s *ChartSeries) Color` — get/set a series' color.
- `SetAllValues(s *ChartSeries, value int32)` — sets every point in a series to the same value.
- `SetNextValue(s *ChartSeries, value int32)` — appends a value, shifting/overwriting per the update mode.
- `SetNextValue2(s *ChartSeries, x, y int32)` — appends an (x, y) point pair, for `ChartTypeScatter` series.
- `SetSeriesValueByID(s *ChartSeries, id uint32, value int32)` — sets a single point's value by index.
- `SetSeriesValues(s *ChartSeries, values []int32)` — replaces all of a series' point values at once; `len(values)` should match `PointCount`.

**Cursors**

- `AddCursor(color Color, dir Dir) *ChartCursor` — adds a crosshair cursor, free to move along the given direction(s) (`DirHor`/`DirVer`/`DirAll`).
- `RemoveCursor(cur *ChartCursor)` — removes a cursor.
- `SetCursorPos(cur *ChartCursor, pos Point)` — moves a cursor to a pixel position within the chart.
- `SetCursorPoint(cur *ChartCursor, s *ChartSeries, id uint32)` — snaps a cursor to a specific data point of a series.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "chart")

	chart := lvgl.NewChart(disp.ScreenActive())
	chart.SetSize(300, 200)
	chart.SetType(lvgl.ChartTypeLine)
	chart.SetPointCount(10)
	chart.SetAxisRange(lvgl.ChartAxisPrimaryY, 0, 100)

	series := chart.AddSeries(lvgl.ColorHex(0x00aaff), lvgl.ChartAxisPrimaryY)
	chart.SetSeriesValues(series, []int32{10, 40, 25, 60, 80, 30, 55, 20, 90, 45})

	cursor := chart.AddCursor(lvgl.ColorHex(0xff0000), lvgl.DirAll)
	chart.SetCursorPoint(cursor, series, 3)

	chart.Center()

	lvgl.Run(disp)
}
```

## Notes

`ChartSeries` and `ChartCursor` are not independently constructible widgets — they're handles owned by the `Chart` that created them via `AddSeries`/`AddCursor`, and are freed via `RemoveSeries`/`RemoveCursor` rather than their own `Delete` method.
