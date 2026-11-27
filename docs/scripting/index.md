---
title: Customizing with Python
nav_order: 5
has_children: true
permalink: /docs/scripting/
---

# Customizing with Python
{: .no_toc }

Add your studio's own actions to the right-click menus of the MatPeek panel.
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## How it works

The right-click menus of the MatPeek panel are built with the engine's own menu system, **ToolMenus**. Each menu has a fixed name, so a Python script (or an Editor Utility Blueprint) can add entries to it without changing the plugin.

When you right-click an entry of the panel, MatPeek hands the menu a **`MatPeekMenuContext`** object filled with everything the panel shows at that moment: the right-clicked asset, the hovered actor and component, the material slot, the material hierarchy, the textures, the decals and the status lines. Your entry reads it and does whatever your pipeline needs: report, rename, validate, create assets, open a ticket...

{% include screenshot.html file="scripting-custom-entry.png" alt="Right-click menu of a material entry with a custom TD Actions section added from Python" caption="A TD Actions section added from Python, below MatPeek's own entries." %}

## Before you start

- Enable the engine's **Python Editor Script Plugin** in your project (**Edit → Plugins**, search *Python*). MatPeek itself has no Python code and does not need it; your script does.
- Python scripts placed in `Content/Python/` of the project (or of any plugin) can be imported by name. A file named **`init_unreal.py`** there runs automatically when the editor starts.

## Your first entry

Create `Content/Python/init_unreal.py` in your project with:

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

Restart the editor (or run the file once from **Tools → Execute Python Script...**), enter the MatPeek mode, hover something, click to lock, and right-click any entry of the panel: **Print asset path** is at the bottom, under **TD Actions**.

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

- **Your own section** — add it with `extend_menu(...).add_section(name, label)` as above. A new section goes after the existing sections of the menu you add it to. A section added on `MatPeek.AssetEntry` is therefore last in every menu except the material menu, where it sits between *Collection* and *Sequencer*. To be last everywhere, add your section to each child menu instead.
- **Next to a built-in entry** — use section `"AssetActions"` and set the insert position before registering:

  ```python
  entry.init_entry("MyStudioTools", "MatPeek.AssetEntry", "AssetActions",
                   "PrintMaterialPath", "Print asset path", "")
  entry.data.insert_position = unreal.ToolMenuInsert(
      "CopyAssetPath", unreal.ToolMenuInsertType.AFTER)
  entry.register_menu_entry()
  ```

  The entry then appears right after **Copy Asset Path**.

{: .note }
The **Collection** and **Sequencer** submenus cannot be extended from scripts in this version. Add your entries next to them instead.

## Grey out or hide an entry

Override `can_execute` (greyed out when it returns `False`) or `is_visible` (hidden when it returns `False`). Both receive the same `context`:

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

Everything registered under one owner name is removed in one call, for example while you iterate on a script:

```python
unreal.ToolMenus.get().unregister_owner_by_name("MyStudioTools")
```

Run your script again to register the new version.

## Next

- [Python examples]({{ '/docs/scripting/python-examples/' | relative_url }}) — ready-to-use entries: select the actor, export a report, create a material instance, inspect textures.
- [Payload reference]({{ '/docs/scripting/payload-reference/' | relative_url }}) — every field of `MatPeekMenuContext`.
- [Editor Utility Blueprints]({{ '/docs/scripting/editor-utility-blueprints/' | relative_url }}) — the same without Python.
