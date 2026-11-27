---
title: Right-click actions
parent: Level viewport
nav_order: 3
permalink: /docs/level-viewport/right-click-actions/
---

# Right-click actions
{: .no_toc }

1. TOC
{:toc}

---

Right-click any entry of the panel to open its menu. Lock the result first (click in the viewport) so it does not change while you move to the panel.

| Entry | Open · Find · Copy path | Collection | Sequencer |
|---|:---:|:---:|:---:|
| Mesh | ✓ | ✓ | |
| Parent Blueprint | ✓ | ✓ | |
| Material (hit, parent, master) | ✓ | ✓ | ✓ |
| Decal | ✓ | ✓ | |
| Texture | ✓ | ✓ | |

An entry with no object behind it (the mesh entry of a Geometry Cache, a texture parameter with no texture) has no menu.

Your studio can add its own entries to these menus: see [Customizing with Python]({{ '/docs/scripting/' | relative_url }}).

{% include screenshot.html file="menu-material-entry.png" alt="Right-click menu on a material entry with Open, Find in Content Browser, Copy Asset Path, Collection and Sequencer" caption="The right-click menu of a material entry." %}

## Open, Find in Content Browser, Copy Asset Path

| Action | What it does |
|---|---|
| **Open** | Opens the asset in its editor (same as a double-click). |
| **Find in Content Browser** | Selects the asset in the Content Browser. |
| **Copy Asset Path** | Copies the full asset path to the clipboard, for example to paste into a script, a ticket or a chat. |

On an object that is not a saved asset, such as a [dynamic material instance]({{ '/docs/level-viewport/panel/#dynamic-material-instances' | relative_url }}), **Open**, **Find in Content Browser** and **Collection** are greyed out, and their tooltip says why. **Copy Asset Path** still works.

## Collection

Adds the asset to a Content Browser collection, to gather the meshes, materials and textures you are reviewing.

- **New Collection...** — type a name and press <kbd>Enter</kbd>. The collection is created (local to your machine) and the asset is added to it. If the name is not valid or already used, the reason is shown under the text box and the box stays open.
- **Existing collections** — listed by name; click one to add the asset. Collections that already contain the asset show a check mark (`✓`) and are greyed out.

A notification confirms each add, or shows the error if it failed.

{% include screenshot.html file="menu-collection-submenu.png" alt="Collection submenu with New Collection and a list of collections, one with a check mark" caption="Collection submenu: a check mark shows collections that already contain the asset." %}

{: .note }
The **Collections** list of the Content Browser is collapsed by default. Open it (Content Browser → sources panel → **Collections**) to see the new collection.

## Sequencer

Only on material entries. Adds a material track for the picked slot to the Level Sequence open in Sequencer.

| Action | Track created | Use it to |
|---|---|---|
| **Add Material Track** | A material parameter track on the slot (`Material Element N`) | Animate the material's parameters (scalars, vectors, textures) over time. |
| **Switch Material** | A material switch track on the slot (`Material Slot: N`) | Replace the slot's material with another one at given frames. |

How to use it:

1. Open a Level Sequence in Sequencer (do this first: see the tip below).
2. In the level viewport, hover the surface and click to lock.
3. Right-click the hit material → **Sequencer** → **Add Material Track** or **Switch Material**.

The track is created on the hovered component, for the hovered slot; the component is added to the sequence if it is not in it yet. One <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes both the track and anything that was added with it. MatPeek refuses to add the same kind of track twice on the same slot.

The **Sequencer** submenu is greyed out, with a tooltip, when no Level Sequence is open in Sequencer or when the pick has no valid material slot.

{% include screenshot.html file="menu-sequencer-track.png" alt="Sequencer with a material track added by MatPeek on the hovered component" caption="A material track added from the MatPeek menu." %}

{: .tip }
Opening a Level Sequence makes the editor leave and re-enter the MatPeek mode, which clears the current pick. Open the sequence first, then hover and lock. The sampling mode you chose is kept.
