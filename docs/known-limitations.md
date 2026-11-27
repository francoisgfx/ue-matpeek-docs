---
title: Known limitations
nav_order: 6
permalink: /docs/known-limitations/
---

# Known limitations
{: .no_toc }

1. TOC
{:toc}

---

## Level viewport

**Landscape layers.** The landscape material is shown, but not the layer painted under the cursor: layers are blended by weight, not assigned per triangle. The *Note* line says so.

**Nanite meshes.** Traces use the Nanite fallback mesh. It keeps the section boundaries, so the slot is right in practice, but it can differ slightly from the full-detail Nanite surface.

**Geometry Cache.** The slot is right, but the result is per mesh batch, not per triangle. Physics traces go through Geometry Caches (they have no collision); Auto and Hit Proxy find them.

**Painted foliage outside Auto and CPU Raycast.** Painted foliage has no collision by default. In **Hit Proxy** mode every instance shows slot 0, **Component Trace** shows nothing, and **World Trace** shows what is behind the foliage. The CPU ray test used by Auto and CPU Raycast reads the LOD forced on the component (or its minimum LOD), so on the outline of an instance drawn at a lower LOD the result can be slightly off.

**Translucent objects without collision** are not detected.

**Decals** are found with a box test, only where MatPeek knows the 3D point under the cursor. See [Decals]({{ '/docs/level-viewport/decals/' | relative_url }}#limits).

**CPU Raycast on skeletal meshes.**
- Slower than the other modes on high-poly meshes, and more so while an animation plays, because every vertex is posed again when the pose changes.
- On the outline of a mesh the ray can miss; the Hit Proxy result is then shown and the *Method* line says so.
- Opacity masks are not read: on the cut-out part of a *Masked* material it reports the masked slot, not the surface seen through it. Auto reports the visible one.
- Meshes with simulating cloth were not tested.

**Keyboard shortcuts in other windows.** MatPeek's shortcuts work only in the main editor window and not while a text box has the focus. See [Where shortcuts work]({{ '/docs/level-viewport/locking-and-shortcuts/' | relative_url }}#where-shortcuts-work).

**Script menus.** The *Collection* and *Sequencer* submenus cannot be extended from Python or Blueprints.

## Mesh editors

**Static Mesh editor needs per-triangle collision.** The slot is found on the mesh's collision, so:
- a section with *Enable Collision* off cannot be picked (no tooltip);
- a mesh using *Use Simple Collision As Complex* shows *Material slot not available*.

See [Static Mesh editor]({{ '/docs/mesh-editors/' | relative_url }}#static-mesh-editor).

**macOS.** The tooltip window is destroyed and created again as you hover, so a slight flicker is possible.

## Engine versions

MatPeek is built and tested on **Unreal Engine 5.6, 5.7 and 5.8**, each on its own. Later versions have not been checked yet. UE 5.5 and earlier are not supported.
