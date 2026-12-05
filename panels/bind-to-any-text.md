# Bind Any Text to a Stat

**Two clicks: Bind, pick a stat. Works in any widget, no HUD needed.**

![Binding a TextBlock](../docs-assets/bind-text.gif)

The Blueprint Library has a ready-made node for every stat. The **Text** nodes return the same formatted string the
stock overlay shows. The **Raw** nodes return the plain number, for progress bars and math.

## Set It Up

1. Select a **TextBlock** in your widget.
2. Next to **Text**, click **Bind** and pick a function, for example **Get Text FPS**.

That's it. The world context is filled in for you, so there's no node to wire.

## Progress Bars and Sliders

Raw nodes return numbers. To make a VRAM bar, bind the ProgressBar's **Percent** to a function that divides
**Get VRAM Used MB** by **Get VRAM Total MB**. Most bars need a ratio from 0 to 1, so divide like this.

![VRAM bar binding](../docs-assets/bind-progressbar.gif)

## Tips & Gotchas

* Binds are **safe in the Designer**. With no game running, Text nodes return empty text instead of erroring.
* Binds re-run every frame. That's fine for a handful. For a big settings screen, use
  [On Stats Updated](on-stats-updated.md) to update a few times per second instead.
* Text nodes come in pairs: `Get Text GPU` gives `GPU 12.34 ms`, `Get Text GPU Value` gives just `12.34`.
* In the node picker, look under **PerformanceViewer > Text** and **PerformanceViewer > Raw**.

## Some Useful Ones

| You want | Node |
| --- | --- |
| `60 FPS` | Get Text FPS |
| Your game's VRAM, e.g. `512 MB` | Get Text VRAM Used |
| VRAM used by everything else | Get Text VRAM Other Apps (Windows) |
| `AMD Radeon RX 6800 XT` | Get Text GPU Name |
| `CPU 34%` | Get Text CPU Usage |
| `BOTTLENECK: GPU` | Get Text Bottleneck |

All 72 are listed in the [Blueprint Library reference](../reference/blueprint-library.md).
