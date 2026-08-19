# Core Subsystems

Beyond the object model, events, styles, and layout covered elsewhere in this wiki, the wrapper covers several more LVGL subsystems. This page is the index for all of them.

## Timers

`core_timer.go` — `Timer` schedules a callback through LVGL's own timer loop (the same one `TimerHandler`/`Run` drives), so it's synchronized with rendering instead of running on an independent goroutine.

```go
t := lvgl.NewTimer(1000, func(t *lvgl.Timer) {
	fmt.Println("tick")
})
t.SetRepeatCount(5)
// ...
t.Pause()
t.Resume()
t.SetPeriod(500)
t.Delete()
```

Methods: `NewTimer(period uint32, fn func(*Timer)) *Timer`, `Pause()`, `Resume()`, `SetPeriod(ms uint32)`, `SetRepeatCount(count int32)` (negative = forever), `SetAutoDelete(enable bool)`, `Ready()` (fire on the next cycle regardless of elapsed time), `Reset()`, `Paused() bool`, `Delete()`.

**Two real gotchas, not hypothetical:**
- Unlike `Anim`, `lv_timer_t` has no "deleted" callback hook. If `SetAutoDelete` is left at its default (on) and `SetRepeatCount` is finite, LVGL deletes the underlying C timer itself with no notification back to Go — leaking the associated `cgo.Handle`. For a long-running or frequently created timer, prefer `SetAutoDelete(false)` + explicit `Delete()`.
- **Never call `Delete()` yourself from within the timer's own callback while `SetAutoDelete` is still on with a finite repeat count** — the two race, and this was observed to hang the process outright rather than crash cleanly.

Package-level: `TimerHandler() uint32` (runs due timers once, returns ms until the next one is due) and `TimerTimeToNext() uint32` (same "next due" calculation, without actually running anything).

## Animations

`core_anim.go` — `Anim` is a builder for an LVGL animation: interpolates a value from a start to an end over a duration, calling your callback on each step.

```go
a := lvgl.NewAnim()
a.SetValues(0, 100)
a.SetDuration(500)
a.SetPath(lvgl.AnimPathEaseOut)
a.SetExecCB(func(v int32) {
	obj.SetX(v)
})
a.SetCompletedCB(func() {
	fmt.Println("done")
})
a.Start()
```

Methods: `NewAnim() *Anim`, `SetValues(start, end int32)`, `SetDuration(ms uint32)`, `SetDelay(ms uint32)`, `SetPath(path AnimPath)`, `SetRepeatCount(count uint32)` (`lvgl.AnimRepeatInfinite` to loop forever), `SetExecCB(fn func(value int32))`, `SetCompletedCB(fn func())`, `Start()`.

`AnimPath` selects one of LVGL's built-in easing curves via a small C shim (cgo can't take the address of a named C function directly): `AnimPathLinear`, `AnimPathEaseIn`, `AnimPathEaseOut`, `AnimPathEaseInOut`, `AnimPathOvershoot`, `AnimPathBounce`, `AnimPathStep`.

Once `Start()` is called, LVGL owns and drives its own internal copy of the animation state — the `Anim` builder value itself can be discarded; its callbacks and cgo handle are cleaned up automatically once the animation completes or is deleted.

## Group + Indev

`core_group.go`/`core_indev.go` — keypad/encoder focus navigation (`Group`) and direct input-device access (`Indev`), for interfaces without a pointer/touch device, or for reading raw input state.

```go
g := lvgl.NewGroup()
g.AddObj(btn1.Obj)
g.AddObj(btn2.Obj)
g.SetWrap(true)

kb := disp.Keyboard() // SDL2 driver: see Using-lvgl-go-as-a-Library
kb.SetGroup(g)
```

**Group**: `NewGroup() *Group`, `Delete()`, `AddObj(o *Obj)`, `RemoveFromGroup(o *Obj)` (package-level), `RemoveAllObjs()`, `FocusObj(o *Obj)` (package-level), `FocusNext()`/`FocusPrev()`, `FocusFreeze(enable bool)`, `SetRefocusPolicy(policy GroupRefocusPolicy)` (`GroupRefocusPolicyNext`/`GroupRefocusPolicyPrev` — which neighbor gets focus if the focused object is removed/deleted), `SetEditing(edit bool)` (navigate vs. edit mode, relevant for sliders/rollers under encoder input), `SetWrap(enable bool)`, `Focused() *Obj`, `Editing() bool`, `Wrap() bool`, `ObjCount() uint32`, `ObjByIndex(index uint32) *Obj`. Package-level: `SetDefaultGroup(g *Group)` / `DefaultGroup() *Group` (new indevs attach here automatically), `GroupCount() uint32`.

**Indev**: obtained from a `Display` (`Pointer()`/`Keyboard()`, see [Using lvgl-go as a Library](Using-lvgl-go-as-a-Library)) or `lvgl.ActiveIndev()`. `Type() IndevType` (`IndevTypeNone`/`Pointer`/`Keypad`/`Button`/`Encoder`), `Enable(enable bool)`, `SetGroup(g *Group)` / `Group() *Group`, `SetCursor(cursor *Obj)`, `Point() Point`, `Key() uint32`, `ScrollDir() Dir`, `GestureDir() Dir`, `PressMoved() bool`, `Reset(obj *Obj)`, `ResetLongPress()`, `StopProcessing()`, `WaitRelease()`, `SetLongPressTime(ms uint16)`, `SetLongPressRepeatTime(ms uint16)`, `SetScrollLimit(pixels uint8)`, `SetCCW(enable bool)` / `CCW() bool` (rotary/encoder counter-clockwise processing).

This package doesn't wrap creating *custom* input device drivers — `Indev` values here always come from an existing driver.

## Observer/Subject data binding

`core_observer.go` — LVGL 9's reactive value type. A `Subject` holds an int, float, `Color`, or string value; anything can react to it changing, either via your own callback (`AddObserver`) or a widget's `BindValue`/`BindText`/`BindChecked` method (see the relevant widget's own page, and [Widget Basics](Widget-Basics)).

```go
count := lvgl.NewSubjectInt(0)
defer count.Delete()

count.AddObserver(func(s *lvgl.Subject) {
	fmt.Println("count is now", s.Int())
})

label := lvgl.NewLabel(disp.ScreenActive())
label.BindText(count, "Count: %d")

count.SetInt(5) // fires the observer above and updates the label
```

Constructors: `NewSubjectInt(initial int32)`, `NewSubjectFloat(initial float32)`, `NewSubjectColor(initial Color)`, `NewSubjectString(initial string, bufSize int)` (`bufSize` must fit the longest string ever stored, including the NUL terminator — LVGL keeps both current and previous value in buffers of this size).

Methods: `SetInt`/`Int`/`PreviousInt`, `SetFloat`, `SetColor`/`Color`/`PreviousColor`, `SetString`/`String`/`PreviousString`, `Notify()` (force-call every observer even if unchanged), `AddObserver(fn func(*Subject)) *Observer`, `Delete()`.

`Observer` (returned from `AddObserver` or any widget `Bind*` call) has one method: `Remove()`.

**`Subject` lives on the C heap, not the Go GC** — same rule as `Style`/`GridDsc`. Call `Delete()` once nothing observes or is bound to it anymore. A missed `Delete()` logs a one-time leak warning via a finalizer; it doesn't crash, but the C memory is leaked.

## Translation

`core_translation.go` — the read/use side of LVGL's translation subsystem: switching the active language and looking up tags in a translation pack registered elsewhere (registering packs themselves — `lv_translation_add_language` and the underlying `lv_translation_pack_t`/tag tables — isn't wrapped; that's normally built as static C data).

```go
lvgl.TranslationInit()
lvgl.SetLanguage("de")
greeting := lvgl.Translate("hello") // looks up "hello" in the active language
```

`TranslationInit()`, `TranslationDeinit()`, `SetLanguage(lang string)`, `Language() string`, `Translate(tag string) string` (returns `tag` unchanged if no translation is found).

## Filesystem

`core_fs.go` — read/write access through LVGL's own virtual filesystem layer (works with any path using a registered drive letter, e.g. `"A:/tmp/file.txt"` — this build has the stdio driver, `LV_USE_FS_STDIO`, enabled). Not related to Go's own `os.File` — `File` implements `io.Reader`/`io.Writer` so it's usable with Go's I/O helpers, but the underlying access goes through LVGL's C layer.

```go
if lvgl.IsFSReady('A') {
	f, err := lvgl.FSOpen("A:/data.txt", lvgl.FSModeRead)
	if err != nil {
		// ...
	}
	defer f.Close()

	buf := make([]byte, 1024)
	n, _ := f.Read(buf)
	_ = buf[:n]
}

// or, for a whole file at once:
data, err := lvgl.FSLoadToBuf("A:/data.txt")
```

`IsFSReady(letter byte) bool`. `File`: `FSOpen(path string, mode FSMode) (*File, error)` (`FSModeRead`/`FSModeWrite`, OR-able), `Read(buf []byte) (int, error)`, `Write(buf []byte) (int, error)`, `Seek(pos uint32, whence FSWhence) error` (`FSSeekSet`/`FSSeekCur`/`FSSeekEnd`), `Tell() (uint32, error)`, `Size() (uint32, error)`, `Close() error`. Package-level: `FSPathSize(path string) (uint32, error)`, `FSLoadToBuf(path string) ([]byte, error)`. `FSDir`: `FSDirOpen(path string) (*FSDir, error)`, `Read() (string, error)` (returns `""` once exhausted; directory entries are prefixed with `/`), `Close() error`.

Registering a *custom* FS driver (backing LVGL's virtual FS with your own storage) isn't wrapped — a separate, bigger API.
