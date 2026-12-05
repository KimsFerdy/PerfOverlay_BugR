# Installation

## 1. Install from Fab

In the Epic Games Launcher, open **Fab Library**, find **PerformanceViewer** and click **Install to Engine** for your
engine version.

## 2. Enable the Plugin

Open your project and go to **Edit > Plugins**. Search for **PerformanceViewer**, tick it and restart the editor.

![Enabling the plugin](../docs-assets/install-enable.png)

## 3. Check It Loaded

Open any Widget Blueprint. In the **Palette**, search for **Perf Sparkline**. If **Perf Sparkline 01** and
**Perf Sparkline 02** show up, you're good.

## Good to Know

* It's a **runtime** plugin, so it ships inside your packaged game. Leave it enabled for every build you want stats in.
* There's nothing to set up per level. The stats start collecting as soon as a world is running.
* For render-thread and GPU times in **Shipping** builds, add two lines to your ini. See [Shipping Builds](../advanced/shipping-builds.md).

## Next

[Quick Start (5 Minutes)](quick-start.md)
