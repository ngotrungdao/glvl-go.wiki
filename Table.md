# Table

Wraps an `lv_table` widget: a grid of text cells addressed by row and column, with per-cell control flags (e.g. merging, text cropping) and cell selection.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewTable(parent *Obj) *Table

tbl := lvgl.NewTable(disp.ScreenActive())
```

## Types & constants

- `TableCellCtrl uint32` — mirrors `lv_table_cell_ctrl_t` control bits, passed to `SetCellCtrl`/`ClearCellCtrl`/`HasCellCtrl`.
  - `TableCellCtrlNone` — no control flags.
  - `TableCellCtrlMergeRight` — merges this cell visually with the one to its right.
  - `TableCellCtrlTextCrop` — crops overflowing cell text instead of letting it spill out.

## Methods

**Size**

- `SetRowCount(n uint32)` — sets the number of rows.
- `SetColumnCount(n uint32)` — sets the number of columns.
- `RowCount() uint32` — returns the number of rows.
- `ColumnCount() uint32` — returns the number of columns.
- `SetColumnWidth(col uint32, w int32)` — sets a column's pixel width.
- `ColumnWidth(col uint32) int32` — returns a column's pixel width.

**Cell content**

- `SetCellValue(row, col uint32, text string)` — sets a cell's text.
- `CellValue(row, col uint32) string` — returns a cell's text.

**Cell control flags**

- `SetCellCtrl(row, col uint32, ctrl TableCellCtrl)` — sets control flags on a cell.
- `ClearCellCtrl(row, col uint32, ctrl TableCellCtrl)` — clears control flags on a cell.
- `HasCellCtrl(row, col uint32, ctrl TableCellCtrl) bool` — reports whether all the given control flags are set on a cell.

**Selection**

- `SetSelectedCell(row, col uint16)` — selects a cell (for keyboard/encoder navigation and `EventValueChanged` reporting).
- `SelectedCell() (row, col uint32)` — returns the currently selected cell's row/column.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "table")
	screen := disp.ScreenActive()

	tbl := lvgl.NewTable(screen)
	tbl.SetRowCount(3)
	tbl.SetColumnCount(2)
	tbl.SetColumnWidth(0, 120)
	tbl.SetColumnWidth(1, 120)
	tbl.SetCellValue(0, 0, "Name")
	tbl.SetCellValue(0, 1, "Score")
	tbl.SetCellCtrl(0, 0, lvgl.TableCellCtrlTextCrop)
	tbl.Center()

	tbl.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		row, col := tbl.SelectedCell()
		println("selected:", row, col)
	})

	lvgl.Run(disp)
}
```

## Notes

Cells are addressed by `(row, col)` throughout the API — `SetRowCount`/`SetColumnCount` must be set before (or resized alongside) writing cell values, since cell addressing is bounds-dependent on the current row/column counts. Note the row/col parameter width is inconsistent across the API: most methods take `uint32`, but `SetSelectedCell` takes `uint16`.
