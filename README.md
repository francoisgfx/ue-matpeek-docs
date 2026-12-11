---
title: Home
nav_order: 1
permalink: /
description: "MatPeek is an Unreal Engine 5 editor plugin. Hover any surface to see its material, slot, parent materials, textures and decals."
---

# MatPeek

MatPeek is an Unreal Engine 5 editor plugin, for 5.6, 5.7 and 5.8. It tells you which material is under the cursor. Hover any surface in the level viewport. MatPeek shows its mesh, Blueprint, material, the material slot, the parent materials and the textures. It also lists the decals projected on that spot.

![Level viewport with the MatPeek panel showing the material under the cursor](docs/images/home-level-viewport.png)

## What you can use it for

- **"Which material do I edit to change this wall?"** Hover the wall. The panel names the material and its slot.
- **"Is this a material instance? What is its master material?"** The panel shows the whole chain, from the instance on the surface up to the master.
- **"Where does this texture come from?"** Each texture says whether it is set on this material or comes from a parent.
- **"Which decal is on this floor?"** Hover the floor. The decals on that spot are listed.
- **"Which slot is this part of the mesh?"** In the Static Mesh and Skeletal Mesh editors, hover the mesh to see the slot. Click to highlight it.
- **"Which textures are part of this object?"** It gives all textures under your mouse.

## Features

- **Hover to identify** the material of the exact triangle under the cursor, even on meshes with many materials
- **Material slot** number and name
- **Material hierarchy**, from the material instance on the surface up to the master material
- **Texture parameters**, marked Override or Inherited
- **Decals** projected on the hovered spot
- **Mesh, actor, component and parent Blueprint** of the hovered object
- **Click to lock** the result. Then open an asset, find it in the Content Browser, copy its path or add it to a collection
- **Sequencer**: add a material track for the hovered slot to the open Level Sequence
- **Static Mesh and Skeletal Mesh editors**: a toolbar button shows the slot under the cursor and highlights it on click
- **Your own menu actions**: technical directors can add right-click actions from Python or Editor Utility Blueprints

Works on Static Meshes, Nanite, Skeletal Meshes, instanced meshes, painted foliage, landscapes, BSP and Geometry Caches. MatPeek is editor-only. Hovering never changes your selection.

## Documentation

1. [Installation](docs/01-installation.md)
2. [Quick start](docs/02-quick-start.md)
3. [The MatPeek panel](docs/03-the-panel.md)
4. [Right-click actions](docs/04-right-click-actions.md)
5. [Sampling modes](docs/05-sampling-modes.md)
6. [Supported surfaces and decals](docs/06-supported-surfaces.md)
7. [Mesh editors](docs/07-mesh-editors.md)
8. [Keyboard shortcuts](docs/08-keyboard-shortcuts.md)
9. [Customizing with Python](docs/09-customizing-with-python.md)
10. [Python examples](docs/10-python-examples.md)
11. [Payload reference](docs/11-payload-reference.md)
12. [Editor Utility Blueprints](docs/12-editor-utility-blueprints.md)
13. [Known limitations](docs/13-known-limitations.md)
14. [Troubleshooting and FAQ](docs/14-troubleshooting.md)

## Support

Questions, bug reports and feature requests go to this repository's [Issues](https://github.com/francoisgfx/ue-matpeek-docs/issues). See [how to get support](SUPPORT.md).
