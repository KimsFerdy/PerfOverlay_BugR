# Frame Data (Every Stat)

`Perf Frame Data` is the struct holding one frame's worth of stats. **On Stats Updated**, **BP On Stats Updated** and
the collector's **Get Current Frame** all give you one. Break it to read any field.

Placeholder values (`0`, `-1`, `"Unknown"`) mean "not available here", never a real zero.

## Frame

| Field | Type | What it is |
| --- | --- | --- |
| `FPS` | Float | Smoothed FPS, so it doesn't flicker every frame. |
| `Frame Time MS` | Float | This frame's real time in milliseconds. |

## Threads

| Field | Type | What it is |
| --- | --- | --- |
| `Game Thread Time MS` | Float | Gameplay/Blueprint work per frame. |
| `Render Thread Time MS` | Float | Preparing draws per frame. `0` in Shipping without [the ini lines](../advanced/shipping-builds.md). |
| `GPU Time MS` | Float | GPU time per frame. Same Shipping note. |

## RAM

| Field | Type | What it is |
| --- | --- | --- |
| `RAM Used MB` | Float | Physical memory your game uses. |
| `RAM Total MB` | Float | The device's physical memory. |
| `RAM Used Virtual MB` | Float | Virtual memory your game uses. |

## VRAM

| Field | Type | What it is |
| --- | --- | --- |
| `VRAM Used MB` | Float | Video memory **your game** uses. Mobile: texture pool used. |
| `VRAM Total MB` | Float | The card's dedicated memory. Mobile: texture pool size. |
| `VRAM Available MB` | Float | Room left in your game's budget. |
| `VRAM System Used MB` | Float | Every app on the card combined. Windows only. |
| `VRAM System Free MB` | Float | Total minus system used. Windows only. |
| `VRAM System Wide Available` | Boolean | True where the two fields above are real (Windows). Check it before showing them. |
| `VRAM Other Apps Used MB` | Float | System used minus your game. Windows only. |

## CPU

| Field | Type | What it is |
| --- | --- | --- |
| `CPU Core Count` | Integer | Physical cores. |
| `CPU Thread Count` | Integer | Logical cores, including hyperthreads. |
| `CPU Usage Percent` | Float | Your game's share of the whole CPU, 0-100. |
| `CPU Cores Used` | Float | The same thing in cores, e.g. `2.3` = about 2.3 cores busy. |

## Scene

| Field | Type | What it is |
| --- | --- | --- |
| `Draw Calls` | Integer | Draw calls last frame. `-1` where the engine doesn't count them. |
| `Primitives Drawn` | Integer | Triangles/primitives drawn last frame. Same note. |
| `Actor Count` | Integer | Actors in the world. |
| `Recent Hitch Count` | Integer | Hitches in the last **Hitch Window Seconds**. |

## Device

| Field | Type | What it is |
| --- | --- | --- |
| `GPU Name` | String | e.g. `NVIDIA GeForce RTX 4080`, `Adreno (TM) 740`. |
| `GPU Vendor` | String | `NVIDIA`, `AMD`, `Intel`, `Qualcomm`, `ARM`, `Apple`, `Imagination` or `Unknown`. |
| `Graphics API` | String | `DirectX 11`, `DirectX 12`, `Vulkan`, `OpenGL`, `Metal` or `Unknown`. |
| `Battery Level` | Integer | 0-100 on mobile. `-1` on desktop. |
| `Temperature Level` | Integer | Device heat level on Android. `-1` elsewhere. |

## Verdicts

| Field | Type | What it is |
| --- | --- | --- |
| `FPS Health` | Enum | `Good` at or above Target FPS, `Warning` at 50%+, `Critical` below 50%. |
| `Bottleneck` | Enum | `GPU` when GPU time is over 10% higher than the slowest CPU thread, `CPU` the other way round, else `Balanced`. |
| `Memory Pressure` | Enum | `Safe`, `Warning` above 65%, `Critical` above 85% of VRAM/texture pool used. |
| `Memory Pressure Ratio` | Float | The same as 0-1, ready for a progress bar. |

## History

The collector keeps the last **History Size** values (default 80) of five stats, for graphs:
**Get FPS History**, **Get Frame Time History**, **Get GPU Time History**, **Get RAM History**, **Get VRAM History**.
Get the collector from **Get PerformanceViewerSubsystem > Get Stats Collector**.
