---
title: Home
layout: home
nav_order: 1
description: "MatPeek identifies the material under the cursor in Unreal Engine 5.6–5.8: hover a surface in the level viewport or in a mesh editor and see its material, parents and textures."
permalink: /
---

# MatPeek
{: .fs-9 }

Hover any surface in Unreal Engine and see which material is on it, where that material comes from, and which textures it uses.
{: .fs-6 .fw-300 }

[Get started]({{ '/docs/getting-started/' | relative_url }}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Customize with Python]({{ '/docs/scripting/' | relative_url }}){: .btn .fs-5 .mb-4 .mb-md-0 }

{% include screenshot.html file="hero-level-viewport.png" alt="MatPeek panel next to the level viewport, showing the material under the cursor" %}

---

MatPeek is an editor-only plugin for **Unreal Engine 5.6, 5.7 and 5.8** on **Windows and macOS**. It adds two tools to the editor:

**In the level viewport** — a *MatPeek* editor mode. Move the mouse over any mesh and a side panel shows, in real time:

- the mesh asset, its actor and component, and the Blueprint it was made from;
- the material on the exact triangle under the cursor, with its slot number and slot name, even on meshes with many materials;
- the full material hierarchy, from the material instance on the surface up to the master material;
- every texture parameter of that material, marked *Override* or *Inherited*;
- the decals projected at that point.

Click to lock the result, then open any asset, find it in the Content Browser, copy its path, add it to a collection, or add a material track to the open Level Sequence.

**In the Static Mesh and Skeletal Mesh editors** — a *MatPeek* toolbar button. When it is on, a tooltip next to the cursor names the material slot you are hovering, and a click highlights that slot on the mesh.

**For technical directors** — the right-click menus of the panel can be extended from Python or from an Editor Utility Blueprint. Your menu entry receives everything the panel shows. See [Customizing with Python]({{ '/docs/scripting/' | relative_url }}).

## Where to start

| I want to… | Read |
|---|---|
| Install the plugin | [Installation]({{ '/docs/getting-started/installation/' | relative_url }}) |
| Try it in two minutes | [Quick start]({{ '/docs/getting-started/quick-start/' | relative_url }}) |
| Understand every line of the panel | [The MatPeek panel]({{ '/docs/level-viewport/panel/' | relative_url }}) |
| Pick the right sampling mode | [Sampling modes]({{ '/docs/level-viewport/sampling-modes/' | relative_url }}) |
| Use it in the mesh editors | [Mesh editors]({{ '/docs/mesh-editors/' | relative_url }}) |
| Add my own menu actions | [Customizing with Python]({{ '/docs/scripting/' | relative_url }}) |
| Know what it cannot do | [Known limitations]({{ '/docs/known-limitations/' | relative_url }}) |

## Support

Found a bug or have a question? [Open an issue on GitHub](https://github.com/francoisgfx/ue-matpeek-docs/issues). Please say which engine version and operating system you use, and what you hovered (mesh type, sampling mode, the *Method* line of the panel).
