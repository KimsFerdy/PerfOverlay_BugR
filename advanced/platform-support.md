# Platform Support

| Stat | Windows | Mac | Linux | Android | iOS |
| --- | --- | --- | --- | --- | --- |
| FPS & frame time | Yes | Yes | Yes | Yes | Yes |
| Game / render / GPU thread times | Yes \* | Yes \* | Yes \* | Yes \* | Yes \* |
| RAM | Yes | Yes | Yes | Yes | Yes |
| VRAM used / total (your game) | Yes | Yes | Yes | Texture pool | Texture pool |
| VRAM system-wide / other apps | Yes | No | No | No | No |
| CPU cores & usage | Yes | Yes | Yes | Yes | Yes |
| GPU name, vendor, graphics API | Yes | Yes | Yes | Yes | Yes |
| Battery | No | No | No | Yes | Yes |
| Temperature | No | No | No | Yes | No |

\* In Shipping builds, render and GPU times need [two ini lines](shipping-builds.md).

**Draw calls and primitives** come from the engine's own counters. They show `N/A` in builds where the engine
doesn't count them, which is usually Shipping.

## How VRAM Is Read

* **Windows:** your game's usage comes straight from DirectX (DXGI), and the system-wide total from Windows'
  own GPU memory counter, read once per second.
* **Linux:** your game's usage comes from Vulkan's memory budget extension. There's no system-wide number on
  Linux yet.
* **Android and iOS:** phones don't report raw video memory, so these show Unreal's texture streaming pool
  instead. That's the budget that decides texture quality and memory kills on mobile, so it's the more useful
  number there anyway.
