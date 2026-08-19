# lvgl-go

A hand-written Go/cgo wrapper around [LVGL](https://lvgl.io/) 9.6, with both a windowed (SDL2) and a windowless (DRM/KMS, for headless embedded targets) display backend. It covers the core object model, the event system, styles, flex/grid layout, animation, and 37 widgets — a broad, practical wrapper, not a complete 1:1 binding of LVGL's ~216 headers.

## Start here

- **[Using lvgl-go as a Library](Using-lvgl-go-as-a-Library)** — requirements, adding it to a new project, a minimal working example, and the build command.
- **[Display Drivers](Display-Drivers)** — windowed (SDL2) vs. windowless (DRM/KMS): which one to use and how to set each up, including two gotchas confirmed on real multi-GPU hardware.
- **[Widget Basics](Widget-Basics)** — the shared API every widget gets for free (positioning, styling, events, memory ownership, data binding), so individual widget pages don't repeat it 37 times.
- **[Layout](Layout)** — Flex and Grid, LVGL's two container layout systems.
- **[Core Subsystems](Core-Subsystems)** — Timers, Animations, Group/Indev focus navigation, Observer/Subject data binding, Translation, and the virtual Filesystem layer.

## Widgets

See the sidebar for the full list, grouped by category. Every widget page follows the same shape: constructor, any widget-specific types/constants, methods grouped by purpose, a runnable example, and notes for anything unusual (missing upstream features, known bugs, extra system dependencies).

## Project docs

The repo's own [README](https://github.com/ngotrungdao/glvl-go/blob/main/README.md) covers things this wiki doesn't duplicate: the exact file-layout convention (`core_*.go`, `widgets_*.go`, ...), the C-heap memory-pinning rules for `Style`/`GridDsc`/`Subject`/image-source strings, and a "Known limitations" section for build-specific quirks (rendering backend, a few widgets that don't render correctly with the current prebuilt library, etc.).
