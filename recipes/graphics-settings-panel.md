# Graphics Settings Panel (GPU + VRAM)

**Show the player's GPU and a live VRAM bar in your options menu, even while the game is paused.**

![Graphics settings panel](../docs-assets/recipe-settings-panel.gif)

Many PC games show this next to their graphics options, so players can see how close they are to running out
of video memory before they raise texture quality.

## What You Need

* A settings widget (any parent class, no PerformanceViewerHUD needed).
* A TextBlock for the GPU name, a TextBlock for VRAM, and a ProgressBar.

## Steps

### 1. GPU Name

Select the GPU TextBlock, click **Bind** on **Text** and pick **Get Text GPU Name**. It never changes while the game
runs, so a bind is fine.

### 2. Listen for Updates

In **Event Construct**:

1. **Get PerformanceViewerSubsystem**
2. **Bind Event to On Stats Updated**, connected to a custom event, e.g. `UpdateVRAM`.

### 3. Fill the VRAM Text and Bar

In `UpdateVRAM`, break the **Frame** and read **VRAM Used MB** and **VRAM Total MB**:

* **Text:** divide both by 1024 to get GB, then **Format Text** with
  `{Used} GB / {Total} GB ({Pct}%)`, where `Pct = Used / Total x 100`.
* **Bar:** **Set Percent** to `Used / Total`.

![The Blueprint graph](../docs-assets/recipe-settings-graph.png)

### 4. Pause and Check

Open the menu, call **Set Game Paused** and change some settings. The bar keeps moving.

## Which VRAM Number?

| Field | Means | Platforms |
| --- | --- | --- |
| **VRAM Used MB** | What **your game** is using | Windows, Linux, Mac. Mobile shows the texture pool |
| **VRAM Total MB** | The graphics card's dedicated memory | Same |
| **VRAM System Used MB** | Everything using the card: your game, browser, other apps | Windows only |
| **VRAM Other Apps Used MB** | System minus your game | Windows only |

For a settings menu, **Used / Total** is usually what you want. If you show the system-wide numbers, check
**Is VRAM System Wide Available** first and hide them where it's false.

## Tips & Gotchas

* The numbers move when textures stream in or out. A change in texture quality may take a second or two to show up.
* Requires **PerformanceViewer 1.3.1 or later** to keep updating while paused.
* Want the bar to warn the player? Plug the Frame's **Memory Pressure** into **Get Memory Pressure Color** and
  use the result for **Set Fill Color and Opacity**. It turns yellow above 65% and red above 85%.
