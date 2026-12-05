# Blueprint Library

72 pure nodes, one for every stat. Bind them to any widget property or call them from any Blueprint.
See [Bind Any Text to a Stat](../panels/bind-to-any-text.md) for how.

* **Text** nodes return ready-to-show text, formatted exactly like the stock overlay. They return empty text when no
  game is running (for example in the Designer).
* **Raw** nodes return the plain value, for progress bars, sliders and math.

Every node has a hidden **World Context** pin that's filled in for you inside widgets.

## FPS

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text FPS | `60 FPS` | Get FPS |
| Get Text FPS Value | `60` | |
| Get Text Frame Time | `16.67 ms` | Get Frame Time MS |
| Get Text Frame Time Value | `16.67` | |
| Get Text FPS Health | `FPS HEALTH: GOOD` | Get FPS Health |

## Threads

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text Game Thread | `GT  8.21 ms` | Get Game Thread Time MS |
| Get Text Game Thread Value | `8.21` | |
| Get Text Render Thread | `RT  6.02 ms` | Get Render Thread Time MS |
| Get Text Render Thread Value | `6.02` | |
| Get Text GPU | `GPU 12.34 ms` | Get GPU Time MS |
| Get Text GPU Value | `12.34` | |
| Get Text Bottleneck | `BOTTLENECK: GPU` | Get Bottleneck |

## Memory

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text VRAM | `VRAM POOL  512 / 4096 MB` | |
| Get Text VRAM Used | `512 MB` | Get VRAM Used MB |
| Get Text VRAM Total | `4096 MB` | Get VRAM Total MB |
| Get Text VRAM Free | `3584 MB` | Get VRAM Available MB |
| Get Text VRAM System | `VRAM SYSTEM  1200 MB used / 2896 MB free` | |
| Get Text VRAM System Used | `1200 MB` | Get VRAM System Used MB |
| Get Text VRAM System Free | `2896 MB` | Get VRAM System Free MB |
| Get Text VRAM Other Apps | `688 MB` | Get VRAM Other Apps Used MB |
| | | Is VRAM System Wide Available |
| Get Text RAM | `RAM  1024 / 16384 MB` | |
| Get Text RAM Used | `1024 MB` | Get RAM Used MB |
| Get Text RAM Total | `16384 MB` | Get RAM Total MB |
| Get Text RAM Free | `15360 MB` | |
| Get Text RAM Virtual | `2048 MB` | Get RAM Used Virtual MB |
| Get Text Memory Pressure | `MEM PRESSURE: WARNING (73%)` | Get Memory Pressure |
| Get Text Memory Pressure Pct | `73%` | Get Memory Pressure Ratio |

The System and Other Apps nodes show `N/A` outside Windows.

## CPU

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text CPU Cores | `8 Cores` | Get CPU Core Count |
| Get Text CPU Threads | `16 Threads` | Get CPU Thread Count |
| Get Text CPU Usage | `CPU 34%` | Get CPU Usage Percent |
| Get Text CPU Cores Used | `2.3 cores used` | Get CPU Cores Used |

## Scene

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text Draw Calls | `Draws  1520` | Get Draw Calls |
| Get Text Primitives | `Prims  830000` | Get Primitives Drawn |
| Get Text Hitches | `HITCHES  2` | Get Recent Hitch Count |
| Get Text Actor Count | `Actors  142` | Get Actor Count |

## Device

| Text node | Example | Raw node |
| --- | --- | --- |
| Get Text Graphics API | `DirectX 12` | Get Graphics API |
| Get Text GPU Name | `AMD Radeon RX 6800 XT` | Get GPU Name |
| Get Text GPU Vendor | `AMD` | Get GPU Vendor |
| Get Text Battery | `Battery  87%` | Get Battery Level |
| Get Text Temperature | `Temp  Level 2` | Get Temperature Level |

## C++

The same functions live on `UPerformanceViewerBlueprintLibrary`:

```cpp
#include "PerformanceViewerBlueprintLibrary.h"

const FText FPSText = UPerformanceViewerBlueprintLibrary::GetTextFPS(this);
const float VRAMUsed = UPerformanceViewerBlueprintLibrary::GetVRAMUsedMB(this);
```
