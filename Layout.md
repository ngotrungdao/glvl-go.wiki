# Layout

LVGL has two layout systems, both wrapped as methods on the shared `Obj` base (see [Widget Basics](Widget-Basics)) — set one on a container object and it arranges that object's children automatically, the same way CSS Flexbox/Grid do. Defined in `layouts_flex.go` and `layouts_grid.go`.

## Flex

```go
container.SetFlexFlow(flow FlexFlow)
container.SetFlexAlign(mainPlace, crossPlace, trackCrossPlace FlexAlign)
child.SetFlexGrow(grow uint8)
```

- **`SetFlexFlow`** turns on flex layout for `container` and sets its direction:
  - `FlexFlowRow` / `FlexFlowColumn` — single line, no wrapping
  - `FlexFlowRowWrap` / `FlexFlowColumnWrap` — wraps onto multiple lines/tracks once it runs out of space
  - `FlexFlowRowReverse` / `FlexFlowColumnReverse` — reversed order
  - `FlexFlowRowWrapReverse` / `FlexFlowColumnWrapReverse` — wrapping and reversed

- **`SetFlexAlign`** takes three `FlexAlign` values: how children are placed along the main axis, the cross axis, and (when wrapping) across tracks. Options: `FlexAlignStart`, `FlexAlignEnd`, `FlexAlignCenter`, `FlexAlignSpaceEvenly`, `FlexAlignSpaceAround`, `FlexAlignSpaceBetween`.

- **`SetFlexGrow`**, called on a *child* (not the container), makes it grow to fill extra space along the main axis, proportional to its siblings' grow values — same idea as CSS `flex-grow`.

### Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "flex layout")

	row := lvgl.NewObj(disp.ScreenActive())
	row.SetSize(300, 60)
	row.Center()
	row.SetFlexFlow(lvgl.FlexFlowRow)
	row.SetFlexAlign(lvgl.FlexAlignSpaceBetween, lvgl.FlexAlignCenter, lvgl.FlexAlignCenter)

	for i := 0; i < 3; i++ {
		btn := lvgl.NewButton(row.Obj)
		btn.SetSize(60, 40)
	}

	// make the middle button take up any extra space:
	row.Child(1).SetFlexGrow(1)

	lvgl.Run(disp)
}
```

(`lvgl_go`'s prebuilt example `example/gallery` and `example/gallery2` use flex layouts extensively — see the repo for larger real examples.)

## Grid

```go
cols := lvgl.NewGridDsc(100, lvgl.Fr(1), lvgl.GridContent)
rows := lvgl.NewGridDsc(40, 40)
container.SetGridDscArray(cols, rows)
container.SetGridAlign(colAlign, rowAlign GridAlign)

child.SetGridCell(colAlign GridAlign, colPos, colSpan int32, rowAlign GridAlign, rowPos, rowSpan int32)
```

- **`GridDsc`** is a column or row track-size array. Build one with `NewGridDsc(tracks ...int32)`, where each track is one of:
  - a plain pixel size (e.g. `100`)
  - `lvgl.Pct(x)` — a percentage of available space
  - `lvgl.Fr(x)` — a "fractional unit" track (like CSS Grid's `fr`): gets `x` parts of whatever space is left after fixed/percentage tracks are subtracted
  - `lvgl.GridContent` — sized to fit its content

  `NewGridDsc` automatically appends LVGL's required terminator, so just pass the tracks.

  **`GridDsc` lives on the C heap, not the Go GC** — same rule as `Style`/`Subject` (see [Using lvgl-go as a Library](Using-lvgl-go-as-a-Library)). Call `Delete()` once it's no longer attached to any object via `SetGridDscArray`.

- **`SetGridDscArray(cols, rows *GridDsc)`** turns on grid layout for the container with the given column/row tracks. The `Obj` keeps a Go-level reference to `cols`/`rows` (so they aren't GC'd while in use), but does *not* take ownership — you're still responsible for calling `Delete()` on them yourself once the container stops using them.

- **`SetGridAlign(columnAlign, rowAlign GridAlign)`** aligns the whole grid within the container if it doesn't exactly fill it.

- **`SetGridCell`**, called on a *child*, places it at a specific column/row position and span, with independent alignment per axis. `GridAlign` options: `GridAlignStart`, `GridAlignCenter`, `GridAlignEnd`, `GridAlignStretch`, `GridAlignSpaceEvenly`, `GridAlignSpaceAround`, `GridAlignSpaceBetween`.

### Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "grid layout")

	cols := lvgl.NewGridDsc(100, lvgl.Fr(1))
	rows := lvgl.NewGridDsc(40, 40, 40)
	defer cols.Delete()
	defer rows.Delete()

	grid := lvgl.NewObj(disp.ScreenActive())
	grid.SetSize(300, 150)
	grid.Center()
	grid.SetGridDscArray(cols, rows)

	label := lvgl.NewLabel(grid.Obj)
	label.SetText("Name:")
	label.SetGridCell(lvgl.GridAlignStart, 0, 1, lvgl.GridAlignCenter, 0, 1)

	input := lvgl.NewTextArea(grid.Obj)
	input.SetGridCell(lvgl.GridAlignStretch, 1, 1, lvgl.GridAlignCenter, 0, 1)

	lvgl.Run(disp)
}
```

## Sizing helpers

Both layouts (and plain absolute positioning) can use these coordinate helpers wherever a width/height/position is expected:

- `lvgl.Pct(x int32) int32` — `x` percent of the parent's size.
- `lvgl.SizeContent` — size the object to fit its content (`LV_SIZE_CONTENT`).
- `lvgl.CoordMax` — the largest plain coordinate LVGL accepts.

```go
obj.SetWidth(lvgl.Pct(50))
obj.SetHeight(lvgl.SizeContent)
```
