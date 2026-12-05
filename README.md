# Isolate Selected with Holdout

**Mask out unselected objects with Holdout transparency in Cycles while preserving full scene lighting, shadows, and reflections.**

**Isolate Selected with Holdout** is a lightweight Cycles workflow add-on that lets you isolate selected objects with clean alpha cutouts in both the Rendered Viewport and final renders (`F12`) in a single click—without altering your scene's lighting, shadows, or reflections.

Instead of hiding surrounding objects from the scene calculation, this extension enables **Holdout** (`is_holdout = True`) on all unselected objects. Foreground obstacles and walls cleanly punch out transparent alpha masks over your isolated object, while still blocking light, casting shadows, bouncing indirect illumination (GI), and appearing in reflections.

---

## Key Features

- **Clean Alpha Holdout Masking:** Sets **Holdout** on all unselected objects so foreground geometry naturally occludes the isolated object with clean transparency.
- **100% True Scene Lighting:** Preserves all indirect lighting, shadows, reflections, and HDRI illumination from the surrounding environment.
- **Clean Preview & Alpha Background:** Automatically hides direct light shapes (`Area`, `Point`, `Spot`) from the camera, enables a transparent background (**Film → Transparent**), turns off distracting 3D Viewport overlays (grids, axes, selection outlines), and temporarily enables **Orbit Around Selection**.
- **Exact 1:1 State Restore:** Instantly clears Holdout flags and restores your exact original light camera visibility, *Film Transparent* setting, viewport overlays, and *Orbit Around Selection* preference without altering your custom setup.

---

## How to Use

1. Ensure **Cycles** is selected as your **Render Engine** in **Render Properties**.
2. Select one or more objects you want to isolate in the **3D Viewport** or the **Outliner** (hold `Shift` for multiple selection).
3. **Right-click** on the selected object (in the 3D Viewport or Outliner) and choose **Holdout Unselected Objects** at the bottom of the context menu.
4. Inspect your object in the **Rendered** viewport mode or press **`F12`** to render it with accurate foreground cutouts and full scene lighting on a transparent background.
5. To restore the full scene: **Right-click** anywhere in the 3D Viewport or Outliner and select **Clear All Object Holdouts**.

> **Tip:** Add both operators to your **Quick Favorites** (*Right-click on menu item → Add to Quick Favorites*) to toggle Holdout isolation anytime using the **`Q`** key.

> **Note:** Leave the eye icons enabled on surrounding objects in the Outliner. If an object is manually hidden in the viewport (`H`), Cycles excludes it from lighting, shadow, and Holdout calculations.

---

## Compatibility & License

- **Blender:** 4.2.0 and newer (tested on Blender 5.x)
- **License:** GPL-3.0-or-later
- **Maintainer:** mytrixx
