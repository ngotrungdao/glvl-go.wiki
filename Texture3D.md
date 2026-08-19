# Texture3D

Wraps an `lv_3dtexture` widget: displays an OpenGL texture that the host application has already rendered elsewhere. This package does not manage an OpenGL context or create textures — LVGL only needs the numeric texture handle (e.g. from a `glGenTextures`/`glTexImage2D` call made through whatever Go OpenGL binding the host app uses).

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewTexture3D(parent *Obj) *Texture3D

t := lvgl.NewTexture3D(disp.ScreenActive())
```

Set the object's size to match the texture with `SetSize` (inherited from `Obj`).

## Methods

**Texture source**

- `SetSrc(textureID uint32)` — sets the OpenGL texture handle to display.
- `SetFlip(hFlip, vFlip bool)` — flips the texture horizontally/vertically when drawn (OpenGL textures are often upside-down relative to LVGL's coordinate system).

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "3d texture")

	// textureID would come from a Go OpenGL binding rendering into an FBO/texture.
	var textureID uint32 = renderSceneToTexture()

	tex := lvgl.NewTexture3D(disp.ScreenActive())
	tex.SetSize(320, 240)
	tex.SetSrc(textureID)
	tex.SetFlip(false, true)
	tex.Center()

	lvgl.Run(disp)
}
```

## Notes

This widget doesn't render anything itself: it displays a texture the host app renders via its own OpenGL binding elsewhere, and LVGL just draws the finished texture through its own renderer. No GL context or texture creation happens inside this package.
