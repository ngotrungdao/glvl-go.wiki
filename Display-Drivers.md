# Display Drivers: Windowed vs. Windowless

This package wraps two different LVGL display drivers, and they solve different problems — which one to use depends on whether you want an app that lives *inside* an existing desktop, or an app that *is* the entire screen.

| | `SDLWindowCreate` (windowed) | `DRMDisplayCreate` (windowless) |
|---|---|---|
| What it creates | An ordinary window on your desktop | Nothing — it takes over the physical display's own framebuffer directly |
| Needs | X11 or Wayland (a running desktop/compositor) | Nothing — no X11, Wayland, or SDL2 at all |
| Title bar / decorations | Yes, drawn by your window manager | **None, ever** — there's no window manager to draw them, by design |
| Typical use | Development on a desktop, an app that coexists with others | A dedicated kiosk/embedded UI, e.g. a Raspberry Pi with no desktop installed |
| Exclusivity | Any number of windows can coexist | Exclusive — fails if anything else (a compositor, another DRM client) already holds the display |
| Driver file | `display_sdl.go` | `display_drm.go` |

## Windowed (SDL2)

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "my app")

	label := lvgl.NewLabel(disp.ScreenActive())
	label.SetText("Hello!")
	label.Center()

	lvgl.Run(disp) // blocks until the window closes
}
```

This is what [Using lvgl-go as a Library](Using-lvgl-go-as-a-Library) and every widget page's example uses. See that page's "Window driver notes" section for SDL-specific behavior: `Display.IsOpen()`/`Close()`, `Pointer()`/`Keyboard()`, and the `LV_SDL_DIRECT_EXIT` exit-on-close quirk (closing the window can `exit(0)` the process directly, before your Go code regains control).

## Windowless (DRM/KMS)

For a genuinely headless target — no desktop environment at all — `display_drm.go` wraps `DRMDisplay`, backed by LVGL's native Linux DRM/KMS driver (`LV_USE_LINUX_DRM`). It talks straight to `/dev/dri/cardN` via DRM/KMS + GBM. There is no window, no title bar, and nothing to draw one even if there were — this is the literal opposite of `SDLWindowCreate`, not a borderless/fullscreen variant of it.

```go
package main

import (
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	"lvgl"
)

func main() {
	lvgl.Init()

	disp := lvgl.DRMDisplayCreate()
	path, err := lvgl.FindDRMDevicePath() // or a literal "/dev/dri/card0"
	if err != nil {
		fmt.Println("FindDRMDevicePath:", err)
		os.Exit(1)
	}
	if err := disp.SetFile(path, -1); err != nil { // -1: auto-select the connector
		fmt.Println("SetFile:", err)
		os.Exit(1)
	}

	label := lvgl.NewLabel(disp.ScreenActive())
	label.SetText("Hello from a headless Pi")
	label.Center()

	// No lvgl.Run() here -- it's typed to the SDL Display, and DRM has no
	// "window closed" event to key off anyway. Loop until killed instead.
	stop := make(chan os.Signal, 1)
	signal.Notify(stop, os.Interrupt, syscall.SIGTERM)

	for {
		select {
		case <-stop:
			return
		default:
		}
		lvgl.TimerHandler()
		time.Sleep(16 * time.Millisecond)
	}
}
```

The repo's `example/headless-drm` is the fuller runnable version of this — UI, evdev input wiring, and a signal-driven exit loop:

```
go run ./example/headless-drm                        # auto-detect the DRM device
go run ./example/headless-drm -device=/dev/dri/card1  # or pick one explicitly
go run -tags evdev ./example/headless-drm             # with real keyboard/touch input
```

### The auto-detect gotcha (confirmed on real hardware)

**On systems with more than one GPU, `FindDRMDevicePath` can pick a device with nothing plugged into it.** Confirmed while testing this: on a machine with both an Intel iGPU and a discrete AMD GPU, auto-detect grabbed the card with no connected output, failing with:

```
drm_device_init: Failed to find a suitable connector
```

Fix: check `/sys/class/drm/card*-*/status` for whichever `cardN-<connector>` says `connected`, then pass that card explicitly instead of relying on auto-detection:

```go
disp.SetFile("/dev/dri/card2", -1)
```

### The "already running" gotcha (also confirmed on real hardware)

DRM only allows one client to hold a GPU's display output at a time. If you try to run a `DRMDisplay` app from inside a live desktop session, the session's own compositor already holds it, and `SetFile` fails with:

```
drm_device_init: Failed to become DRM master
```

This is DRM correctly refusing a second client — not a bug. It confirms the device/connector selection is working right, it just can't grab a display something else already owns. To actually see it render, you need somewhere with nothing else holding the display: a bare VT (`Ctrl+Alt+F3`, log in, run it there — no compositor on that VT) if you're testing on a regular desktop machine, or genuinely headless hardware like a Raspberry Pi with no desktop environment installed at all.

### What isn't wrapped

Custom DRM mode selection (`lv_linux_drm_set_mode_cb`) isn't wrapped — its C callback signature has no `user_data` slot to carry a Go closure through, and the default behavior (select the connector's native/preferred mode) is what a fixed embedded panel wants anyway.

## Input for windowless targets: evdev

SDL2 (and X11/Wayland) bring their own input handling along for free. DRM doesn't — for a windowless target you need `indev_evdev.go`, which wraps `lv_evdev_*` to read `/dev/input/eventN` directly, no X11/Wayland/libinput involved.

**This file is gated behind the `evdev` build tag.** It needs `lvgl-c` built with `LV_USE_EVDEV=1` — build this package with `-tags evdev` once that's true for your `lvgl-c`:

```go
kb, err := lvgl.EvdevCreate(lvgl.IndevTypeKeypad, "/dev/input/event0")
```

Or auto-attach every device instead of hardcoding paths — this is what `example/headless-drm`'s `input_evdev.go` does:

```go
group := lvgl.NewGroup()
group.AddObj(someFocusableWidget)

lvgl.EvdevDiscoveryStart(func(indev *lvgl.Indev, kind lvgl.EvdevType) {
	if kind == lvgl.EvdevTypeKey {
		indev.SetGroup(group)
	}
})
```

See [Core Subsystems](Core-Subsystems) for `Group`/`Indev` in general.

## Architecture: the one gap that can't be worked around from Go

Everything above has been verified compiling and linking on x86-64. **A Raspberry Pi Zero 2W is ARM** — `lvgl-c`'s prebuilt libraries need to be rebuilt for `arm`/`arm64` before any of this runs there. Nothing in the Go wrapper code itself is architecture-specific; this is purely a "rebuild the C library for the target" step outside what this package can do on its own.
