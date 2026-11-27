---
title: The MatPeek panel
parent: Level viewport
nav_order: 1
permalink: /docs/level-viewport/panel/
---

# The MatPeek panel
{: .no_toc }

1. TOC
{:toc}

---

The panel opens when you enter the MatPeek mode and closes when you leave it. Closing the panel tab also leaves the mode and returns to *Selection Mode*. The panel updates about ten times per second while you hover.

{% include screenshot.html file="panel-overview.png" alt="The full MatPeek panel with every section filled: mesh, parent Blueprint, material hierarchy, decals, textures and status" caption="The panel, from top to bottom: mesh, parent Blueprint, material hierarchy, decals, textures, status." %}

Every entry of the panel (mesh, Blueprint, material, decal, texture) has a thumbnail and works the same way:

- **Double-click** opens the asset in its editor.
- **Right-click** opens a menu of actions. See [Right-click actions]({{ '/docs/level-viewport/right-click-actions/' | relative_url }}).

## Mesh

The top entry describes what is under the cursor.

| Line | Example | Meaning |
|---|---|---|
| Name | `SM_Chair` | The mesh asset (Static Mesh, Skeletal Mesh). When the component has no mesh asset, for example a Geometry Cache, the component type is shown instead. |
| Actor | `Actor: SM_Chair_01` | The actor's label, as in the Outliner. |
| Component | `Component: StaticMeshComponent0` | The component that was hit, useful on actors made of several meshes. |
| Path | `/Game/Meshes/SM_Chair` | The asset path. |

When nothing is under the cursor, the panel shows **Hover over an object**.

## Parent Blueprint

If the actor was spawned from a Blueprint, a second entry under the mesh shows that Blueprint (`Parent — Blueprint`). Only the Blueprint that made the actor's class is shown, not the whole inheritance chain. Double-click it to open the Blueprint editor.

## Material hierarchy

The material on the hovered triangle, then its parents, up to the master material.

| Role | Example | Meaning |
|---|---|---|
| **Hit** | `MI_Wood_Oak_Dark` | The material on the surface. Its extra line, for example `Element 2 (BodyMaterial)`, gives the material slot number on the mesh and the slot name. |
| **Parent** | `MI_Wood_Oak` | A material instance the one above was made from. There can be several. |
| **Master** | `M_Wood` | The material at the top of the chain. A plain material applied directly shows a single *Master* entry. |

Each entry also says whether it is a **Material** or a **Material Instance**, and shows its asset path.

{% include screenshot.html file="panel-material-hierarchy.png" alt="Material Hierarchy section with a hit material instance, a parent instance and the master material" caption="Hit material with its slot, a parent instance, and the master material." %}

### Dynamic material instances

Materials created while the editor runs, for example by a Sequencer material track or by a Blueprint that makes a *Dynamic Material Instance*, are picked too. The hit entry is the dynamic instance, and the parents lead back to the material asset it was created from.

A dynamic instance is not an asset saved in the Content Browser, so on its entry **Open**, **Find in Content Browser** and **Collection** are greyed out and double-click does nothing. Its parents are normal assets. The <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> shortcut syncs the first parent that is an asset.

## Decals

The decals projected at the hovered point, one entry per decal, with the decal's material and its actor (`Decal — Actor: DecalActor`). When there is none, the section shows **No decal at this point**. The section sits above the textures because the texture list can be long.

How decals are found, and when they cannot be: [Decals]({{ '/docs/level-viewport/decals/' | relative_url }}).

## Textures

Every texture parameter of the hit material, including the ones it inherits from its parents.

| Line | Example | Meaning |
|---|---|---|
| Parameter | **BaseColor** | The texture parameter name in the material. |
| Texture | `T_Wood_BaseColor — Override` | The texture used, and where it is set. **Override**: set on the hit material itself. **Inherited**: comes from a parent. |
| Path | `/Game/Textures/T_Wood_BC` | The texture's asset path. |

A material without texture parameters shows **No texture parameters**.

{: .note }
The list shows texture **parameters**. A texture sampled directly in the material graph, without a parameter, is not listed.

## Status

The bottom of the panel tells you what MatPeek is doing.

| Line | Meaning |
|---|---|
| **Status** | `Hover over an object`, `Active — click to lock`, or `Locked — click viewport to unlock`. |
| **Method** | Which technique found the material, for example `Auto (Hit Proxy)` or `World Trace`. See [Sampling modes]({{ '/docs/level-viewport/sampling-modes/' | relative_url }}). |
| **Note** | Shown only when the result needs an explanation: the selected mode could not be used on this component and another one ran instead, or the surface is a landscape. |
| **Mode** | The sampling mode drop-down. The default, **Auto**, is right in almost every case. The choice is kept when you leave and re-enter the mode during the editor session. |

{% include screenshot.html file="panel-status-note.png" alt="Status section with the Note line visible, explaining that CPU Raycast was replaced by a Component Trace" caption="The Note line explains a result that needs it." %}
