# The Stock Overlay

**Name your widgets, and they fill themselves in every frame.**

![Stock overlay](../docs-assets/overlay-filled.gif)

Any Widget Blueprint whose parent is **PerfOverlayWidget** gets filled in automatically by
**PerformanceViewerHUD**. You design the layout however you like. The plugin only looks at widget **names**.

## Set It Up

1. Create a Widget Blueprint with **PerfOverlayWidget** as the parent (or reparent an existing one).
2. Add TextBlocks, ProgressBars and Perf Sparklines, named from the tables below.
3. Set it as **Overlay Widget Class** on your PerformanceViewerHUD.

Every name is optional. Use two or use forty.

## Tips & Gotchas

* Names must match **exactly**, including capitals and underscores. `Text_Fps` won't be found.
* TextBlocks that show health, bottleneck or memory pressure are **recolored** every frame. Change the color in
  `BP_On...` events (below) if you want your own palette.
* The overlay is added at Z-order 999 and never blocks clicks.
* Want a stat that has no name slot here, like CPU usage? Bind it with the
  [Blueprint Library](bind-to-any-text.md). It works inside this widget too.

## Widget Names

### FPS

| Name | Shows | Notes |
| --- | --- | --- |
| `Text_FPS` | `60 FPS` | Colored by FPS Health |
| `Text_FPS_Value` | `60` | Number only, also colored |
| `Text_FrameTime` | `16.67 ms` | |
| `Text_FrameTime_MS` | `16.67` | Number only |

### Threads

| Name | Shows | Notes |
| --- | --- | --- |
| `Text_GameThread` / `Text_GameThread_MS` | `GT  12.34 ms` / `12.34` | |
| `Text_RenderThread` / `Text_RenderThread_MS` | `RT  12.34 ms` / `12.34` | N/A in Shipping without [the ini lines](../advanced/shipping-builds.md) |
| `Text_GPU` / `Text_GPU_MS` | `GPU 12.34 ms` / `12.34` | Same |
| `Text_Bottleneck` | `BOTTLENECK: GPU` | Orange = CPU, blue = GPU, green = balanced |

### VRAM

| Name | Shows | Notes |
| --- | --- | --- |
| `Text_VRAM` | `VRAM POOL  512 / 4096 MB` | Your game's usage / total |
| `Text_VRAM_Used` | `512 MB` | Your game only |
| `Text_VRAM_Total` | `4096 MB` | |
| `Text_VRAM_Free` | `3584 MB` | |
| `Text_VRAM_System` | `VRAM SYSTEM  1200 MB used / 2896 MB free` | All apps combined, Windows only |
| `Text_VRAM_System_Used` / `Text_VRAM_System_Free` | `1200 MB` / `2896 MB` | Windows only |

### RAM & Memory Pressure

| Name | Shows | Notes |
| --- | --- | --- |
| `Text_RAM` | `RAM  1024 / 16384 MB` | |
| `Text_RAM_Used` / `Text_RAM_Total` / `Text_RAM_Free` | `1024 MB` | |
| `Text_MemoryPressure` | `MEM PRESSURE: WARNING (73%)` | Colored by pressure |
| `Text_MemoryPressure_Pct` | `73%` | Colored by pressure |

### Scene & Device

| Name | Shows | Notes |
| --- | --- | --- |
| `Text_DrawCalls` | `Draws  1520` | N/A where the engine doesn't count them |
| `Text_Primitives` | `Prims  830000` | Same |
| `Text_Hitches` | `HITCHES  2` | Yellow when above 0 |
| `Text_ActorCount` | `Actors  142` | |
| `Text_GPUName` | `AMD Radeon RX 6800 XT` | |
| `Text_GPUVendor` | `AMD` | |
| `Text_GraphicsAPI` | `DirectX 12` | |
| `Text_Battery` | `Battery  87%` | Mobile only |
| `Text_Temperature` | `Temp  Level 2` | Android only |

### Progress Bars

| Name | Fills with | Colors |
| --- | --- | --- |
| `Bar_VRAM` | VRAM used / total | Green, yellow above 70%, red above 90% |
| `Bar_RAM` | RAM used / total | Same |
| `Bar_MemoryPressure` | Memory pressure | Green, yellow above 65%, red above 85% |
| `Bar_Battery` | Battery level | Red below 20%, yellow below 50%, else green |

### Sparklines

Use **Perf Sparkline 01** for these. See [Sparklines](sparklines.md).

| Name | Graphs | Threshold line |
| --- | --- | --- |
| `Sparkline_FPS` | FPS | Target FPS |
| `Sparkline_FrameTime` | Frame time | 1000 / Target FPS ms |
| `Sparkline_GPU` | GPU time | None |
| `Sparkline_RAM` | RAM used | None |
| `Sparkline_VRAM` | VRAM used | None |

## Blueprint Events

Override these in your overlay's Event Graph. They fire every frame, right after the widgets are filled in.

| Event | Gives you |
| --- | --- |
| `BP On Stats Updated` | The whole [Frame Data](../reference/frame-data.md) struct |
| `BP On FPS Updated` | FPS, frame time, FPS Health and its color |
| `BP On Thread Times Updated` | Game, render and GPU ms, plus the bottleneck |
| `BP On Memory Updated` | VRAM used/total/available, RAM used, memory pressure and ratio, system-wide VRAM |
| `BP On Graphics Info` | Graphics API, draw calls, GPU name and vendor |
| `BP On Platform Info` | Battery and temperature level |

## Color & Label Helpers

Static nodes you can call from any Blueprint:

| Node | Returns |
| --- | --- |
| `Get Health Color` / `Get Health Label` | Green/yellow/red, `GOOD` / `WARNING` / `CRITICAL` |
| `Get Bottleneck Color` / `Get Bottleneck Label` | Orange/blue/green, `CPU` / `GPU` / `BALANCED` |
| `Get Memory Pressure Color` / `Get Memory Pressure Label` | Green/yellow/red, `SAFE` / `WARNING` / `CRITICAL` |

## See Also

* [Toggle the Overlay with a Key](../recipes/toggle-with-a-key.md)
* [Frame Data](../reference/frame-data.md)
