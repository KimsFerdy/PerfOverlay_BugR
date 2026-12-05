# PerformanceViewer

**A live performance HUD for Unreal Engine 5, plus every stat behind it ready to drop into your own UI.**

![PerformanceViewer overlay](docs-assets/hero-overlay.gif)

Unreal's `stat unit` and `stat fps` are fine for a quick check, but they're debug text. You can't style them,
players never see them, and they don't fit in a settings menu.

PerformanceViewer collects FPS, thread times, GPU, VRAM, RAM, CPU, hitches and device stats every frame, then
hands them to you however you want them. Use the stock overlay, bind a TextBlock straight to a stat, or build a
full graphics settings screen with live VRAM bars. You don't write any collection code.

## What PerformanceViewer Does

* **Tracks 30+ stats every frame:** FPS, frame time, game/render/GPU thread times, CPU usage, RAM, VRAM (your
  game's own and system-wide), draw calls, hitches, GPU name, graphics API, battery and temperature.
* **Tells you what's wrong, not just numbers:**
  * **FPS Health** compares FPS against your target (Good / Warning / Critical).
  * **Bottleneck** says whether you're CPU or GPU bound.
  * **Memory Pressure** warns you before mobile devices kill your app for running out of memory.
* **Comes with an overlay that fills itself in.** Name a TextBlock `Text_FPS` and it just works.
* **Gives you 72 bindable Blueprint nodes** for your own panels. Click **Bind** on any Text and pick a stat.
* **Includes two sparkline widgets** for live graphs: a health-colored one and a plain line/bar chart.
* **Keeps working while the game is paused**, so pause menus and settings screens show live values.

## Who This Is For

* Developers who want a clean in-game perf HUD for testing on real devices, especially mobile.
* Games that show GPU and VRAM info to players in their graphics settings.
* Anyone who wants stats in their own UMG design rather than the engine's debug text.

## Where to Start

New here? Read **[Installation](getting-started/installation.md)**, then
**[Quick Start](getting-started/quick-start.md)**. You'll have an overlay on screen in about 5 minutes.

Building a graphics settings menu? Jump to
**[Graphics Settings Panel](recipes/graphics-settings-panel.md)**.

Seeing `N/A`? Check **[Troubleshooting](advanced/troubleshooting.md)** first.

## Supported Engines

UE 5.2, 5.3, 5.4, 5.5, 5.6, 5.7 and 5.8. Runs on Windows, Mac, Linux, Android and iOS. See
[Platform Support](advanced/platform-support.md) for which stats each platform has.
