# TabView

Wraps an `lv_tabview` widget: a container with a bar of named tab buttons and a swipeable content area showing one tab's panel at a time.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewTabView(parent *Obj) *TabView

tv := lvgl.NewTabView(disp.ScreenActive())
```

## Methods

**Tabs**

- `AddTab(name string) *Obj` — adds a new tab with the given name and returns its content container, to which children should be added.
- `SetTabText(idx uint32, name string)` — renames a tab.
- `TabCount() uint32` — returns the number of tabs.
- `TabButton(idx int32) *Obj` — returns the tab bar button object at the given index.

**Active tab**

- `SetActive(idx uint32, animate bool)` — switches to the tab at the given index, optionally animating.
- `TabActive() uint32` — returns the index of the currently active tab.

**Layout**

- `SetTabBarPosition(dir Dir)` — sets which side of the tab view the tab bar sits on.
- `SetTabBarSize(size int32)` — sets the tab bar's thickness in pixels.

**Structure access**

- `Content() *Obj` — returns the container that holds all tab content panels.
- `TabBar() *Obj` — returns the tab bar object (holds the tab buttons).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "tabview")
	screen := disp.ScreenActive()

	tv := lvgl.NewTabView(screen)
	tv.SetTabBarPosition(lvgl.DirTop)
	tv.SetTabBarSize(40)

	tab1 := tv.AddTab("Home")
	label := lvgl.NewLabel(tab1)
	label.SetText("Welcome")

	tv.AddTab("Settings")
	tv.SetActive(0, true)

	tv.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		println("active tab:", tv.TabActive())
	})

	lvgl.Run(disp)
}
```
