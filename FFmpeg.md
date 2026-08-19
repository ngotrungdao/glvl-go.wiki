# FFmpeg

Wraps an `lv_ffmpeg_player` widget: decodes and plays a video (or image) file through FFmpeg, rendering frames into the widget like an `Image`. `FFmpegInit()` must be called once before `NewFFmpeg` (and before `FFmpegGetFrameNum`).

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewFFmpeg(parent *Obj) *FFmpeg

lvgl.FFmpegInit() // once, before creating any FFmpeg player
fp := lvgl.NewFFmpeg(disp.ScreenActive())
```

## Types & constants

- `FFmpegPlayerCmd uint32` — mirrors `lv_ffmpeg_player_cmd_t`, passed to `SetCmd`:
  - `FFmpegCmdStart` — start playback.
  - `FFmpegCmdStop` — stop playback.
  - `FFmpegCmdPause` — pause playback.
  - `FFmpegCmdResume` — resume paused playback.

## Package-level functions

- `FFmpegInit()` — registers LVGL's FFmpeg image decoder; call once before `FFmpegGetFrameNum`, `NewFFmpeg`, or opening an image path handled by the FFmpeg decoder.
- `FFmpegDeinit()` — unregisters LVGL's FFmpeg image decoder.
- `FFmpegGetFrameNum(path string) (int, error)` — returns the number of frames in the image or video file at `path` (requires `FFmpegInit` first).

## Methods

**Source**

- `SetSrc(path string) error` — sets the video file to play; returns an error if LVGL's `lv_ffmpeg_player_set_src` fails (bad path or unreadable file).

**Playback control**

- `SetCmd(cmd FFmpegPlayerCmd)` — starts, stops, pauses, or resumes playback.
- `SetAutoRestart(enable bool)` — sets whether the video automatically replays from the start once it finishes.
- `SetDecoder(decoderName string)` — selects the FFmpeg decoder to use by name (e.g. `"h264"`, `"hevc"`), overriding automatic decoder selection.

**Appearance**

- `SetInnerAlign(align ImageAlign)` — sets how the decoded frame is positioned/scaled within the player's object box (set via `SetSize`); the FFmpeg player is an `lv_image` subclass at the C level, so this reuses `Image`'s `ImageAlign` type (e.g. `ImageAlignContain` for letterboxed fit, `ImageAlignStretch` to fill ignoring aspect ratio).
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
	lvgl.FFmpegInit()

	path := os.Args[1]
	n, err := lvgl.FFmpegGetFrameNum(path)
	if err != nil {
		fmt.Println("FFmpegGetFrameNum failed:", err)
		os.Exit(1)
	}
	fmt.Println("frame count:", n)

	disp := lvgl.SDLWindowCreate(480, 360, "ffmpeg")
	screen := disp.ScreenActive()

	fp := lvgl.NewFFmpeg(screen)
	fp.SetSize(400, 300)
	fp.SetPos(10, 40)
	fp.SetInnerAlign(lvgl.ImageAlignContain)

	if err := fp.SetSrc(path); err != nil {
		fmt.Println("SetSrc failed:", err)
		os.Exit(1)
	}
	fp.SetAutoRestart(false)
	fp.SetCmd(lvgl.FFmpegCmdStart)

	lvgl.Run(disp)
}
```

## Notes

- `FFmpeg` needs `ffmpeg-free-devel` (Fedora; pulls in `libavformat-free-devel`/`libavcodec-free-devel`/`libavutil-free-devel`/`libswscale-free-devel`, no RPM Fusion needed) — `-lavformat -lavcodec -lavutil -lswscale` are added to `cgo.go`'s LDFLAGS accordingly.
- **Non-square video**: an older pass of this project's docs claimed non-square video reliably fails with a width/height-transpose decode error in LVGL's `lv_ffmpeg.c`. Re-tested live in this session against the current `lvgl-c` build (both a synthetic 320×240 clip and the real 432×240 `birds.mp4` sample) — it did **not** reproduce; both played through cleanly with no decode errors logged. Treat the old "non-square always fails" claim as unconfirmed/possibly stale rather than current fact; if you hit it, it's worth re-isolating rather than assuming it's inherent.
- **Playback smoothness**: video played through this widget was observed stuttering in this session. Instrumented measurement of the Go-side play loop (iteration timing and `TimerHandler()` call duration, sampled across 3000+ iterations) showed no stalls at all — average loop-iteration gap matched the intended sleep almost exactly, and the slowest single `TimerHandler()` call over an entire ~50s video was under 3ms. So the stutter is not caused by the Go wrapper, cgo call overhead, or CPU/GPU exhaustion (confirmed GPU-accelerated, ~5% CPU). It traced to the window's presentation path instead: SDL2 on that system was going through XWayland (`sdl2-compat`'s own heuristics forced X11 even with `SDL_VIDEODRIVER=wayland` set), and the resulting XWayland→compositor recomposite hop is the suspected source — outside this wrapper's control.
- The wrapper exposes no getter for the video's frame rate (`lv_ffmpeg.h` has no public accessor for it) — an app driving its own timing loop has to assume/estimate an fps rather than read it from the widget.
