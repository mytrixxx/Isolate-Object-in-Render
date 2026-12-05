# Isolate Object in Render (Keep Scene Lighting)

**Isolate selected objects in Cycles render while preserving full scene lighting, shadows, and reflections.**

**Isolate Object in Render (Keep Scene Lighting)** is a lightweight Cycles workflow add-on that lets you isolate selected objects in both the Rendered Viewport and final renders (`F12`) with a single click—without altering your scene's lighting, shadows, or reflections.

Instead of hiding surrounding objects from the scene calculation, this extension disables Camera Ray Visibility (`visible_camera = False`) on all unselected objects. This allows the camera to see straight through walls, ceilings, or foreground props directly onto your isolated object, while those hidden objects continue to block light, cast shadows, bounce indirect illumination (GI), and appear in reflections.

---

## Key Features

- **See-Through Render Isolation:** Makes all unselected objects invisible to camera rays so nothing obstructs your view in Cycles.
- **100% True Scene Lighting:** Preserves all indirect lighting, shadows, reflections, and HDRI illumination from the surrounding environment.
- **Clean Preview & Alpha Background:** Automatically hides direct light shapes (`Area`, `Point`, `Spot`) from the camera, enables a transparent background (**Film → Transparent**), turns off distracting 3D Viewport overlays (grids, axes, selection outlines), and temporarily enables **Orbit Around Selection**.
- **Exact 1:1 State Restore:** Instantly restores your exact original camera visibility for all objects and lights, *Film Transparent* setting, viewport overlays, and *Orbit Around Selection* preference without altering your custom setup.

---

## How to Use

1. Ensure **Cycles** is selected as your **Render Engine** in **Render Properties**.
2. Select one or more objects you want to isolate in the **3D Viewport** or the **Outliner** (hold `Shift` for multiple selection).
3. **Right-click** on the selected object (in the 3D Viewport or Outliner) and choose **Isolate Selected in Render (Keep Lighting)** at the bottom of the context menu.
4. Inspect your object in the **Rendered** viewport mode or press **`F12`** to render it with full scene lighting on a transparent background.
5. To restore the full scene: **Right-click** anywhere in the 3D Viewport or Outliner and select **Show All Objects in Render**.

> **Tip:** Add both operators to your **Quick Favorites** (*Right-click on menu item → Add to Quick Favorites*) to toggle isolation anytime using the **`Q`** key.

> **Note:** Leave the eye icons enabled on surrounding objects in the Outliner. If an object is manually hidden in the viewport (`H`), Cycles excludes it from lighting and shadow calculations.

---

## Compatibility & License

- **Blender:** 4.2.0 and newer (tested on Blender 5.x)
- **License:** GPL-3.0-or-later
- **Maintainer:** mytrixx
