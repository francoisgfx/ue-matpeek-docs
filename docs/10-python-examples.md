---
title: Python examples
nav_order: 11
description: "Ready-to-use Python examples for MatPeek right-click menus in Unreal Engine."
---

# Python examples

These examples use only MatPeek's payload and the engine's standard Python API. They assume the [setup from the overview](09-customizing-with-python.md#before-you-start):

- the Python Editor Script Plugin is enabled;
- the code lives in the project's `Content/Python/` folder.

The first example, [Print the whole payload](#print-the-whole-payload), also ships with the plugin as `Examples/Python/MatPeek_Menu_Example.py`. See [Ready-made example](09-customizing-with-python.md#ready-made-example).

## Project layout

Keep your entries in a module of their own, and register them from `init_unreal.py`:

```
MyProject/
└── Content/
    └── Python/
        ├── init_unreal.py        # runs at editor start-up
        └── matpeek_tools.py      # your MatPeek menu entries
```

```python
# Content/Python/init_unreal.py
import matpeek_tools

matpeek_tools.register()
```

Each example below is a class to paste into `matpeek_tools.py`, plus the lines to add to its `register()` function. The complete file is at the [end of this page](#complete-file).

To reload your changes without restarting the editor, run this in the Output Log's **Cmd** box set to **Python**:

```python
import importlib, matpeek_tools; importlib.reload(matpeek_tools); matpeek_tools.register()
```

`register()` first removes everything it registered before, so running it again does not add duplicates.

## Shared helpers

Put these at the top of `matpeek_tools.py`. The examples use them.

```python
import unreal

OWNER = "MyStudioTools"   # one owner name for all our entries
SECTION = "TDActions"


def get_payload(context):
    """Return the MatPeek payload of a menu, or None."""
    return context.find_by_class(unreal.MatPeekMenuContext)


def add_entry(entry, menu, name, label, tooltip=""):
    """Register a ToolMenuEntryScript instance in our section of a menu."""
    unreal.ToolMenus.get().extend_menu(menu).add_section(SECTION, "TD Actions")
    entry.init_entry(OWNER, menu, SECTION, name, label, tooltip)
    entry.register_menu_entry()
```

## Print the whole payload

Start here. This entry prints every field MatPeek passes to a menu, in the Output Log. It is a quick tour of everything a script can read. Right-click a few different entries in the panel to see how the values change. Each field is described in the [Payload reference](11-payload-reference.md).

```python
@unreal.uclass()
class PrintMatPeekPayload(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None:
            unreal.log_warning("No MatPeek payload in this menu")
            return

        # The entry that was right-clicked
        unreal.log("entry_kind: {}".format(p.entry_kind))
        unreal.log("asset: {}  path: {}  is_asset: {}".format(p.asset, p.asset_path, p.is_asset))
        unreal.log("decal: {}".format(p.decal))

        # Status lines of the panel
        unreal.log("has_result: {}  is_locked: {}".format(p.has_result, p.is_locked))
        unreal.log("sampling_mode: {}  sampling_method: {}".format(p.sampling_mode, p.sampling_method))
        unreal.log("status_note: {}".format(p.status_note))

        # Mesh entry and parent Blueprint
        unreal.log("actor: {}  actor_label: {}".format(p.actor, p.actor_label))
        unreal.log("component: {}  component_name: {}  component_type_name: {}".format(
            p.component, p.component_name, p.component_type_name))
        unreal.log("mesh_asset: {}  path: {}".format(p.mesh_asset, p.mesh_asset_path))
        unreal.log("parent_blueprint: {}  path: {}  class: {}".format(
            p.parent_blueprint, p.parent_blueprint_path, p.parent_blueprint_class_name))

        # Slot and hit point
        unreal.log("slot_index: {}  slot_name: {}".format(p.slot_index, p.slot_name))
        unreal.log("has_hit_location: {}  hit_location: {}".format(p.has_hit_location, p.hit_location))

        # Material Hierarchy (on a decal entry: the decal material's own chain)
        unreal.log("clicked_chain_index: {}".format(p.clicked_chain_index))
        for e in p.material_chain:
            unreal.log("material_chain: {} | {} | {} | is_asset={} is_dynamic_instance={} | {}".format(
                e.material.get_name(), e.role, e.type_label, e.is_asset, e.is_dynamic_instance, e.path))

        # Textures (on a decal entry: the decal material's own textures)
        for t in p.textures:
            unreal.log("texture: {} = {} | overridden={} | {}".format(
                t.parameter_name, t.texture, t.overridden, t.texture_path))

        # Decals at the hovered point
        for d in p.decals:
            unreal.log("decal: {} | {} | owner={} | {}".format(
                d.decal, d.material.get_name(), d.owner_label, d.material_path))
```

```python
# in register()
add_entry(PrintMatPeekPayload(), "MatPeek.AssetEntry",
          "PrintMatPeekPayload", "Print MatPeek payload",
          "Print what MatPeek passes to this menu in the Output Log")
```

## Select the hovered actor

Selects the hovered actor in the level. You then see it in the Outliner and the Details panel. Shown on every entry kind.

```python
@unreal.uclass()
class SelectHoveredActor(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def can_execute(self, context):
        p = get_payload(context)
        # actor is a weak reference: it is None if the actor was deleted
        # while the menu was open.
        return p is not None and p.actor is not None

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None or p.actor is None:
            return
        actors = unreal.get_editor_subsystem(unreal.EditorActorSubsystem)
        actors.set_selected_level_actors([p.actor])
```

```python
# in register()
add_entry(SelectHoveredActor(), "MatPeek.AssetEntry",
          "SelectHoveredActor", "Select hovered actor",
          "Select the actor under the cursor in the level")
```

## Select every actor using a material

Right-click any material of the hierarchy. This selects every actor in the level that uses this material, directly or through an instance made from it. So right-clicking the master material finds every surface built on it.

```python
def material_chain_of(material):
    """The material, then its parents, up to the master material."""
    chain = []
    while material is not None and material not in chain:
        chain.append(material)
        if isinstance(material, unreal.MaterialInstance):
            material = material.get_editor_property("parent")
        else:
            material = None
    return chain


@unreal.uclass()
class SelectActorsUsingMaterial(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None or p.asset is None:
            return
        target = p.asset
        actors = unreal.get_editor_subsystem(unreal.EditorActorSubsystem)

        found = []
        for actor in actors.get_all_level_actors():
            for comp in actor.get_components_by_class(unreal.MeshComponent):
                if any(target in material_chain_of(m) for m in comp.get_materials()):
                    found.append(actor)
                    break

        actors.set_selected_level_actors(found)
        unreal.log("MatPeek: {} actor(s) use {}".format(len(found), target.get_name()))
```

```python
# in register(): material entries only
add_entry(SelectActorsUsingMaterial(), "MatPeek.MaterialEntry",
          "SelectActorsUsingMaterial", "Select actors using this material",
          "Select every actor whose meshes use this material or an instance of it")
```

## Create a material instance

Right-click a material. This creates a new Material Instance of it, in the same folder, and shows it in the Content Browser. Greyed out on dynamic material instances, which are not assets.

```python
@unreal.uclass()
class CreateMaterialInstance(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def can_execute(self, context):
        p = get_payload(context)
        return p is not None and p.is_asset and p.asset is not None

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None or not p.is_asset:
            return
        parent = p.asset

        # /Game/Materials/M_Wood -> folder /Game/Materials, name MI_Wood
        package = parent.get_outermost().get_name()
        folder = package.rsplit("/", 1)[0]
        base = parent.get_name()
        for prefix in ("MI_", "M_"):
            if base.startswith(prefix):
                base = base[len(prefix):]
                break

        tools = unreal.AssetToolsHelpers.get_asset_tools()
        _, name = tools.create_unique_asset_name(folder + "/MI_" + base, "")
        instance = tools.create_asset(name, folder, unreal.MaterialInstanceConstant,
                                      unreal.MaterialInstanceConstantFactoryNew())
        if instance is None:
            unreal.log_error("MatPeek: could not create {}/{}".format(folder, name))
            return

        unreal.MaterialEditingLibrary.set_material_instance_parent(instance, parent)
        unreal.EditorAssetLibrary.save_loaded_asset(instance)
        unreal.EditorAssetLibrary.sync_browser_to_objects([instance.get_path_name()])
```

```python
# in register(): next to MatPeek's own actions, right after "Copy Asset Path"
entry = CreateMaterialInstance()
entry.init_entry(OWNER, "MatPeek.MaterialEntry", "AssetActions",
                 "CreateMaterialInstance", "Create Material Instance",
                 "Create a material instance of this material")
entry.data.insert_position = unreal.ToolMenuInsert(
    "CopyAssetPath", unreal.ToolMenuInsertType.AFTER)
entry.register_menu_entry()
```

## Check a texture

Right-click a texture. This prints its size, compression, sRGB setting and texture group. It warns when the texture is larger than your budget. It only appears on texture entries, because it is registered on the texture menu only.

```python
MAX_TEXTURE_SIZE = 2048   # your studio's budget


@unreal.uclass()
class CheckTexture(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def can_execute(self, context):
        p = get_payload(context)
        return p is not None and isinstance(p.asset, unreal.Texture2D)

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None or not isinstance(p.asset, unreal.Texture2D):
            return
        tex = p.asset
        width, height = tex.blueprint_get_size_x(), tex.blueprint_get_size_y()
        unreal.log("{}: {}x{}, compression {}, sRGB {}, group {}".format(
            p.asset_path, width, height,
            tex.get_editor_property("compression_settings"),
            tex.get_editor_property("srgb"),
            tex.get_editor_property("lod_group")))
        if max(width, height) > MAX_TEXTURE_SIZE:
            unreal.log_warning("{} is larger than {}".format(tex.get_name(), MAX_TEXTURE_SIZE))
```

```python
# in register(): texture entries only
add_entry(CheckTexture(), "MatPeek.TextureEntry",
          "CheckTexture", "Check texture", "Print the texture settings")
```

## Export a pick report

Writes everything the panel shows to a JSON file in `Saved/MatPeek/` of the project, and prints its path. Attach it to a bug report, or feed it to another tool.

```python
import json
import os
import time


def obj_name(obj):
    return obj.get_name() if obj is not None else None


@unreal.uclass()
class ExportPickReport(unreal.ToolMenuEntryScript):

    @unreal.ufunction(override=True)
    def can_execute(self, context):
        p = get_payload(context)
        return p is not None and p.has_result

    @unreal.ufunction(override=True)
    def execute(self, context):
        p = get_payload(context)
        if p is None or not p.has_result:
            return
        report = {
            "actor": p.actor_label,
            "component": p.component_name,
            "mesh": p.mesh_asset_path,
            "blueprint": p.parent_blueprint_path,
            "slot_index": p.slot_index,
            "slot_name": str(p.slot_name),
            "hit_location": ([p.hit_location.x, p.hit_location.y, p.hit_location.z]
                             if p.has_hit_location else None),
            "sampling_mode": str(p.sampling_mode),
            "method": p.sampling_method,
            "note": p.status_note,
            "material_chain": [
                {"name": obj_name(e.material), "role": str(e.role),
                 "type": e.type_label, "path": e.path,
                 "dynamic": e.is_dynamic_instance}
                for e in p.material_chain],
            "textures": [
                {"parameter": str(t.parameter_name), "texture": t.texture_path,
                 "overridden": t.overridden}
                for t in p.textures],
            "decals": [
                {"actor": d.owner_label, "material": d.material_path}
                for d in p.decals],
        }

        saved = unreal.Paths.convert_relative_path_to_full(unreal.Paths.project_saved_dir())
        folder = os.path.join(saved, "MatPeek")
        os.makedirs(folder, exist_ok=True)
        path = os.path.join(folder, "pick_{}.json".format(time.strftime("%Y%m%d_%H%M%S")))
        with open(path, "w", encoding="utf-8") as f:
            json.dump(report, f, indent=2)
        unreal.log("MatPeek report written to " + path)
```

```python
# in register()
add_entry(ExportPickReport(), "MatPeek.AssetEntry",
          "ExportPickReport", "Export pick report",
          "Write what the panel shows to Saved/MatPeek")
```

> **Tip:** On a **decal** entry, `material_chain` and `textures` describe the decal's material, not the surface's. To tell them apart, check `p.entry_kind == unreal.MatPeekMenuEntryKind.DECAL`.

## Complete file

`matpeek_tools.py` with the helpers and the `register()` function. Paste the classes of the examples you want above `register()`. In `register()`, keep only the lines of those examples.

```python
# Content/Python/matpeek_tools.py
import json
import os
import time

import unreal

OWNER = "MyStudioTools"
SECTION = "TDActions"


def get_payload(context):
    """Return the MatPeek payload of a menu, or None."""
    return context.find_by_class(unreal.MatPeekMenuContext)


def add_entry(entry, menu, name, label, tooltip=""):
    """Register a ToolMenuEntryScript instance in our section of a menu."""
    unreal.ToolMenus.get().extend_menu(menu).add_section(SECTION, "TD Actions")
    entry.init_entry(OWNER, menu, SECTION, name, label, tooltip)
    entry.register_menu_entry()


# ... paste the example classes here ...


def register():
    menus = unreal.ToolMenus.get()
    menus.unregister_owner_by_name(OWNER)   # drop the previous version

    add_entry(PrintMatPeekPayload(), "MatPeek.AssetEntry",
              "PrintMatPeekPayload", "Print MatPeek payload")
    add_entry(SelectHoveredActor(), "MatPeek.AssetEntry",
              "SelectHoveredActor", "Select hovered actor")
    add_entry(SelectActorsUsingMaterial(), "MatPeek.MaterialEntry",
              "SelectActorsUsingMaterial", "Select actors using this material")
    add_entry(CheckTexture(), "MatPeek.TextureEntry",
              "CheckTexture", "Check texture")
    add_entry(ExportPickReport(), "MatPeek.AssetEntry",
              "ExportPickReport", "Export pick report")

    entry = CreateMaterialInstance()
    entry.init_entry(OWNER, "MatPeek.MaterialEntry", "AssetActions",
                     "CreateMaterialInstance", "Create Material Instance", "")
    entry.data.insert_position = unreal.ToolMenuInsert(
        "CopyAssetPath", unreal.ToolMenuInsertType.AFTER)
    entry.register_menu_entry()
```

Next: [Payload reference](11-payload-reference.md).
