# GStreamer

Wraps an `lv_gstreamer` widget: plays audio/video through a GStreamer pipeline, rendering video frames into the widget like an `Image`.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewGStreamer(parent *Obj) *GStreamer

gs := lvgl.NewGStreamer(disp.ScreenActive())
```

## Types & constants

- `GStreamerState uint32` — mirrors `lv_gstreamer_state_t`, returned by `State()`:
  - `GStreamerStateNull`
  - `GStreamerStateReady`
  - `GStreamerStatePaused`
  - `GStreamerStatePlaying`

- Factory/property string pairs (reimplemented from LVGL's `LV_GSTREAMER_FACTORY_*`/`LV_GSTREAMER_PROPERTY_*` macros, since cgo can't reach `#define` string constants) — pass a matching pair together to `SetSrc`:
  - `GStreamerFactoryURIDecode` / `GStreamerPropertyURIDecode` (`"uridecodebin"` / `"uri"`)
  - `GStreamerFactoryFile` / `GStreamerPropertyFile` (`"filesrc"` / `"location"`)
  - `GStreamerFactoryHTTP` / `GStreamerPropertyHTTP` (`"souphttpsrc"` / `"location"`)
  - `GStreamerFactoryHTTPS` / `GStreamerPropertyHTTPS` (`"souphttpsrc"` / `"location"`)
  - `GStreamerFactoryV4L2Camera` / `GStreamerPropertyV4L2Camera` (`"v4l2src"` / `"device"`)
  - `GStreamerFactoryAlsaAudio` / `GStreamerPropertyAlsaAudio` (`"alsasrc"` / `"device"`)
  - `GStreamerFactoryPulseAudio` / `GStreamerPropertyPulseAudio` (`"pulsesrc"` / `"device"`)
  - `GStreamerFactoryTestAudio` (`"audiotestsrc"`)
  - `GStreamerFactoryTestVideo` (`"videotestsrc"`) — see Notes below, avoid this one
  - `GStreamerFactoryApp` (`"appsrc"`)

## Methods

**Source**

- `SetSrc(factoryName, property, source string) error` — configures the pipeline's source element. `factoryName`/`property` are typically one of the `GStreamerFactory*`/`GStreamerProperty*` pairs above (`property` may be `""` to create the source without setting a property); `source` is the property's value (e.g. a file path or URI). Returns an error if `lv_gstreamer_set_src` fails.

**Playback control**

- `Play()` — starts/resumes playback.
- `Pause()` — pauses playback.
- `Stop()` — stops playback.
- `SetPosition(ms uint32)` — seeks to the given position, in milliseconds.
- `SetRate(rate uint32)` — sets playback speed: 256 = 1x, 128 = 0.5x, 512 = 2x, etc.
- `SetVolume(volume uint8)` — sets playback volume, 0-100 (values above 100 are clamped).

**Status**

- `State() GStreamerState` — returns the pipeline's current state.
- `Duration() uint32` — returns the stream's total duration, in milliseconds.
- `Position() uint32` — returns the current playback position, in milliseconds.
- `Volume() uint8` — returns the current playback volume.

**Appearance**

- `SetInnerAlign(align ImageAlign)` — sets how the decoded video frame is positioned/scaled within the widget's own object box (set via `SetSize`); GStreamer is an `lv_image` subclass at the C level, so this reuses `Image`'s `ImageAlign` type (e.g. `ImageAlignContain` for letterboxed fit).
- `InnerAlign() ImageAlign` — returns the current inner alignment mode.

## Example

```go
package main

import (
	"fmt"
	"os"

	"lvgl"
)

func main() {
	lvgl.Init()
	path := os.Args[1]

	disp := lvgl.SDLWindowCreate(480, 360, "gstreamer")
	screen := disp.ScreenActive()

	gs := lvgl.NewGStreamer(screen)
	gs.SetSize(400, 300)
	gs.SetPos(10, 40)
	gs.SetInnerAlign(lvgl.ImageAlignContain)

	if err := gs.SetSrc(lvgl.GStreamerFactoryFile, lvgl.GStreamerPropertyFile, path); err != nil {
		fmt.Println("SetSrc failed:", err)
		os.Exit(1)
	}
	gs.Play()

	lvgl.Run(disp)
}
```

## Notes

- `GStreamer` needs extra system libraries beyond what the rest of the wrapper requires: `gstreamer1-devel`, `gstreamer1-plugins-base-devel`, and `glib2-devel` (Fedora names) — `-lgstvideo-1.0 -lgstbase-1.0 -lgstreamer-1.0 -lgobject-2.0 -lglib-2.0` are added to `cgo.go`'s LDFLAGS accordingly (get the flags for your own system via `pkg-config --libs gstreamer-1.0 gstreamer-video-1.0`).
- **Known bug**: `GStreamer.Play()` hangs indefinitely specifically for a `GStreamerFactoryTestVideo` (`videotestsrc`) source. This is confirmed not a general GStreamer/widget problem — playing a real video file (`GStreamerFactoryFile`) works correctly end-to-end, including state/position/duration polling reaching `GStreamerStatePlaying` with advancing values. The `videotestsrc`-specific hang wasn't narrowed down further (suspected caps negotiation quirk between `videotestsrc`'s raw output and the widget's internal `videoconvert → appsink` chain). Avoid `videotestsrc` as a source; real file/URI sources are fine.
