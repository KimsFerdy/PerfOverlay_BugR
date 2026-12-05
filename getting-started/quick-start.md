# Quick Start (5 Minutes)

This gets the stock overlay on screen: FPS, thread times, memory and a live FPS graph.

## 1. Make the Overlay Widget

Create a **Widget Blueprint** (Right-click > User Interface > Widget Blueprint). In the picker, choose
**PerfOverlayWidget** as the parent class.

Already have a widget? Open it and use **File > Reparent Blueprint > PerfOverlayWidget**.

![Creating the overlay widget](../docs-assets/quickstart-create-widget.gif)

## 2. Add Named TextBlocks

Drop a few **TextBlocks** into the widget and rename them exactly like this:

* `Text_FPS`
* `Text_FrameTime`
* `Text_Bottleneck`
* `Text_VRAM`
* `Text_RAM`

That's all the wiring there is. The names are how the plugin finds them. Any name you don't use is skipped.
The full list is on [The Stock Overlay](../panels/stock-overlay.md).

![Naming the TextBlocks](../docs-assets/quickstart-names.gif)

## 3. Add a Graph (Optional)

Search the Palette for **Perf Sparkline 01**, drop it in and rename it `Sparkline_FPS`.

## 4. Make a HUD

Create a **Blueprint Class** with **PerformanceViewerHUD** as its parent. Open it and set **Overlay Widget Class**
to the widget from step 1. Set **Target FPS** to the frame rate you're aiming for (default 60).

## 5. Use the HUD

Open your **GameMode** (or **World Settings > GameMode Override**) and set **HUD Class** to your new HUD.

## 6. Press Play

The overlay appears and fills itself in every frame.

![Overlay running](../docs-assets/quickstart-play.gif)

## Already Have a HUD?

You don't have to use PerformanceViewerHUD. Any widget can read the stats directly:

* Bind a TextBlock to a stat in two clicks: [Bind Any Text to a Stat](../panels/bind-to-any-text.md)
* Update on a timer without Event Tick: [On Stats Updated](../panels/on-stats-updated.md)

## Next

* [Core Concepts](core-concepts.md) explains where the data comes from.
* [Graphics Settings Panel](../recipes/graphics-settings-panel.md) shows GPU and VRAM in an options menu.
