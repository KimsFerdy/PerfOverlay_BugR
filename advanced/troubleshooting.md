# Troubleshooting

## The overlay doesn't appear

* Check your GameMode's **HUD Class** is your PerformanceViewerHUD (or the World Settings override in this level).
* Check **Overlay Widget Class** is set on the HUD. The Output Log says
  `PerformanceViewerHUD: No OverlayWidgetClass set` when it's empty.
* Check the widget's parent is **PerfOverlayWidget**. If it isn't, the log says `CreateWidget returned null`.

## A TextBlock stays empty

The name doesn't match. It must be exact, e.g. `Text_FPS`, not `Text_Fps` or `FPS_Text`. Compare it with the
[name tables](../panels/stock-overlay.md#widget-names).

## Render thread and GPU show N/A

You're in a Shipping build. Add the [two ini lines](shipping-builds.md).

## VRAM System / Other Apps show N/A

Those only exist on Windows. Check **Is VRAM System Wide Available** before showing them.

## Battery or temperature show N/A

Expected on desktop. Battery works on Android and iOS, temperature on Android.

## Values freeze when the game is paused

Update to **1.3.1** or later. Earlier versions stopped measuring while paused.

## Draw calls show N/A

The engine doesn't count draw calls in that build. It's normal in Shipping.

## The FPS sparkline is red when FPS is good

Sparkline 01 turns red when the newest value is near the **top** of its range. That suits frame time, where high
is bad, but not FPS, where high is good. Use Sparkline 02 for FPS, or set **Color Good** and **Color Critical**
the other way round on that sparkline.
