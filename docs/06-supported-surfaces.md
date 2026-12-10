---
title: Supported surfaces and decals
nav_order: 7
---

# Supported surfaces and decals

## Surfaces

| Surface | Actor & component | Material | Exact slot per triangle | Notes |
|---|:---:|:---:|:---:|---|
| **Static Mesh** | ✓ | ✓ | ✓ | Best support, including meshes with many materials and sections with collision turned off. |
| **Nanite Static Mesh** | ✓ | ✓ | ✓ | Traces use the Nanite fallback mesh, which keeps the same slots. |
| **Skeletal Mesh** | ✓ | ✓ | ✓ | Read on the LOD that is drawn, with that LOD's material slots. No collision needed. |
| **Instanced Static Mesh / HISM** | ✓ | ✓ | ✓ | Placed instanced meshes, with several materials. |
| **Painted foliage** | ✓ | ✓ | ✓ in Auto and CPU Raycast | Foliage has no collision by default. MatPeek tests the hovered instance directly. |
| **Landscape** | ✓ | ✓ | — | The landscape material is shown. The painted layer under the cursor is not identified. A *Note* line says so. |
| **BSP brushes** | ✓ | ✓ | per surface | The material of the brush surface under the cursor. No slot number. |
| **Geometry Cache** | ✓ | ✓ | per batch | The slot is right, but not per triangle. Traces do not see Geometry Caches. |
| **Decals** | listed | listed | — | Listed in their [own section](#decals), not picked as a surface. |
| **Translucent without collision** | — | — | — | Not detected. |

![Hovering a skeletal mesh character, the panel shows the slot of the hovered body part](images/surfaces-skeletal-mesh.png)

![Hovering a painted foliage instance, the panel shows the leaf material with Method Auto (CPU Raycast)](images/surfaces-foliage.png)

![Hovering a landscape, the Note line says the painted layer is not identified](images/surfaces-landscape.png)

## Decals

A decal has no geometry of its own. The engine projects its material onto every surface inside the decal's box. So MatPeek does not pick a decal as a surface. It finds the surface under the cursor first. Then it lists every decal whose box contains that spot, in the **Decals** section.

![Decals section listing one decal with its material thumbnail and its actor](images/decals-section.png)

Each decal entry shows the decal's material, the decal actor and the material's path. It works like any other entry:

- Double-click to open the material.
- Right-click for **Open**, **Find in Content Browser**, **Copy Asset Path** and **Collection**. There is no Sequencer submenu on decals.

When there is no decal on that spot, the section shows **No decal at this point**.

### Decal limits

- **Box test only.** A decal is listed anywhere inside its box, even where its texture is transparent. MatPeek does not read the decal's texture.
- **Needs the exact 3D spot under the cursor.** MatPeek does not know it on Skeletal Meshes and Geometry Caches, nor in **Hit Proxy** mode. No decal is listed there.
- **Surface settings are respected.** A surface with *Receives Decals* off never lists a decal. Hidden decals are skipped.

See [Sampling modes](05-sampling-modes.md) for how each surface is read, and [Known limitations](13-known-limitations.md) for the edge cases.

Next: [Mesh editors](07-mesh-editors.md).
