---
title: Mesh editors
nav_order: 4
permalink: /docs/mesh-editors/
---

# Static Mesh and Skeletal Mesh editors
{: .no_toc }

1. TOC
{:toc}

---

In the **Static Mesh** and **Skeletal Mesh** asset editors, MatPeek adds a **MatPeek** toggle button to the toolbar. When it is on, it tells you which material slot you are hovering on the mesh, and highlights a slot when you click it.

{% include screenshot.html file="mesh-editor-toolbar-button.png" alt="Static Mesh editor toolbar with the MatPeek toggle button" caption="The MatPeek button in the Static Mesh editor toolbar." %}

## Use it

1. Open a Static Mesh or Skeletal Mesh asset.
2. Click **MatPeek** in the toolbar. The button stays pressed while it is on.
3. Move the mouse over the mesh in the preview viewport. A tooltip next to the cursor shows:
   - the slot: `Element 2 (BodyMaterial)`, the slot number and its name;
   - the material: `Material: MI_Body`, and its asset path (`Material: None` and `N/A` when the slot is empty).
4. **Click** the mesh to highlight the slot under the cursor. This is the same highlight as the slot's **Highlight** check box in the Details panel. Click the same slot again to clear it.
5. Click **MatPeek** in the toolbar again to turn it off. The highlight is cleared.

{% include screenshot.html file="mesh-editor-tooltip.png" alt="Tooltip next to the cursor with Element, slot name, material and path" caption="The tooltip shows the slot and its material." %}

{% include screenshot.html file="mesh-editor-highlight.png" alt="A material slot highlighted in the Static Mesh editor after a click" caption="Click to highlight a slot (Static Mesh editor: the slot is drawn filled in orange)." %}

Good to know:

- Dragging to move the camera is not a click: only a short press and release highlights.
- The tooltip moves to the other side of the cursor near the edges of the screen, so it stays readable.
- No tooltip is shown while you drag something else across the viewport (a scroll bar, the timeline).
- With several mesh editors open, each one has its own button; the tooltip follows the editor under the cursor.
- Orthographic views (Front, Top, ...) work too.

## Static Mesh editor

The slot is found by tracing the mesh's **collision**, so it depends on how the mesh's collision is set up:

- **Sections with *Enable Collision* off** cannot be picked: no tooltip appears over them.
- **A mesh using *Use Simple Collision As Complex*** has no per-triangle collision. The tooltip then shows **Material slot not available** — *This mesh has no per-face collision.* To pick slots on it, set **Collision Complexity** to *Project Default* or *Use Complex Collision As Simple* in the mesh's Details while you inspect it.

{% include screenshot.html file="mesh-editor-no-face-collision.png" alt="Tooltip saying Material slot not available, This mesh has no per-face collision" caption="A mesh with simple collision only." %}

## Skeletal Mesh editor

The slot is read from what is drawn, so collision does not matter. It is read in the LOD the editor shows, with the LOD's material remapping applied: switch LODs in the viewport and the tooltip follows.

**Preview assets** attached to a bone or socket (Skeleton Tree → *Add Preview Asset*) are picked too: hovering one shows its own slots, and a click highlights that asset, not the edited mesh. Only one slot is highlighted at a time.
