---
title: Known limitations
nav_order: 14
description: "What MatPeek cannot do yet, and how to work around it."
---

# Known limitations

## The ones you will meet first

**Landscape layers.** The landscape material is shown, but not the layer painted under the cursor. Layers are blended together, not assigned per triangle. The *Note* line says so.

**Static Mesh editor needs per-triangle collision.** In the Static Mesh editor, the slot is found on the mesh's collision. So:

- a section with *Enable Collision* off cannot be picked (no tooltip);
- a mesh using *Use Simple Collision As Complex* shows *Material slot not available*.

See [Static Mesh editor](07-mesh-editors.md#static-mesh-editor) for the fix.

**Decals on characters.** Decals are listed only where MatPeek knows the exact 3D spot under the cursor. It does not know it on Skeletal Meshes and Geometry Caches, nor in Hit Proxy mode. Decals are also found with a box test: a decal is listed even where its texture is transparent. See [Decals](06-supported-surfaces.md#decal-limits).

## Level viewport

**Painted foliage outside Auto and CPU Raycast.** Painted foliage has no collision by default. So in the other modes:

- **Hit Proxy** shows slot 0 for every instance;
- **Component Trace** shows nothing;
- **World Trace** shows what is behind the foliage.

Auto and CPU Raycast test the hovered instance directly. They read one LOD of the foliage. On the outline of an instance drawn at a lower LOD, the result can be slightly off.

**Nanite meshes.** Traces use the Nanite fallback mesh. It keeps the same slots, so the slot is right in practice. Its shape can differ slightly from the full-detail Nanite surface.

**Geometry Cache.** The slot is right, but not per triangle: the result is per mesh batch. Traces do not see Geometry Caches (they have no collision). Auto and Hit Proxy find them.

**Translucent objects without collision** are not detected.

**CPU Raycast on skeletal meshes.**

- Slower than the other modes on high-poly meshes, more so while an animation plays.
- On the outline of a mesh the ray can miss. The Hit Proxy result is then shown, and the *Method* line says so.
- It ignores opacity masks. On the cut-out part of a *Masked* material, it reports the masked slot, not the surface seen through it. Auto reports the visible one.
- On a mesh with simulating cloth, use Hit Proxy instead.

**Keyboard shortcuts in other windows.** MatPeek's shortcuts work only in the main editor window. They do nothing while a text box has the focus. See [Where shortcuts work](08-keyboard-shortcuts.md#where-shortcuts-work).

**Script menus.** The *Collection* and *Sequencer* submenus cannot be extended from Python or Blueprints.

## Mesh editors

**macOS.** The tooltip window is rebuilt as you hover, so a slight flicker is possible.

## Engine versions

MatPeek supports **Unreal Engine 5.6, 5.7 and 5.8**, each with its own build. Later versions have not been checked yet. UE 5.5 and earlier are not supported.

Next: [Troubleshooting and FAQ](14-troubleshooting.md).
