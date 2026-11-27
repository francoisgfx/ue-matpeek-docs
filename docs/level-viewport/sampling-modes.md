---
title: Sampling modes
parent: Level viewport
nav_order: 4
permalink: /docs/level-viewport/sampling-modes/
---

# Sampling modes
{: .no_toc }

1. TOC
{:toc}

---

The **Mode** drop-down at the bottom of the panel chooses how MatPeek finds the material under the cursor. Keep **Auto** unless you are investigating a special case: it combines the other techniques and picks the most reliable result for each kind of surface.

The **Method** line under it always tells you which technique produced the result you see.

{% include screenshot.html file="sampling-mode-dropdown.png" alt="The Mode drop-down open with Auto, World Trace, Component Trace, Hit Proxy and CPU Raycast" caption="The five sampling modes." %}

## The modes

| Mode | How it works | Best for |
|---|---|---|
| **Auto** (default) | Uses the **Hit Proxy** first, then a **World Trace** to confirm the exact slot on static meshes, and a CPU ray test on instanced meshes and foliage that have no collision. | Everyday use. |
| **World Trace** | A physics line trace into the level that returns the triangle hit, which is mapped to its material slot. | Static and Nanite meshes with complex collision. |
| **Component Trace** | A line trace against the hovered component only, ignoring what is in front of or behind it. | Components that are not in the level's collision, but have per-triangle collision of their own. |
| **Hit Proxy** | Reads the editor's per-pixel picking buffer: what is drawn under the cursor, pixel-accurate. | Skeletal meshes; the most faithful to what you see. |
| **CPU Raycast** | Tests the cursor ray against the mesh triangles on the CPU: the posed (skinned) triangles of a skeletal mesh, or the mesh of the hovered instance of an instanced mesh or foliage. | Debugging skeletal meshes, painted foliage. |

## Reading the Method line

| Method | Meaning |
|---|---|
| `Auto (Hit Proxy)` | Auto used the picking buffer. |
| `Auto (World Trace)` | Auto confirmed the slot with a physics trace on the same component. |
| `Auto (CPU Raycast)` | Auto tested the triangles of the hovered instance (instanced mesh or foliage without collision). |
| `Auto (Component Trace)` | Auto fell back to a trace on the hovered component. |
| `Auto (Hit Proxy, no material)` | The object was found but no material could be resolved. |
| `Hit Proxy (BSP surface)` | A BSP brush surface. The same in every mode. |
| `Component Trace (static mesh)` | CPU Raycast was selected, but a plain static mesh is traced instead (a *Note* line says so). |
| `Hit Proxy (CPU Raycast not available)` | CPU Raycast cannot read this type of component; the picking buffer was used (with a *Note*). |
| `Hit Proxy (CPU ray hit no triangle)` | On the outline of a skeletal mesh the ray missed the triangles; the picking buffer was used (with a *Note*). |

## Why Auto works best

Each technique has blind spots. Auto starts with the one that sees exactly what is drawn, then adds detail where another technique is more precise:

- **Physics traces depend on collision.** Skeletal meshes use simple capsules and boxes, painted foliage has no collision by default, Geometry Caches and translucent objects have none. A trace goes through them and reports what is behind.
- **A static mesh with *Use Simple Collision As Complex*** has no per-triangle collision, so a trace cannot tell which slot was hit. Auto keeps the picking-buffer result in that case.
- **The picking buffer looks a few pixels around the cursor.** Right on the outline of a mesh it can name the mesh while the exact cursor ray just misses it.
- **A ray test does not read opacity masks.** On the cut-out part of a *Masked* material, World Trace, Component Trace and CPU Raycast report the masked slot, while the picking buffer (and so Auto) reports the surface you actually see through the hole.

## When to switch mode

| Situation | Try |
|---|---|
| You want to know what a physics query (gameplay trace, projectile) would hit | **World Trace** |
| An object is in front of the one you want, and you know which component you hover | **Component Trace** |
| You suspect Auto and World Trace disagree on a static mesh | Compare **Hit Proxy** and **World Trace** |
| A skeletal mesh with LODs, clothing or skin weight profiles | **Hit Proxy** (or **CPU Raycast** to cross-check) |

{: .note }
**CPU Raycast on skeletal meshes is slower** on high-poly meshes, especially while an animation plays, because every vertex is posed again when the pose changes. Prefer **Hit Proxy** for skeletal meshes in day-to-day work.

All modes also work in orthographic views (Top, Front, Left, ...).
