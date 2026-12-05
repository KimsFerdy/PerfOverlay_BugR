# Sparklines

**Two live graph widgets: one that colors itself by danger, one plain line/bar chart.**

![Both sparklines](../docs-assets/sparklines.gif)

Find both in the Palette under **PerformanceViewer**.

| Widget | Look | Use it for |
| --- | --- | --- |
| **Perf Sparkline 01** | Filled line, turns yellow then red as values get high, optional threshold line | "Is this in trouble right now?" |
| **Perf Sparkline 02** | Plain line or bars, optional grid, bars can use a Material | A clean trend chart that matches your UI |

## Feeding Data

* **In the stock overlay**, name a Sparkline 01 `Sparkline_FPS`, `Sparkline_FrameTime`, `Sparkline_GPU`,
  `Sparkline_RAM` or `Sparkline_VRAM` and it fills itself in.
* **Anywhere else**, pick one of two ways:
  * **Add Value** adds one point and scrolls the oldest one off after **Max Data Points** (default 60). Call it from
    [On Stats Updated](on-stats-updated.md) for a scrolling graph.
  * **Set Data** replaces the whole graph with an array, e.g. the collector's **Get FPS History**.

![Add Value scrolling](../docs-assets/sparkline-addvalue.gif)

## Tips & Gotchas

* Sparkline 01's colors depend on where the newest value sits in the graph's range: it turns yellow past
  **Warning Ratio** (75%) and red past **Critical Ratio** (90%). That suits frame time, where high is bad.
  For FPS, where high is good, you may prefer Sparkline 02.
* Set **Fixed Max Value** on Sparkline 01 (or untick **Auto Scale** on 02) so the graph doesn't rescale and jump
  around while you watch it.
* **Threshold Value** 0 hides Sparkline 01's threshold line.

## Reference

### Perf Sparkline 01

| Property | Default | What it does |
| --- | --- | --- |
| `Max Data Points` | `60` | How many points **Add Value** keeps before scrolling. Set Data ignores it. |
| `Color Good` / `Color Warning` / `Color Critical` | Green / yellow / red | Line and fill color, picked by the newest value. |
| `Warning Ratio` / `Critical Ratio` | `0.75` / `0.9` | Where in the range the color switches. |
| `Fill Alpha` | `0.25` | How see-through the fill under the line is. |
| `Line Thickness` | `1.5` | Line width in pixels. |
| `Threshold Value` | `0` | Draws a reference line at this value. 0 = hidden. |
| `Threshold Color` | White, 35% | Color of that line. |
| `Fixed Min Value` / `Fixed Max Value` | `0` / `0` | Pins the vertical range. Max 0 = scale to the data. |

### Perf Sparkline 02

| Property | Default | What it does |
| --- | --- | --- |
| `Max Data Points` | `60` | How many points **Add Value** keeps before scrolling. |
| `Style` | `Line` | `Line` or `Bar`. |
| `Auto Scale` | `true` | Fit the range to the data. Untick to use Min/Max Value. |
| `Min Value` / `Max Value` | `0` / `100` | Fixed range when Auto Scale is off. |
| `Padding` | `4` | Gap in pixels between the edge and the graph. |
| `Line Color` / `Line Thickness` | White / `2` | Line style only. |
| `Bar Brush` | | Bar fill. Can be a Material. |
| `Bar Width Ratio` | `0.7` | How wide each bar is compared to its slot. |
| `Draw Grid` | `false` | Background reference grid. |
| `Grid Style` | `Lines` | `Lines`, or `Tiled Image` to repeat a brush. |
| `Grid Columns` / `Grid Rows` | `4` / `4` | Grid density. |
| `Vertical Grid Color` / `Horizontal Grid Color` / `Grid Line Thickness` | White 15% / White 15% / `1` | Lines grid only. |
| `Grid Cell Brush` | | One grid cell, tiled. Can be a Material. |

### Functions (both widgets)

| Function | What it does |
| --- | --- |
| `Add Value (New Value)` | Appends one point, drops the oldest past Max Data Points. |
| `Set Data (In Data)` | Replaces every point at once. |
