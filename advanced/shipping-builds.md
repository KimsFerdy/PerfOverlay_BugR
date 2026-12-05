# Shipping Builds

Everything works in Shipping out of the box **except render-thread and GPU times**, which Unreal turns off in
Shipping. Without the lines below they show `N/A`, and Bottleneck can only compare against the game thread.

## Turn Them On

Add this to `Config/DefaultEngine.ini`:

```ini
[Core.System]
bAllowStatsInShipping=true

[/Script/Engine.Engine]
bEnableStatUnitOnStartup=true
```

Then repackage.

## Should You?

* **Dev and QA builds:** yes, you want the full picture.
* **Builds for players:** only if you show thread times in the game. FPS, VRAM, RAM, GPU name and CPU usage don't
  need these lines.

## Hiding the Overlay for Players

The plugin runs in every build. To keep the dev overlay away from players, call **Hide Overlay** on BeginPlay in
Shipping, or don't set PerformanceViewerHUD as the HUD in your release GameMode. Your settings menu's binds and
On Stats Updated keep working either way.
