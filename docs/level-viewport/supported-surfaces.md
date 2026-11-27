---
title: Supported surfaces
parent: Level viewport
nav_order: 5
permalink: /docs/level-viewport/supported-surfaces/
---

# Supported surfaces

| Surface | Actor & component | Material | Exact slot per triangle | Notes |
|---|:---:|:---:|:---:|---|
| **Static Mesh** | ✓ | ✓ | ✓ | Best support, including meshes with many materials and sections whose collision is turned off. |
| **Nanite Static Mesh** | ✓ | ✓ | ✓ | Traces use the Nanite fallback mesh, which keeps the section boundaries. |
| **Skeletal Mesh** | ✓ | ✓ | ✓ | Read in the LOD that is drawn, with the LOD's material remapping applied. Works without per-poly collision. |
| **Instanced Static Mesh / HISM** | ✓ | ✓ | ✓ | Placed instanced meshes, with several materials. |
| **Painted foliage** | ✓ | ✓ | ✓ in Auto and CPU Raycast | Foliage has no collision by default; the hovered instance is tested on the CPU. |
| **Landscape** | ✓ | ✓ | — | The landscape material is shown. The layer painted under the cursor is not identified (a *Note* line says so). |
| **BSP brushes** | ✓ | ✓ | per surface | The material of the brush surface under the cursor. Same result in every mode; no slot number. |
| **Geometry Cache** | ✓ | ✓ | per batch | The slot is right; the result is per mesh batch, not per triangle. Not available with physics traces. |
| **Decals** | listed | listed | — | Not picked as a surface: the decals projected at the hovered point are [listed in their own section]({{ '/docs/level-viewport/decals/' | relative_url }}). |
| **Translucent without collision** | — | — | — | Not detected. |

{% include screenshot.html file="surfaces-skeletal-mesh.png" alt="Hovering a skeletal mesh character, the panel shows the slot of the hovered body part" caption="Skeletal mesh: the slot of the part under the cursor." %}

{% include screenshot.html file="surfaces-foliage.png" alt="Hovering a painted foliage instance, the panel shows the leaf material with Method Auto (CPU Raycast)" caption="Painted foliage: Auto finds the slot of the hovered instance." %}

{% include screenshot.html file="surfaces-landscape.png" alt="Hovering a landscape, the Note line says the painted layer is not identified" caption="Landscape: the landscape material, with a note." %}

See the [sampling modes]({{ '/docs/level-viewport/sampling-modes/' | relative_url }}) for how each surface is resolved, and [Known limitations]({{ '/docs/known-limitations/' | relative_url }}) for the edge cases.
