---
title: Mesh editors
nav_order: 8
---

# Static Mesh and Skeletal Mesh editors

In the **Static Mesh** and **Skeletal Mesh** asset editors, MatPeek adds a **MatPeek** button to the toolbar. When it is on, it tells you which material slot is under the cursor. Click the mesh to highlight that slot.

![Static Mesh editor toolbar with the MatPeek toggle button](images/mesh-editor-toolbar-button.png)

## Use it

1. Open a Static Mesh or Skeletal Mesh asset.
2. Click **MatPeek** in the toolbar. The button stays pressed while it is on.
3. Move the mouse over the mesh in the preview viewport. A tooltip next to the cursor shows:
   - the slot: `Element 2 (BodyMaterial)`, the slot number and its name;
   - the material: `Material: MI_Body`, and its asset path (`Material: None` and `N/A` when the slot is empty).
4. **Click** the mesh to highlight the slot under the cursor. It is the same highlight as the slot's **Highlight** check box in the Details panel. Click the same slot again to clear it.
5. Click **MatPeek** in the toolbar again to turn it off. The highlight is cleared.

![Tooltip next to the cursor with Element, slot name, material and path](images/mesh-editor-tooltip.png)

![A material slot highlighted in the Static Mesh editor after a click](images/mesh-editor-highlight.png)

Good to know:

- Dragging to move the camera is not a click. Only a short press and release highlights.
- Near the edges of the screen, the tooltip moves to the other side of the cursor, so it stays readable.
- No tooltip is shown while you drag something else, such as a scroll bar or the timeline.
- With several mesh editors open, each one has its own button. The tooltip follows the editor under the cursor.
- Orthographic views (Front, Top, ...) work too.

## Static Mesh editor

Here the slot is found on the mesh's **collision**. So it depends on how the collision is set up:

- **Sections with *Enable Collision* off** cannot be picked. No tooltip appears over them.
- **A mesh using *Use Simple Collision As Complex*** has no per-triangle collision. The tooltip shows **Material slot not available** — *This mesh has no per-face collision.*

To pick slots on such a mesh, change its **Collision Complexity** in the Details panel while you inspect it. Set it to *Project Default* or *Use Complex Collision As Simple*.

![Tooltip saying Material slot not available, This mesh has no per-face collision](images/mesh-editor-no-face-collision.png)

## Skeletal Mesh editor

Here the slot is read from what is drawn, so collision does not matter. It is read on the LOD the editor shows. Switch LODs in the viewport and the tooltip follows.

**Preview assets** attached to a bone or socket are picked too (Skeleton Tree > *Add Preview Asset*). Hovering one shows its own slots. A click highlights that asset, not the edited mesh. Only one slot is highlighted at a time.

Next: [Keyboard shortcuts](08-keyboard-shortcuts.md).
