# TileView

Wraps an `lv_tileview` widget: a grid of full-size "tiles" the user swipes between, each tile addressed by a column/row coordinate and its own allowed swipe direction(s).

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewTileView(parent *Obj) *TileView

tv := lvgl.NewTileView(disp.ScreenActive())
```

## Methods

**Tiles**

- `AddTile(col, row uint8, dir Dir) *Obj` — adds a tile at the given column/row, allowing swiping in the given direction(s) (see `Dir*` constants in `core_dir.go`, e.g. `DirHor`). Returns the tile's content object, to which children should be added.

**Navigation**

- `SetTile(tile *Obj, animate bool)` — scrolls to the given tile object, optionally animating.
- `SetTileByIndex(col, row uint32, animate bool)` — scrolls to the tile at the given column/row, optionally animating.
- `TileActive() *Obj` — returns the currently visible tile.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "tileview")
	screen := disp.ScreenActive()

	tv := lvgl.NewTileView(screen)
	tile0 := tv.AddTile(0, 0, lvgl.DirRight)
	tile1 := tv.AddTile(1, 0, lvgl.DirLeft)

	label0 := lvgl.NewLabel(tile0)
	label0.SetText("Swipe right ->")
	label1 := lvgl.NewLabel(tile1)
	label1.SetText("<- Swipe left")

	tv.SetTileByIndex(0, 0, false)

	lvgl.Run(disp)
}
```

## Notes

Each tile declares its own allowed swipe direction(s) via the `dir` argument to `AddTile` (e.g. a tile on the left edge of the grid typically only allows `DirRight` so the user can't swipe past it) — this is LVGL's tile-based navigation model, distinct from `TabView`'s explicit tab bar.
