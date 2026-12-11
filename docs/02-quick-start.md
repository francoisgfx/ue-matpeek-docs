---
title: Quick start
nav_order: 3
description: "Start using MatPeek in a minute: pick the mode, hover a surface, click to lock the result."
---

# Quick start

## In the level viewport

1. Open a level with some meshes in it.
2. Open the **mode selector** of the level editor. It is the drop-down that shows *Selection Mode* by default. Choose **MatPeek**. The MatPeek panel opens, usually on the left.
3. Move the mouse over a mesh in the viewport. The panel follows the cursor: mesh, material, parent materials, decals and textures.
4. **Click** in the viewport to lock the result. You can now move the mouse to the panel without losing what you picked.
5. **Double-click** an entry of the panel to open that asset in its editor, or **right-click** it for more actions.
6. **Click** in the viewport again to unlock and continue hovering.
7. To leave, choose another mode in the mode selector (for example *Selection Mode*) or close the MatPeek panel tab.

![Hovering a multi-material mesh: the panel shows the mesh, the hit material with its slot, the parent materials and the textures](images/quickstart-hover.png)

> **Tip:** Press Ctrl+Shift+M (Cmd+Shift+M on macOS) to show the picked material in the Content Browser. See [Keyboard shortcuts](08-keyboard-shortcuts.md).

## In a mesh editor

1. Open a **Static Mesh** or **Skeletal Mesh** asset.
2. Click the **MatPeek** button in the editor toolbar.
3. Move the mouse over the mesh in the preview viewport. A tooltip next to the cursor shows the material slot number, the slot name and the material.
4. **Click** the mesh to highlight that slot. Click the same slot again to clear the highlight.
5. Click the **MatPeek** button again to turn it off.

![Static Mesh editor with the MatPeek toolbar button on and the slot tooltip next to the cursor](images/quickstart-mesh-editor.png)

Next: [the MatPeek panel](03-the-panel.md).
