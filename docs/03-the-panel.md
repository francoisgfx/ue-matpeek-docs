---
title: The MatPeek panel
nav_order: 4
description: "What each part of the MatPeek panel shows: mesh, Blueprint, material hierarchy, decals, textures and status."
---

# The MatPeek panel

In the level viewport, MatPeek is an editor mode, like Landscape or Foliage. Choose **MatPeek** in the mode selector of the level editor to open its panel. The panel closes when you leave the mode. Closing the panel tab also leaves the mode and goes back to *Selection Mode*.

![The full MatPeek panel with every section filled: mesh, parent Blueprint, material hierarchy, decals, textures and status](images/panel-overview.png)

Every entry of the panel (mesh, Blueprint, material, decal, texture) has a thumbnail. They all work the same way:

- **Double-click** opens the asset in its editor.
- **Right-click** opens a menu of actions. See [Right-click actions](04-right-click-actions.md).

Hovering never selects anything. Your selection does not change what MatPeek shows either.

## Lock a result

The panel follows the cursor. So the result changes as soon as you move toward the panel. To keep it:

- **Click** in the viewport over the surface. The status line becomes `Locked — click viewport to unlock`. The panel stops updating.
- **Click** in the viewport again to unlock.

Clicking empty space does not lock anything. While a result is locked, every action of the panel works: open assets, right-click menus, Sequencer tracks, collections.

## Mesh

The top entry describes what is under the cursor.

| Line | Example | Meaning |
|---|---|---|
| Name | `SM_Chair` | The mesh asset (Static Mesh or Skeletal Mesh). Some components have no mesh asset, for example a Geometry Cache. The component type is shown instead. |
| Actor | `Actor: SM_Chair_01` | The actor's name, as in the Outliner. |
| Component | `Component: StaticMeshComponent0` | The component under the cursor. Useful on actors made of several meshes. |
| Path | `/Game/Meshes/SM_Chair` | The asset path. |

When nothing is under the cursor, the panel shows **Hover over an object**.

## Parent Blueprint

If the actor comes from a Blueprint, a second entry shows that Blueprint (`Parent — Blueprint`). Only the Blueprint of the actor's class is shown, not the Blueprints it inherits from. Double-click it to open the Blueprint editor.

## Material hierarchy

The material on the hovered triangle, then its parents, up to the master material.

| Role | Example | Meaning |
|---|---|---|
| **Hit** | `MI_Wood_Oak_Dark` | The material on the surface. Its extra line, for example `Element 2 (BodyMaterial)`, gives the slot number on the mesh and the slot name. |
| **Parent** | `MI_Wood_Oak` | The material instance that the one above was made from. There can be several. |
| **Master** | `M_Wood` | The material at the top of the chain. A plain material shows a single *Master* entry. |

Each entry also says whether it is a **Material** or a **Material Instance**, and shows its asset path.

![Material Hierarchy section with a hit material instance, a parent instance and the master material](images/panel-material-hierarchy.png)

### Dynamic material instances

A dynamic material instance is a material created on the fly, not saved in the Content Browser. Sequencer material tracks and some Blueprints create them. MatPeek picks them too. The hit entry is the dynamic instance. Its parents lead back to the material asset it was made from.

Because it is not a saved asset, some actions do not apply to it:

- **Open**, **Find in Content Browser** and **Collection** are greyed out.
- Double-click does nothing.

Its parents are normal assets. The Ctrl+Shift+M shortcut shows the first parent that is an asset.

## Decals

The decals projected on the hovered spot, one entry per decal. Each entry shows the decal's material and its actor (`Decal — Actor: DecalActor`). When there is none, the section shows **No decal at this point**. The section sits above the textures because the texture list can be long.

How decals are found, and when they cannot be: [Decals](06-supported-surfaces.md#decals).

## Textures

Every texture parameter of the hit material, including the ones it gets from its parents.

| Line | Example | Meaning |
|---|---|---|
| Parameter | **BaseColor** | The texture parameter name in the material. |
| Texture | `T_Wood_BaseColor — Override` | The texture used, and where it is set. **Override**: set on the hit material itself. **Inherited**: comes from a parent. |
| Path | `/Game/Textures/T_Wood_BC` | The texture's asset path. |

A material without texture parameters shows **No texture parameters**.

> **Note:** The list shows texture **parameters** only. A texture used directly in the material graph, without a parameter, is not listed.

## Status

The bottom of the panel tells you what MatPeek is doing.

| Line | Meaning |
|---|---|
| **Status** | `Hover over an object`, `Active — click to lock`, or `Locked — click viewport to unlock`. |
| **Method** | How the material was found, for example `Auto (Hit Proxy)` or `World Trace`. See [Sampling modes](05-sampling-modes.md). |
| **Note** | Shown only when the result needs an explanation. For example, the chosen sampling mode could not be used and another one ran instead. Or the surface is a landscape. |
| **Sampling mode** | The drop-down that chooses how MatPeek finds the material. Keep **Auto**, the default. Your choice is kept until you close the editor. |

![Bottom of the panel: the Status line says Active, click to lock, the Method line says Auto (Hit Proxy), and the sampling mode drop-down is set to Auto](images/panel-status-note.png)

Next: [Right-click actions](04-right-click-actions.md).
