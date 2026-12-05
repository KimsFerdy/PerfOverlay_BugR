# FAQ

**Does it cost performance?**
Very little. The stats are read once per frame from values the engine already tracks. System-wide VRAM on
Windows and memory on Android are polled once per second, not every frame.

**Do I have to use PerformanceViewerHUD?**
No. It's only for the stock overlay. Binds and On Stats Updated work in any widget with any HUD.

**Can I use it in my game's settings menu?**
Yes, that's a common use. See [Graphics Settings Panel](../recipes/graphics-settings-panel.md).

**Does it work while the game is paused?**
Yes, from 1.3.1.

**Is my game's VRAM or the whole card's VRAM shown?**
**VRAM Used** is your game only. **VRAM System Used** is every app combined (Windows only).

**Why does mobile show a texture pool instead of VRAM?**
Phones don't report video memory separately. The texture pool is the budget Unreal actually manages there.

**Can I read stats from C++?**
Yes. Use `UPerformanceViewerBlueprintLibrary`, or get `UPerformanceViewerSubsystem` from the world. See
[Subsystem, HUD & Collector](../reference/subsystem-hud-collector.md).

**Does it work in multiplayer / split screen?**
Stats are per world, so every local player reads the same numbers. Each player can have their own widget.
