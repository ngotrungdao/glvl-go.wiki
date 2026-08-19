# Using lvgl-go as a Library

`lvgl-go` is a hand-written Go/cgo wrapper around [LVGL](https://lvgl.io/) 9.6, primarily targeting the **SDL2** display backend (a windowed app on a desktop). This page covers pulling it into a brand-new project, the build requirements, and a minimal working example. For a windowless, fullscreen target with no desktop environment at all — e.g. a headless Raspberry Pi — see [Display Drivers](Display-Drivers) instead.

## 1. Requirements

Because this is a cgo package wrapping a prebuilt C static library, there's real system setup beyond `go get` — it isn't a pure-Go module.

- **A prebuilt LVGL 9.6 static library and headers**, expected under `lvgl-c/install/` inside the module (built via CMake, or fetched as a CI artifact — see `scripts/fetch_lvgl_artifact.py` in the repo). If you vendor `lvgl-go` into your own project rather than depending on it as a module, you need this `lvgl-c/` directory alongside it; the paths are hard-coded via `${SRCDIR}`-relative `#cgo` directives in `cgo.go`.
- **SDL2** dev libraries (Fedora: `SDL2-devel`). The prebuilt `liblvgl.a` has an unresolved `SDL_Init` reference from its SDL driver object files, so `-lSDL2` must resolve at link time.
- **Wayland client dev libraries** — yes, even though this wrapper only calls the SDL2 driver's API: `wayland-client`, `wayland-cursor`, `wayland-egl`, `wayland-protocols`, `libxkbcommon` (Fedora: `wayland-devel`, `wayland-protocols-devel`, `libxkbcommon-devel`). This build has both the SDL2 and Wayland drivers compiled into the same static archive, and they cross-reference each other — linking without the Wayland libs fails with dozens of undefined `wl_proxy_*`/`xkb_*` symbols even though no Go code ever calls into the Wayland driver.
- **FreeType, libjpeg, libpng, libwebp** dev packages (Fedora: `freetype-devel`, `libjpeg-turbo-devel`, `libpng-devel`, `libwebp-devel`) — `liblvgl.a`'s image-decoder modules reference these unconditionally.
- A working **GLES/EGL** context at runtime: `LV_SDL_USE_EGL=1` in this build means the SDL window is created with the `SDL_WINDOW_OPENGL` flag regardless of anything else. This build now has `LV_USE_DRAW_SW=1` too (a CPU/software rasterizer is compiled in — confirmed via `nm liblvgl.a | grep lv_draw_sw_`), alongside `LV_USE_DRAW_NANOVG=1`/`LV_USE_OPENGLES=1` — both draw engines are compiled in together, not a software-instead-of-GPU swap, so a GLES/EGL context is still required to open the window regardless of which engine ends up doing a given draw at runtime.
- **Go 1.21+** (for `runtime/cgo.Handle`).
- Optional, only if you use those specific widgets: `gstreamer1-devel` + friends for `GStreamer`, `ffmpeg-free-devel` + friends for `FFmpeg` — see those widgets' own pages for the exact package/flag list.

## 2. Adding it to a new project

```bash
mkdir myapp && cd myapp
go mod init myapp
```

If `lvgl-go` is published as a module, add it normally:

```bash
go get github.com/ngotrungdao/glvl-go
```

If you're working from a local checkout instead (common while `lvgl-c/` is being built/fetched locally), point at it with a `replace` directive in `go.mod`:

```
module myapp

go 1.21

require lvgl v0.0.0

replace lvgl => /path/to/lvgl-go
```

## 3. Minimal example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()

	disp := lvgl.SDLWindowCreate(480, 320, "my app")
	if disp == nil {
		panic("failed to create SDL window")
	}

	label := lvgl.NewLabel(disp.ScreenActive())
	label.SetText("Hello!")
	label.Center()

	btn := lvgl.NewButton(disp.ScreenActive())
	btn.SetSize(120, 40)
	btn.SetPos(10, 10)
	btnLabel := lvgl.NewLabel(btn.Obj)
	btnLabel.SetText("Click me")
	btnLabel.Center()
	btn.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		label.SetText("Clicked!")
	})

	lvgl.Run(disp) // blocks, driving LVGL's tick/timer loop until the window closes
}
```

`lvgl.Run` drives LVGL's internal timer/tick loop until `disp.IsOpen()` goes false. See [Widget Basics](Widget-Basics) for the shared API every widget has (positioning, styling, events, `Delete()`), and the sidebar for every individual widget's page.

## 4. Build command

Nothing unusual — it's a normal `go build`/`go run`, cgo just needs to succeed:

```bash
go build .
# or, while developing:
go run .
```

If the link step fails looking for `-lSDL2` or Wayland symbols, see the Requirements section above — that's a missing system package, not a code problem. `go vet`/`gofmt` work as normal; `go test` may not, depending on your Go toolchain build (cgo-in-tests support varies) — the repo's own `example/headless` is a manual regression check for exactly that reason.

## 5. Memory ownership, quick version

- **Widgets** (`Obj` and everything embedding it) are owned by LVGL — call `Delete()` on the root of a subtree to free it and its children.
- **`Style`, `GridDsc`, `Subject`** are different: LVGL keeps a raw, non-refcounted pointer to their C memory, so they live on the C heap and need an explicit `Delete()` once detached from every object.
- Event and animation callbacks are cleaned up automatically when their object is deleted.

## 6. Window driver notes

`SDLWindowCreate` creates the window via LVGL's SDL2 driver. A few things worth knowing:

- `Display.Pointer()` / `Display.Keyboard()` create SDL's process-wide mouse/keyboard input devices (unlike some other LVGL display drivers, these aren't tied to one specific `*Display`).
- This build has `LV_SDL_DIRECT_EXIT=1`: closing the window via its own `[x]` button causes LVGL's SDL driver to call `exit(0)` directly from its internal event pump once the last window closes — your Go program's `Run()` loop never regains control for that path, so don't rely on code after `Run()` for cleanup in that case. `Display.Close()` (a programmatic close) doesn't have this problem.
- SDL2 itself may present through X11/XWayland rather than natively through Wayland depending on your system's SDL2 build (`sdl2-compat` in particular has its own heuristics here) — this is entirely outside the Go wrapper's control.

Want no window at all instead — a fullscreen app with no title bar, running directly on the display with no desktop environment present? That's a different driver, not an option on `Display`. See [Display Drivers](Display-Drivers).
