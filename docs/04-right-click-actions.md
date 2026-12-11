---
title: Right-click actions
nav_order: 5
description: "Open an asset, find it in the Content Browser, copy its path, add it to a collection or make a Sequencer material track."
---

# Right-click actions

Right-click any entry of the panel to open its menu. Lock the result first (click in the viewport), so it does not change while you move to the panel.

| Entry | Open · Find · Copy path | Collection | Sequencer |
|---|:---:|:---:|:---:|
| Mesh | ✓ | ✓ | |
| Parent Blueprint | ✓ | ✓ | |
| Material (hit, parent, master) | ✓ | ✓ | ✓ |
| Decal | ✓ | ✓ | |
| Texture | ✓ | ✓ | |

An entry with nothing behind it has no menu. For example, the mesh entry of a Geometry Cache, or a texture parameter with no texture.

Your studio can add its own entries to these menus: see [Customizing with Python](09-customizing-with-python.md).

![Right-click menu on a material entry with Open, Find in Content Browser, Copy Asset Path, Collection and Sequencer](images/menu-material-entry.png)

## Open, Find in Content Browser, Copy Asset Path

| Action | What it does |
|---|---|
| **Open** | Opens the asset in its editor, like a double-click. |
| **Find in Content Browser** | Selects the asset in the Content Browser. |
| **Copy Asset Path** | Copies the full asset path, ready to paste into a script, a ticket or a chat. |

Some objects are not saved assets, such as a [dynamic material instance](03-the-panel.md#dynamic-material-instances). On them, **Open**, **Find in Content Browser** and **Collection** are greyed out. Their tooltip says why. **Copy Asset Path** still works.

## Collection

Adds the asset to a Content Browser collection. Use it to gather the meshes, materials and textures you are reviewing.

- **New Collection...** — type a name and press Enter. The collection is created on your machine, and the asset is added to it. If the name is not valid or already used, the reason shows under the text box.
- **Existing collections** — click one to add the asset. Collections that already contain the asset are greyed out, with a check mark (`✓`).

A notification confirms each add, or shows the error.

![Collection submenu with New Collection and a list of collections, one with a check mark](images/menu-collection-submenu.png)

> **Note:** The **Collections** list of the Content Browser is collapsed by default. Open it in the Content Browser's sources panel to see the new collection.

## Sequencer

Only on material entries. Adds a material track for the picked slot to the Level Sequence open in Sequencer.

| Action | Track created | Use it to |
|---|---|---|
| **Add Material Track** | A material parameter track on the slot (`Material Element N`) | Animate the material's parameters over time (scalars, colors, textures). |
| **Switch Material** | A material switch track on the slot (`Material Slot: N`) | Replace the slot's material with another one at given frames. |

How to use it:

1. Open a Level Sequence in Sequencer. Do this first: see the tip below.
2. In the level viewport, hover the surface and click to lock.
3. Right-click the hit material > **Sequencer** > **Add Material Track** or **Switch Material**.

The track is created on the hovered component, for the hovered slot. If the component is not in the sequence yet, it is added. One Ctrl+Z removes the track and everything added with it. MatPeek does not add the same kind of track twice on the same slot.

The **Sequencer** submenu is greyed out when no Level Sequence is open, or when the pick has no valid material slot. Its tooltip says which.

![Sequencer with a material track added by MatPeek on the hovered component](images/menu-sequencer-track.png)

> **Tip:** Opening a Level Sequence makes the editor leave and re-enter the MatPeek mode. This clears the current pick. So open the sequence first, then hover and lock. Your sampling mode is kept.

Next: [Sampling modes](05-sampling-modes.md).
