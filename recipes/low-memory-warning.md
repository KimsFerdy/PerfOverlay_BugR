# Low Memory Warning on Mobile

**Notice memory running out before the OS kills your app, and react by lowering texture quality.**

![Memory pressure warning](../docs-assets/recipe-memory-warning.gif)

On phones, the OS closes apps that use too much memory, without warning. **Memory Pressure** is
PerformanceViewer's early warning: how full the GPU/texture memory budget is.

| Level | Pool used |
| --- | --- |
| Safe | 65% or less |
| Warning | above 65% |
| Critical | above 85% |

## Steps

1. In a long-lived widget or your GameInstance's UI, bind to [On Stats Updated](../panels/on-stats-updated.md).
2. In the event, break the **Frame** and check **Memory Pressure == Critical**.
3. If it is, run your fallback **once**:
   * **Get Game User Settings > Set Texture Quality** one step lower, then **Apply Settings**.
   * Or show a small "Lowering quality to save memory" notice.
4. Use a **Do Once** (reset after a cooldown) so it doesn't fire every update.

## Tips & Gotchas

* Show **Text_MemoryPressure** and **Bar_MemoryPressure** in your dev overlay while testing on real devices, then
  pick your own threshold.
* Test on the lowest-memory device you support. Emulators and desktop PCs don't behave the same way.
* Memory Pressure follows VRAM, not system RAM. Watch **RAM Used MB** separately if your game is heavy on RAM.
