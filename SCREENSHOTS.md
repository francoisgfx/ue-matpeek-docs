# Screenshots to capture

24 screenshots are referenced by the documentation. Save each one in
`docs/images/` under the exact name below: the pages already point to it
(`![...](images/name.png)` in `docs/`, `docs/images/name.png` in `README.md`).
A missing file shows as a broken image, so take them all before the site goes
public.

## General guidelines

- **Format:** PNG, named exactly as below.
- **Size:** crop to the area that matters. Full editor shots at 1920×1080 at most;
  panel and menu crops at their natural size (Retina captures can be kept at 2×,
  the page scales them down).
- **Editor:** default dark theme, UE 5.7 (or whichever version you want to show;
  keep the same one for all shots). English editor language.
- **Content:** only assets you are allowed to show publicly (the test project
  uses GameAnimationSample / engine content; check its licence for the Fab
  listing and the docs). No personal paths in the panel: use `/Game/...` assets.
- **Test level:** the camera sequence `/Game/CR_Mannequin_Body_Take1` has one
  frame per test area (StaticMesh, SkeletalMesh, Nanite, GeometryCache, decals,
  HISM, ISM, Landscape, foliage); the "Area" column says which one to use.
- **Cursor:** visible in hover shots (macOS: enable "Show mouse pointer" in the
  Screenshot app options), so readers see what is hovered.

## List

| # | File | Page | What to show | Area / setup |
|---|---|---|---|---|
| 1 | `hero-level-viewport.png` | Home | Wide shot: level viewport with the cursor on a multi-material mesh, MatPeek panel docked on the left showing mesh, hierarchy (3 levels), textures. The "this is the product" image. | StaticMesh, multi-material mesh with a material instance chain. Auto mode. |
| 2 | `install-plugins-window.png` | Installation | Edit → Plugins window, search field "MatPeek", the plugin card with its icon and the Enabled box ticked. | Any project. |
| 3 | `install-mode-selector.png` | Installation | The level editor's mode selector open, MatPeek listed with its icon. | Any level. Crop to the toolbar and the open list. |
| 4 | `quickstart-hover.png` | Quick start | Cursor on a mesh with several materials; panel shows the hit material with `Element N (SlotName)`. | StaticMesh multi-material. Can be a tighter crop than #1. |
| 5 | `quickstart-mesh-editor.png` | Quick start | Static Mesh editor, MatPeek button pressed, tooltip next to the cursor. | Any multi-material static mesh. |
| 6 | `panel-overview.png` | The MatPeek panel | The whole panel, every section filled: mesh, parent Blueprint, material hierarchy, a decal, textures (Override and Inherited), status. Panel only, tall crop. | Blueprint actor with a mesh under a decal (decal area), World Trace or Auto so the decal is listed. |
| 7 | `panel-material-hierarchy.png` | The MatPeek panel | Material Hierarchy section only: Hit with `Element N (Slot)`, one or more Parent, Master. | Mesh using MI → MI → M chain. |
| 8 | `panel-status-note.png` | The MatPeek panel | Status section with the Note line visible, e.g. CPU Raycast on a static mesh: Method `Component Trace (static mesh)` and its note. | StaticMesh, Sampling mode = CPU Raycast. |
| 9 | `shortcuts-editor-preferences.png` | Keyboard shortcuts | Editor Preferences → Keyboard Shortcuts filtered on "MatPeek": Sync Material (Ctrl/Cmd+Shift+M) and Toggle Lock. | Any project. |
| 10 | `menu-material-entry.png` | Right-click actions | Right-click menu on the hit material: Open, Find in Content Browser, Copy Asset Path, Collection ▸, Sequencer ▸. | Locked pick on a StaticMesh, with a Level Sequence open so Sequencer is enabled. |
| 11 | `menu-collection-submenu.png` | Right-click actions | Collection submenu open: New Collection..., a few collections, one with `✓` greyed out. | Create two collections first, add the asset to one. |
| 12 | `menu-sequencer-track.png` | Right-click actions | Sequencer panel with the component binding and the `Material Element N` track added by MatPeek (optionally the Switch Material track too). | Level Sequence open, track added from the menu. |
| 13 | `sampling-mode-dropdown.png` | Sampling modes | The Sampling mode drop-down open with the five modes. | Any pick. Panel crop. |
| 14 | `surfaces-skeletal-mesh.png` | Supported surfaces and decals | Cursor on a body part of a character; panel shows the slot of that part. | SkeletalMesh area (mannequin), Auto. |
| 15 | `surfaces-foliage.png` | Supported surfaces and decals | Cursor on a painted foliage instance; Method `Auto (CPU Raycast)`. | Foliage area, Auto. |
| 16 | `surfaces-landscape.png` | Supported surfaces and decals | Cursor on the landscape; Note line about the painted layer. | Landscape area, Auto. |
| 17 | `decals-section.png` | Supported surfaces and decals | Viewport with the cursor inside a decal, and the Decals section listing it. | Decals area, Auto. |
| 18 | `mesh-editor-toolbar-button.png` | Mesh editors | Static Mesh editor toolbar crop, MatPeek button visible (pressed). | Any static mesh. |
| 19 | `mesh-editor-tooltip.png` | Mesh editors | Close crop of the tooltip next to the cursor: `Element N (Slot)`, `Material: ...`, path. | Multi-material static or skeletal mesh. |
| 20 | `mesh-editor-highlight.png` | Mesh editors | A slot highlighted (orange fill) after a click in the Static Mesh editor. | Multi-material static mesh. |
| 21 | `mesh-editor-no-face-collision.png` | Mesh editors | Tooltip "Material slot not available / This mesh has no per-face collision / Collision Complexity: Use Simple Collision As Complex". | Copy of a mesh set to Use Simple Collision As Complex. |
| 22 | `scripting-custom-entry.png` | Customizing with Python | Material right-click menu with the "TD Actions" section and the example entries (Select actors using this material, Export pick report, ...) and "Create Material Instance" after Copy Asset Path. | `matpeek_tools.py` from the Python examples page registered. |
| 23 | `eub-execute-graph.png` | Editor Utility Blueprints | Execute override: Find By Class (MatPeekMenuContext) → Get Sampling Mode → Enum to String → Print String. | Editor Utility Blueprint, parent EditorUtilityToolMenuEntry. |
| 24 | `eub-run-graph.png` | Editor Utility Blueprints | Run event → Init Entry (owner, `MatPeek.AssetEntry`, section, name, label) → Register Menu Entry. | Same Blueprint. |

## Optional extras (not referenced yet)

- An animated GIF of hover → click to lock → right-click for the home page.
- A Front orthographic view pick, to illustrate that all modes work in orthographic views.
- Skeletal Mesh editor with a preview asset attached to a bone and highlighted.
