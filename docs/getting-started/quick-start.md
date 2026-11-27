---
title: Quick start
parent: Getting started
nav_order: 2
permalink: /docs/getting-started/quick-start/
---

# Quick start
{: .no_toc }

Two minutes to your first pick.
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## In the level viewport

1. Open a level with some meshes in it.
2. Open the **mode selector** of the level editor (the drop-down that shows *Selection Mode* by default) and choose **MatPeek**. The MatPeek panel opens in the mode panel area, usually on the left.
3. Move the mouse over a mesh in the viewport. The panel follows the cursor: mesh, material, parent materials, decals and textures.
4. **Click** in the viewport to lock the result. The cursor is now free: move it to the panel without losing what you picked.
5. **Double-click** an entry of the panel to open that asset in its editor, or **right-click** it for more actions.
6. **Click** in the viewport again to unlock and continue hovering.
7. To leave, choose another mode in the mode selector (for example *Selection Mode*) or close the MatPeek panel tab.

{% include screenshot.html file="quickstart-hover.png" alt="Hovering a multi-material mesh: the panel shows the mesh, the hit material with its slot, the parent materials and the textures" caption="Hovering a mesh with several materials: the panel shows the material of the triangle under the cursor." %}

{: .tip }
Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> on macOS) to show the picked material in the Content Browser. See [Locking and shortcuts]({{ '/docs/level-viewport/locking-and-shortcuts/' | relative_url }}).

## In a mesh editor

1. Open a **Static Mesh** or **Skeletal Mesh** asset.
2. Click the **MatPeek** button in the editor toolbar.
3. Move the mouse over the mesh in the preview viewport. A tooltip next to the cursor shows the material slot number, the slot name and the material.
4. **Click** the mesh to highlight that slot. Click the same slot again to clear the highlight.
5. Click the **MatPeek** button again to turn it off.

{% include screenshot.html file="quickstart-mesh-editor.png" alt="Static Mesh editor with the MatPeek toolbar button on and the slot tooltip next to the cursor" caption="The MatPeek tooltip in the Static Mesh editor." %}

## What next

- [The MatPeek panel]({{ '/docs/level-viewport/panel/' | relative_url }}) explains every line of the panel.
- [Sampling modes]({{ '/docs/level-viewport/sampling-modes/' | relative_url }}) explains the *Mode* drop-down, for the cases where the default is not what you want.
- [Customizing with Python]({{ '/docs/scripting/' | relative_url }}) shows how to add your own actions to the right-click menus.
