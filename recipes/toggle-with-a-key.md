# Toggle the Overlay with a Key

**Press F1 to show or hide the stock overlay.**

![Toggling the overlay](../docs-assets/recipe-toggle.gif)

## Steps

In your **PlayerController** (or the Level Blueprint for a quick test):

1. Add an **F1** key event (or your own Input Action).
2. **Get HUD**, then **Cast To PerformanceViewerHUD** (or your Blueprint child of it).
3. From the cast, call **Toggle Overlay**.

There's also **Show Overlay**, **Hide Overlay** and **Is Overlay Visible** if you want to drive it from a menu
checkbox instead.

## Tips & Gotchas

* Hiding the overlay stops it updating, so a hidden overlay costs almost nothing. The stats are still collected
  underneath, so your other panels keep working.
* Want it hidden at startup? Call **Hide Overlay** on **Event BeginPlay** in your HUD Blueprint.
* If the cast fails, your GameMode's **HUD Class** isn't set to the PerformanceViewer HUD. See
  [Quick Start](../getting-started/quick-start.md), step 5.
