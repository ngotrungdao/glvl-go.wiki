# Widget Basics

Every widget type in this wrapper (`Label`, `Button`, `Slider`, ...) is a Go struct that embeds `*Obj`:

```go
type Label struct{ *Obj }
```

That means every widget automatically gets every method below for free, on top of whatever is specific to that widget (documented on its own page). This page exists so individual widget pages don't have to repeat the same list 37 times.

## Creating and destroying

Every widget has a `NewXxx(parent *Obj) *Xxx` constructor that creates it as a child of `parent` (any `*Obj`, including `disp.ScreenActive()`):

```go
label := lvgl.NewLabel(disp.ScreenActive())
btn := lvgl.NewButton(label.Parent())
```

`Obj` (and therefore every widget) is owned by LVGL, not the Go GC. Call `Delete()` to free it and all of its children:

```go
btn.Delete()
```

Other methods:

- `Clean()` — deletes all children of an object, without deleting the object itself.
- `Same(other *Obj) bool` — reports whether two `*Obj` values wrap the same underlying LVGL object.

## Positioning and size

```go
obj.SetPos(10, 20)
obj.SetSize(100, 40)
obj.SetWidth(100)
obj.SetHeight(40)
obj.Center()
obj.SetAlign(lvgl.AlignTopMid)
obj.AlignTo(otherObj, lvgl.AlignOutBottomMid, 0, 10)
obj.AlignObj(lvgl.AlignCenter, 0, 0)

x := obj.X()
y := obj.Y()
w := obj.Width()
h := obj.Height()
```

## Hierarchy

```go
parent := obj.Parent()
screen := obj.Screen()
n := obj.ChildCount()
child := obj.Child(0)
```

## State

LVGL widgets track a bitmask of states (pressed, checked, focused, disabled, ...):

```go
obj.AddState(lvgl.StateChecked)
obj.RemoveState(lvgl.StateChecked)
if obj.HasState(lvgl.StateChecked) {
    // ...
}
```

(`Checkbox.Checked()` and `Switch.On()` are just `HasState(lvgl.StateChecked)` under the hood.)

## Scrolling

```go
obj.SetScrollDir(lvgl.DirVer)
obj.SetScrollbarMode(lvgl.ScrollbarModeAuto)
obj.ScrollTo(0, 100, true)   // animate=true
obj.ScrollBy(0, 20, true)
obj.ScrollToView(true)
isScrolling := obj.IsScrolling()
```

See `core_scroll.go` for the full scroll API (snapping, bounded scroll, recursive scroll-into-view, etc.).

## Styling

Styles are separate C-heap objects (`lvgl.NewStyle()`), applied to one or more objects via `AddStyle`:

```go
s := lvgl.NewStyle()
s.SetBgColor(lvgl.ColorHex(0x2b2f3a))
s.SetRadius(8)
obj.AddStyle(s, lvgl.Selector(lvgl.PartMain))
// ... later, once detached from every object:
s.Delete()
```

`obj.RemoveStyle(s, sel)` and `obj.RemoveStyleAll()` detach styles again. A `Style` isn't GC-managed either — see [Using lvgl-go as a Library](Using-lvgl-go-as-a-Library) for the full memory-ownership rules, or `core_style.go`/`core_style_obj.go` for the ~120 individual style property setters (colors, borders, layout, transforms, transitions, ...).

Widgets also directly expose `SetStyleXxx(value, selector)` shortcuts for common properties without needing a standalone `Style` object — e.g. `obj.SetStyleBgColor(...)`, `obj.SetStyleTextFont(...)`.

## Events

```go
btn.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
    target := e.Target()
    code := e.Code()
    // ...
})
```

`EventCode` covers clicks, press/release, scrolling, gestures, focus, value-changed, and the widget lifecycle (`EventCreate`, `EventDelete`, `EventScreenLoaded`, ...). Event callbacks registered on an object are automatically released when LVGL deletes that object — no manual cleanup needed.

## Data binding

Several widgets (`Slider`, `Bar`, `Arc`, `Roller`, `SpinBox`, `Dropdown`, `Label`, `Checkbox`/`Switch` via `Obj`) have a `BindValue`/`BindText`/`BindChecked` method that wires them directly to a `Subject` — LVGL's reactive value type — with no manual event plumbing:

```go
subject := lvgl.NewSubjectInt(0)
slider.BindValue(subject)
label.BindText(subject, "%d%%")
```

See each widget's own page for whether it supports binding, and `core_observer.go` for `Subject` itself.
