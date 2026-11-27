---
title: Decals
parent: Level viewport
nav_order: 6
permalink: /docs/level-viewport/decals/
---

# Decals

A decal has no geometry of its own: the engine projects its material onto every surface inside the decal's box. So MatPeek does not pick a decal as a surface. It first finds the surface under the cursor, then lists in the **Decals** section every decal whose projection box contains the hovered point.

{% include screenshot.html file="decals-section.png" alt="Decals section listing one decal with its material thumbnail and its actor" caption="A decal projected at the hovered point." %}

Each decal entry shows the decal's material, the decal actor, and the material's path. It works like any other entry: double-click to open the material, right-click for **Open**, **Find in Content Browser**, **Copy Asset Path** and **Collection**. There is no Sequencer submenu on decals.

When there is no decal at the point, the section shows **No decal at this point**.

## Limits

- **Box test only.** A decal is listed anywhere inside its projection box, even where its texture is transparent or faded out. The decal's texture is not read.
- **Needs the 3D point under the cursor.** Decals are not listed on Skeletal Meshes and Geometry Caches, nor in **Hit Proxy** mode: there MatPeek knows which object is under the cursor but not the exact point.
- **Surface settings are respected.** A surface with *Receives Decals* off never lists a decal, and hidden decals are skipped.
