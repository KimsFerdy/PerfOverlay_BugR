# Changelog

## 1.3.1

* **Fix:** Stats keep updating while the game is paused with Set Game Paused, both in the stock overlay and in
  custom panels. Before this, pause menus and settings screens showed frozen VRAM, RAM and FPS values.

## 1.3

* **New:** PerformanceViewer Subsystem. Stats are collected per world automatically, so any widget can read them
  without PerformanceViewerHUD.
* **New:** Blueprint Library with 72 bindable nodes (40 Text, 32 Raw).
* **New:** On Stats Updated event, firing a few times per second, as an alternative to Event Tick.
* **New:** VRAM on Linux through Vulkan.
* **New:** System-wide and "other apps" VRAM on Windows.
* **New:** CPU core count, thread count, usage % and cores used.
* **New:** Perf Sparkline 02 (line or bar chart with optional grid).
* **New:** Get Health Label helper.
* **Breaking:** Perf Sparkline was renamed Perf Sparkline 01. Sparklines placed in older widgets need to be placed again.

## 1.2

* **New:** Primitives drawn, actor count and hitch count, with `Text_Primitives`, `Text_ActorCount` and `Text_Hitches`.
* **New:** Hitch Multiplier and Hitch Window Seconds settings.

## 1.1

* **New:** VRAM available, GPU name and vendor, Memory Pressure, VRAM sparkline, split number-only text slots,
  `Bar_MemoryPressure`.
* **Fix:** Android packaging error, more reliable VRAM reading, real RAM total on the RAM bar, bottleneck no longer
  flickers between CPU and GPU.

## 1.0

* First release: FPS, frame time, thread times, RAM, VRAM, draw calls, graphics API, battery, temperature, sparklines.
