# Barcode

Wraps an `lv_barcode` widget: renders a Code 128 barcode from encoded text.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewBarcode(parent *Obj) *Barcode

bc := lvgl.NewBarcode(disp.ScreenActive())
```

The widget has no default size: call `SetSize` (inherited from `Obj`) to give it a non-zero width/height before calling `Update`, or `Update` fails with a "buf_size"-related error.

## Types & constants

- `BarcodeEncoding` — which Code 128 variant to encode with: `BarcodeEncodingCode128GS1`, `BarcodeEncodingCode128Raw`.

## Methods

**Appearance**

- `SetDarkColor(c Color)` — color of the barcode's dark bars.
- `SetLightColor(c Color)` — color of the barcode's light bars.
- `SetScale(scale uint16)` / `Scale() uint16` — width multiplier of each bar.
- `SetDirection(dir Dir)` — whether bars run horizontally or vertically.
- `SetTiled(tiled bool)` — tiles the barcode to fill the widget's area.

**Encoding**

- `SetEncoding(enc BarcodeEncoding)` — which Code 128 variant to encode with.
- `Update(data string) error` — encodes the given text and (re)renders the barcode; returns an error if encoding fails (data too long or invalid for the selected encoding).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "barcode")

	bc := lvgl.NewBarcode(disp.ScreenActive())
	bc.SetSize(200, 100)
	bc.SetDarkColor(lvgl.ColorHex(0x000000))
	bc.SetLightColor(lvgl.ColorHex(0xffffff))
	bc.SetScale(2)
	if err := bc.Update("HELLO123"); err != nil {
		// handle encoding error
	}
	bc.Center()

	lvgl.Run(disp)
}
```

## Notes

Per the README's "Known limitations", Barcode (and QRCode) fail to render with this prebuilt `liblvgl.a`: LVGL logs `data size (...) is larger than max size (4096)` / `Failed to open image` at draw time, caused by `LV_CACHE_DEF_SIZE` being configured too small in the library build to hold a rendered barcode bitmap. This is a build-config issue in the prebuilt static library, not something the Go wrapper can work around — fixing it requires rebuilding LVGL with a larger `LV_CACHE_DEF_SIZE`.
