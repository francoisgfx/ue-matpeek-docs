---
title: Troubleshooting and FAQ
nav_order: 15
description: "Fixes for common MatPeek problems, and answers to frequent questions."
---

# Troubleshooting and FAQ

## The MatPeek mode or toolbar button does not appear

- Check **Edit > Plugins**: search for *MatPeek*, make sure it is enabled, and restart the editor.
- Check the engine version: MatPeek supports 5.6, 5.7 and 5.8. Each version has its own build.
- Open **Window > Output Log** and search for `MatPeek`: loading errors are reported there.

## The panel shows "Hover over an object" over a mesh

- The object may have no collision, so the chosen sampling mode skips it. Set the **Sampling mode** to **Auto** or **Hit Proxy**.
- Translucent objects without collision are not detected.

## The slot or material looks wrong

1. Read the **Method** and **Note** lines. They tell you how the result was found.
2. If you changed the **Sampling mode**, set it back to **Auto**.
3. Compare **Hit Proxy** (what is drawn) with **World Trace** (what the collision says). If they disagree on a static mesh, its collision does not match what you see.
4. On the cut-out part of a *Masked* material, use Auto or Hit Proxy. The other modes report the masked slot.

See [Sampling modes](05-sampling-modes.md).

## No decal listed where I see one

Decals are listed only where MatPeek knows the exact 3D spot. It does not on skeletal meshes and Geometry Caches, nor in Hit Proxy mode. Also check that the surface has *Receives Decals* on. See [Decals](06-supported-surfaces.md#decals).

## Ctrl+Shift+M does nothing

- The MatPeek mode must be active, and a material must be picked.
- The shortcut does not work while you type in a text box, or in a window other than the main editor window.
- Check that the shortcut was not changed or taken by another command: see [Change a shortcut](08-keyboard-shortcuts.md#change-a-shortcut).

## The Sequencer submenu is greyed out

Open a Level Sequence in Sequencer first. Then hover and lock the surface. The submenu's tooltip tells you what is missing. See [Sequencer](04-right-click-actions.md#sequencer).

## I created a collection but do not see it

The **Collections** list of the Content Browser is collapsed by default. Open it in the Content Browser's sources panel.

## No tooltip in the Static Mesh editor

The mesh may use simple collision only. Or the hovered section may have *Enable Collision* off. See [Static Mesh editor](07-mesh-editors.md#static-mesh-editor).

## My Python entry does not appear

- Is the **Python Editor Script Plugin** enabled?
- Is the file named exactly `init_unreal.py`, in `Content/Python/` of the project? Check the Output Log for Python errors at start-up.
- Is the menu name spelled exactly, for example `MatPeek.MaterialEntry`? Remember that an entry on the texture menu only shows on texture entries.
- Did you register the section before the entry, or use an existing section (`AssetActions`)?

See [Customizing with Python](09-customizing-with-python.md).

## Still stuck?

See [how to get support](../SUPPORT.md).
