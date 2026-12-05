# On Stats Updated (No Tick Needed)

**Get fresh stats a few times per second, without Event Tick.**

![On Stats Updated](../docs-assets/on-stats-updated.gif)

The PerformanceViewer Subsystem fires **On Stats Updated** with the latest [Frame Data](../reference/frame-data.md).
By default it fires 10 times per second. It's the cheapest way to drive a panel with lots of values, like a
settings screen.

## Set It Up

1. In your widget's **Event Construct**, add **Get PerformanceViewerSubsystem**.
2. Drag off it and choose **Bind Event to On Stats Updated**.
3. Create a custom event for it. It receives a **Frame** struct.
4. Break the Frame and call **Set Text** (or anything else) from there.

![Binding the event](../docs-assets/on-stats-updated-bind.png)

## How Often It Fires

Set **Data Capture Rate** on the subsystem (1 to 120 times per second, default 10). You can set it from Blueprint
right after you get the subsystem.

This only changes how often **you're told**. The stats are still measured every frame, so FPS smoothing and hitch
counting stay accurate even at a low rate.

## Tips & Gotchas

* It keeps firing while the game is paused (1.3.1 and later).
* Unbind it in **Event Destruct** if your widget gets removed and re-added a lot.
* The stock overlay doesn't use this. It updates every frame through the HUD.

## See Also

* [Graphics Settings Panel](../recipes/graphics-settings-panel.md) is a full example built on this event.
