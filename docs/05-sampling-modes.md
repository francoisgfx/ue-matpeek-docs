---
title: Sampling modes
nav_order: 6
description: "How MatPeek finds the surface under the cursor: Auto, World Trace, Component Trace, Hit Proxy and CPU Raycast."
---

# Sampling modes

> **In short: keep Auto.** Auto is the default. It picks the most reliable technique for each kind of surface. The other modes are for special cases and for checking a result.

The **Sampling mode** drop-down at the bottom of the panel chooses how MatPeek finds the material under the cursor. The **Method** line above it tells you how the result you see was found.

![The Sampling mode drop-down open with Auto, World Trace, Component Trace, Hit Proxy and CPU Raycast](images/sampling-mode-dropdown.png)

## Three words to know

| Word | Meaning |
|---|---|
| **Hit Proxy** | What the editor draws under the cursor. It is what you see on screen. |
| **Trace** | An invisible ray shot into the level. It hits the **collision** of the objects, not what is drawn. |
| **Collision** | The simplified shape the engine uses for physics. It can differ from what you see, or be missing. |

## The modes

| Mode | What it looks at | Use it for |
|---|---|---|
| **Auto** (default) | What you see first, then a trace to get the exact slot. | Everyday use. |
| **World Trace** | The collision of the level. | Seeing what a gameplay trace or a projectile would hit. |
| **Component Trace** | The collision of the hovered object only. Objects in front or behind are ignored. | An object without collision in the level, but with detailed collision of its own. |
| **Hit Proxy** | What is drawn under the cursor, to the pixel. | Skeletal meshes. The result closest to what you see. |
| **CPU Raycast** | The triangles of the mesh, tested one by one. | Checking a result on a skeletal mesh or on painted foliage. |

## When to switch mode

| Situation | Try |
|---|---|
| You want to know what a gameplay trace or a projectile would hit | **World Trace** |
| Another object is in front of the one you want | **Component Trace** |
| Auto and World Trace disagree on a static mesh | Compare **Hit Proxy** and **World Trace** |
| A skeletal mesh with LODs, clothing or skin weight profiles | **Hit Proxy**, or **CPU Raycast** to cross-check |

> **Note:** **CPU Raycast is slow on high-poly skeletal meshes**, more so while an animation plays. Use **Hit Proxy** for skeletal meshes day to day.

All modes also work in orthographic views (Top, Front, Left, ...).

## Details

This part explains how the modes work. You do not need it for everyday use.

### Why Auto works best

Each technique has blind spots. Auto starts with what you see, then adds detail where another technique is more precise.

- **Traces depend on collision.** Skeletal meshes use simple capsules and boxes. Painted foliage has no collision by default. Geometry Caches and translucent objects have none. A trace goes through them and reports what is behind.
- **Some static meshes have no per-triangle collision.** This is the case with *Use Simple Collision As Complex*. A trace then cannot tell which slot was hit. Auto keeps what it sees in that case.
- **The Hit Proxy looks a few pixels around the cursor.** Right on the outline of a mesh, it can name the mesh while the exact ray just misses it.
- **Rays ignore opacity masks.** On the cut-out part of a *Masked* material, World Trace, Component Trace and CPU Raycast report the masked slot. Auto and Hit Proxy report the surface you see through the hole.

### How each mode works

| Mode | How it works |
|---|---|
| **Auto** | Uses the Hit Proxy first. On static meshes, a World Trace confirms the exact slot. On instanced meshes and foliage without collision, the triangles of the hovered instance are tested on the CPU. |
| **World Trace** | A physics trace into the level. It returns the triangle hit, which gives the material slot. |
| **Component Trace** | The same trace, against the hovered component only. |
| **Hit Proxy** | Reads the editor's picking buffer: the object and section drawn under the cursor. |
| **CPU Raycast** | Tests the cursor ray against the mesh triangles on the CPU. On a skeletal mesh it uses the posed triangles. On instanced meshes and foliage it uses the hovered instance. |

### Reading the Method line

| Method | Meaning |
|---|---|
| `Auto (Hit Proxy)` | Auto used what is drawn under the cursor. |
| `Auto (World Trace)` | Auto confirmed the slot with a trace on the same object. |
| `Auto (CPU Raycast)` | Auto tested the triangles of the hovered instance (instanced mesh or foliage without collision). |
| `Auto (Component Trace)` | Auto fell back to a trace on the hovered object. |
| `Auto (Hit Proxy, no material)` | The object was found, but no material. |
| `Hit Proxy (BSP surface)` | A BSP brush surface. The same in every mode. |
| `Component Trace (static mesh)` | CPU Raycast was chosen, but a plain static mesh is traced instead. A *Note* line says so. |
| `Hit Proxy (CPU Raycast not available)` | CPU Raycast cannot read this type of object, so the Hit Proxy was used. A *Note* line says so. |
| `Hit Proxy (CPU ray hit no triangle)` | On the outline of a skeletal mesh the ray missed, so the Hit Proxy was used. A *Note* line says so. |

Next: [Supported surfaces and decals](06-supported-surfaces.md).
