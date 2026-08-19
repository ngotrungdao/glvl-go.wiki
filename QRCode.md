# QRCode

Wraps an `lv_qrcode` widget: renders a square QR code encoding arbitrary text data.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewQRCode(parent *Obj) *QRCode

qr := lvgl.NewQRCode(disp.ScreenActive())
```

Configure size and colors with `SetSize`/`SetDarkColor`/`SetLightColor` before calling `SetData`.

## Methods

**Appearance**

- `SetSize(size int32)` — sets the QR code's width/height in pixels (it's always square).
- `SetDarkColor(c Color)` — sets the color of the dark modules.
- `SetLightColor(c Color)` — sets the color of the light modules.
- `SetQuietZone(enable bool)` — enables/disables the light-colored border LVGL adds around the QR code by default.

**Data**

- `SetData(data string)` — encodes the given text and (re)renders the QR code.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "qrcode")

	qr := lvgl.NewQRCode(disp.ScreenActive())
	qr.SetSize(150)
	qr.SetDarkColor(lvgl.ColorBlack())
	qr.SetLightColor(lvgl.ColorWhite())
	qr.SetQuietZone(true)
	qr.SetData("https://lvgl.io/")
	qr.Center()

	lvgl.Run(disp)
}
```

## Notes

**Known to fail to render with this project's prebuilt `liblvgl.a`.** LVGL logs `data size (...) is larger than max size (4096)` / `Failed to open image` at draw time. This is `LV_CACHE_DEF_SIZE` being configured too small in the prebuilt library to hold a rendered QR bitmap — a build-config issue in the prebuilt static library, not something this Go wrapper (or your calling code) can work around. Fixing it means rebuilding LVGL with a larger `LV_CACHE_DEF_SIZE`. By contrast, vector-drawn widgets like `Line` are unaffected since they don't go through the image cache.
