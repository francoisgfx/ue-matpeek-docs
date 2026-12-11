---
title: Customizing with Python
nav_order: 10
description: "Add your studio's own right-click actions to the MatPeek panel with Python and ToolMenus."
---

# Customizing with Python

Add your studio's own actions to the right-click menus of the MatPeek panel.

## How it works

The right-click menus of the MatPeek panel use the engine's own menu system, **ToolMenus**. Each menu has a fixed name. So a Python script, or an Editor Utility Blueprint, can add entries to it without changing the plugin.

When you right-click an entry of the panel, MatPeek passes a **`MatPeekMenuContext`** object to the menu. It holds everything the panel shows at that moment:

- the right-clicked asset;
- the hovered actor and component;
- the material slot;
- the material hierarchy, the textures and the decals;
- the status lines.

Your entry reads it and does what your pipeline needs: report, rename, validate, create assets, open a ticket...

![Right-click menu of a material entry with a custom TD Actions section added from Python](images/scripting-custom-entry.png)

## Before you start

- Enable the engine's **Python Editor Script Plugin** in your project (**Edit > Plugins**, search *Python*). MatPeek itself does not need it. Your script does.
- Python files in `Content/Python/` of the project (or of any plugin) can be imported by name. A file named **`init_unreal.py`** there runs automatically when the editor starts.

## Ready-made example

MatPeek ships with a working example: **`Examples/Python/MatPeek_Menu_Example.py`** in the plugin folder. When installed from Fab, the plugin folder is usually `Engine/Plugins/Marketplace/MatPeek/` in your engine install.

The example adds **Print MatPeek payload** to every right-click menu of the panel. It prints everything MatPeek passes to the menu in the Output Log. To use it, copy it to `Content/Python/init_unreal.py` of your project and restart the editor. MatPeek never runs it by itself.

## Your first entry

To write your own, create `Content/Python/init_unreal.py` in your project with:

```python
# Content/Python/init_unreal.py
import unreal


@unreal.uclass()
class PrintMaterialPath(unreal.ToolMenuEntryScript):
    """Prints the path of the right-clicked asset in the Output Log."""

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = context.find_by_class(unreal.MatPeekMenuContext)
        if p is None:
            return
        unreal.log("MatPeek: {} ({})".format(p.asset_path, p.entry_kind))


# A titled section at the bottom of every MatPeek menu.
unreal.ToolMenus.get().extend_menu("MatPeek.AssetEntry").add_section("TDActions", "TD Actions")

entry = PrintMaterialPath()
entry.init_entry(
    "MyStudioTools",          # owner name, used to remove the entry later
    "MatPeek.AssetEntry",     # menu: AssetEntry = every kind of entry
    "TDActions",              # section
    "PrintMaterialPath",      # entry name (unique in the menu)
    "Print asset path",       # label shown in the menu
    "Print the asset path in the Output Log")  # tooltip
entry.register_menu_entry()
```

Then:

1. Restart the editor, or run the file once from **Tools > Execute Python Script...**
2. Enter the MatPeek mode, hover something and click to lock.
3. Right-click any entry of the panel. **Print asset path** is at the bottom, under **TD Actions**.

The three steps are always the same:

1. **Subclass `unreal.ToolMenuEntryScript`** and override `execute(self, context)`.
2. **Get the payload** with `context.find_by_class(unreal.MatPeekMenuContext)`.
3. **Register** an instance with `init_entry(...)` then `register_menu_entry()`.

## Choose the menu

Register your entry on the menu that matches the entries it is meant for.

| Menu name | Opened by right-clicking |
|---|---|
| `MatPeek.AssetEntry` | not opened itself: an entry added here appears in **all** the menus below |
| `MatPeek.MeshEntry` | the mesh entry (top of the panel) |
| `MatPeek.BlueprintEntry` | the parent Blueprint entry |
| `MatPeek.MaterialEntry` | any entry of the Material Hierarchy (hit, parent, master) |
| `MatPeek.TextureEntry` | any entry of the Textures section |
| `MatPeek.DecalEntry` | any entry of the Decals section |

## Place the entry

MatPeek's own entries sit in named sections, so you can put yours next to them.

| Section | In menu | MatPeek's entries |
|---|---|---|
| `AssetActions` | `MatPeek.AssetEntry` (all menus) | `Open`, `FindInContentBrowser`, `CopyAssetPath` |
| `Collection` | `MatPeek.AssetEntry` (all menus) | `CollectionSeparator`, `Collection` |
| `Sequencer` | `MatPeek.MaterialEntry` | `SequencerSeparator`, `Sequencer` |

- **Your own section** — add it with `extend_menu(...).add_section(name, label)`, as above. A new section goes after the existing sections of its menu.
  - Added on `MatPeek.AssetEntry`, it is last in every menu except the material menu. There it sits between *Collection* and *Sequencer*.
  - To be last everywhere, add your section to each child menu instead.
- **Next to a built-in entry** — use section `"AssetActions"`, and set the insert position before registering:

  ```python
  entry.init_entry("MyStudioTools", "MatPeek.AssetEntry", "AssetActions",
                   "PrintMaterialPath", "Print asset path", "")
  entry.data.insert_position = unreal.ToolMenuInsert(
      "CopyAssetPath", unreal.ToolMenuInsertType.AFTER)
  entry.register_menu_entry()
  ```

  The entry then appears right after **Copy Asset Path**.

> **Note:** The **Collection** and **Sequencer** submenus cannot be extended from scripts in this version. Add your entries next to them instead.

## Grey out or hide an entry

Override `can_execute` or `is_visible`. Both receive the same `context`.

- `can_execute` returns `False`: the entry is greyed out.
- `is_visible` returns `False`: the entry is hidden.

```python
@unreal.uclass()
class OnlyOnAssets(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def can_execute(self, context):
        p = context.find_by_class(unreal.MatPeekMenuContext)
        return p is not None and p.is_asset

    @unreal.ufunction(override=True)
    def execute(self, context):
        ...
```

## Remove your entries

One call removes everything registered under an owner name. This is handy while you work on a script:

```python
unreal.ToolMenus.get().unregister_owner_by_name("MyStudioTools")
```

Run your script again to register the new version.

## Next

- [Python examples](10-python-examples.md) — ready-to-use entries: print the whole payload, select the actor, export a report, create a material instance, inspect textures.
- [Payload reference](11-payload-reference.md) — every field of `MatPeekMenuContext`.
- [Editor Utility Blueprints](12-editor-utility-blueprints.md) — the same without Python.
