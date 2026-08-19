# Led

Wraps an `lv_led` widget: a colored circle with adjustable brightness.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewLed(parent *Obj) *Led

led := lvgl.NewLed(disp.ScreenActive())
```

## Methods

**Color**

- `SetColor(c Color)` / `Color() Color` — the LED's color.

**Brightness / state**

- `SetBrightness(b uint8)` / `Brightness() uint8` — brightness, 0 (off) to 255 (max).
- `On()` — sets the LED to full brightness.
- `Off()` — turns the LED off.
- `Toggle()` — switches the LED between on and off.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "led")
	screen := disp.ScreenActive()

	led := lvgl.NewLed(screen)
	led.SetColor(lvgl.ColorHex(0xff0000))
	led.SetBrightness(200)
	led.Center()

	led.AddEventCB(lvgl.EventClicked, func(e *lvgl.Event) {
		led.Toggle()
	})

	lvgl.Run(disp)
}
```
