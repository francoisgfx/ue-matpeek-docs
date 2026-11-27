---
title: Troubleshooting
nav_order: 7
permalink: /docs/troubleshooting/
---

# Troubleshooting
{: .no_toc }

1. TOC
{:toc}

---

## The MatPeek mode or toolbar button does not appear

- Check **Edit → Plugins**: search for *MatPeek*, make sure it is enabled, and restart the editor.
- Check the engine version: MatPeek supports 5.6, 5.7 and 5.8. Each version has its own build.
- Open **Window → Output Log** and search for `MatPeek`: loading and build errors are reported there.
- Source install: make sure the project was built after copying the plugin (see [Installation]({{ '/docs/getting-started/installation/' | relative_url }}#install-from-source-into-one-project)).

## The panel shows "Hover over an object" over a mesh

- The result may be **locked** on nothing: click once in the viewport.
- The object may have no collision and be skipped by the selected mode. Switch the **Mode** to **Auto** or **Hit Proxy**.
- Translucent objects without collision are not detected.

## The slot or material looks wrong

1. Read the **Method** and **Note** lines: they tell you how the result was found.
2. Switch the **Mode** to **Auto** (the default) if you changed it.
3. Compare **Hit Proxy** (what is drawn) with **World Trace** (what the collision says). If they disagree on a static mesh, its collision does not match its render mesh.
4. On the cut-out part of a *Masked* material, ray-based modes report the masked slot. Use Auto or Hit Proxy.

See [Sampling modes]({{ '/docs/level-viewport/sampling-modes/' | relative_url }}).

## No decal listed where I see one

Decals are listed only where MatPeek knows the 3D point: not on skeletal meshes or Geometry Caches, and not in Hit Proxy mode. Also check that the surface has *Receives Decals* on. See [Decals]({{ '/docs/level-viewport/decals/' | relative_url }}).

## Ctrl+Shift+M does nothing

- The MatPeek mode must be active, and a material must be picked.
- The shortcut does not work while you type in a text box, or in a window other than the main editor window.
- Check that the chord was not changed in **Edit → Editor Preferences → Keyboard Shortcuts → MatPeek**.

## The Sequencer submenu is greyed out

Open a Level Sequence in Sequencer first, then hover and lock the surface. Its tooltip tells you which condition is missing. See [Sequencer]({{ '/docs/level-viewport/right-click-actions/' | relative_url }}#sequencer).

## I created a collection but do not see it

The **Collections** list of the Content Browser is collapsed by default: open it in the Content Browser's sources panel.

## No tooltip in the Static Mesh editor

The mesh may use simple collision only, or the hovered section may have *Enable Collision* off. See [Static Mesh editor]({{ '/docs/mesh-editors/' | relative_url }}#static-mesh-editor).

## My Python entry does not appear

- Is the **Python Editor Script Plugin** enabled?
- Is the file named exactly `init_unreal.py` and placed in `Content/Python/` of the project? Check the Output Log for Python errors at start-up.
- Is the menu name spelled exactly, for example `MatPeek.MaterialEntry`? An entry on the texture menu only shows on texture entries.
- Did you register the section before the entry, or use an existing section (`AssetActions`)?

See [Customizing with Python]({{ '/docs/scripting/' | relative_url }}).

## Still stuck?

[Open an issue](https://github.com/francoisgfx/ue-matpeek-docs/issues) with your engine version, operating system, what you hovered, and the *Method* and *Note* lines of the panel. A screenshot of the panel helps a lot.
