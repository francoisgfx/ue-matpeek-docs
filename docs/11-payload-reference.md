---
title: Payload reference
nav_order: 12
description: "Every field of MatPeekMenuContext, the object your Python or Blueprint menu actions receive."
---

# Payload reference

Every right-click menu of the panel carries one **`MatPeekMenuContext`** object. Get it in `execute`, `can_execute` or `is_visible` with:

```python
p = context.find_by_class(unreal.MatPeekMenuContext)
```

It holds what the panel shows at the moment of the right-click. It is read-only. Changing a field changes nothing in the panel.

Python names are in *snake_case*. In Blueprints, the same fields are read with **Get** nodes. For example, **Get Sampling Mode** reads `sampling_mode`.

> **Important:** The names on this page will not be renamed: menus, sections, entries, classes, fields and enum values. Later versions may **add** new fields and enum values. So do not rely on how many there are.

## Level objects are weak references

`actor`, `component`, `decal`, and the `decal` of each `decals` item point to objects in the level. The menu does not keep them alive. If the object is deleted while the menu is open, they read as `None`. Always test them before use.

Assets are kept alive while the menu is open: `asset`, `mesh_asset`, `parent_blueprint`, materials and textures.

## MatPeekMenuContext

`unreal.MatPeekMenuContext`

### The right-clicked entry

| Python | Type | Meaning |
|---|---|---|
| `entry_kind` | `MatPeekMenuEntryKind` | The kind of entry that was right-clicked. |
| `asset` | `Object` | Its object: the mesh, the Blueprint, the material or the texture. On a decal entry: the decal's material. |
| `asset_path` | `str` | Full path of `asset`. |
| `is_asset` | `bool` | `False` for an object that is not a saved asset (a dynamic material instance). |
| `decal` | `DecalComponent` (weak) | The decal of a Decal entry; `None` for the other kinds. |

### Status lines

| Python | Type | Meaning |
|---|---|---|
| `has_result` | `bool` | An actor and a component are hovered. `False` when the panel shows *Hover over an object*. |
| `is_locked` | `bool` | The result is locked. |
| `sampling_method` | `str` | The *Method* line, for example `Auto (Hit Proxy)`. |
| `status_note` | `str` | The *Note* line; empty when it is hidden. |
| `sampling_mode` | `MatPeekSamplingMode` | The *Sampling mode* drop-down. |

### Mesh and Blueprint

| Python | Type | Meaning |
|---|---|---|
| `actor` | `Actor` (weak) | The hovered actor. |
| `actor_label` | `str` | The *Actor* line (the Outliner label). |
| `component` | `PrimitiveComponent` (weak) | The hovered component. |
| `component_name` | `str` | The *Component* line. |
| `component_type_name` | `str` | The component type in plain words, for example `Static Mesh Component`. Used as the title when there is no mesh asset. |
| `mesh_asset` | `Object` | The mesh asset; `None` for a Geometry Cache and other components without a mesh asset. |
| `mesh_asset_path` | `str` | Full path of the mesh. |
| `parent_blueprint` | `Object` | The Blueprint that made the actor's class; `None` for a plain actor. |
| `parent_blueprint_path` | `str` | Full path of the Blueprint. |
| `parent_blueprint_class_name` | `str` | The class shown on the Blueprint entry, for example `Blueprint`. |

### Slot and hit point

| Python | Type | Meaning |
|---|---|---|
| `slot_index` | `int` | The material slot (*Element N*) of the hit material; `-1` when unknown. |
| `slot_name` | `Name` | The slot name. |
| `has_hit_location` | `bool` | MatPeek knows the 3D point under the cursor. Never on skeletal meshes, Geometry Caches and BSP, nor in Hit Proxy mode. |
| `hit_location` | `Vector` | That point in world space; zero when unknown. |

### Lists

| Python | Type | Meaning |
|---|---|---|
| `material_chain` | list of `MatPeekChainEntry` | The Material Hierarchy, hit material first. On a Decal entry: the decal material's own hierarchy. |
| `clicked_chain_index` | `int` | Position of the right-clicked material in `material_chain` (`0` = first). `0` on a Decal entry. `-1` on Mesh, Blueprint and Texture entries. |
| `textures` | list of `MatPeekTextureInfo` | The Textures section, same order. On a Decal entry: the decal material's own texture parameters. |
| `decals` | list of `MatPeekDecalInfo` | The Decals section, same order; empty when there is no decal at the point. |

## MatPeekChainEntry

`unreal.MatPeekChainEntry` — one entry of the Material Hierarchy.

| Python | Type | Meaning |
|---|---|---|
| `material` | `MaterialInterface` | The material. |
| `path` | `str` | Its full path. |
| `role` | `MatPeekChainRole` | Hit, Parent or Master. |
| `type_label` | `str` | `Material` or `Material Instance`. |
| `is_asset` | `bool` | `False` for an object that is not a saved asset. |
| `is_dynamic_instance` | `bool` | `True` for a dynamic material instance (made by Sequencer or a Blueprint at run time). |

## MatPeekTextureInfo

`unreal.MatPeekTextureInfo` — one row of the Textures section.

| Python | Type | Meaning |
|---|---|---|
| `parameter_name` | `Name` | The texture parameter name. |
| `texture` | `Texture` | The texture; `None` when the parameter has none. |
| `texture_path` | `str` | Its full path; empty when there is no texture. |
| `overridden` | `bool` | `True`: set on the hit material (*Override*). `False`: from a parent (*Inherited*). |

## MatPeekDecalInfo

`unreal.MatPeekDecalInfo` — one row of the Decals section.

| Python | Type | Meaning |
|---|---|---|
| `decal` | `DecalComponent` (weak) | The decal component; may be `None`. |
| `material` | `MaterialInterface` | The decal's material. |
| `material_path` | `str` | Its full path. |
| `owner_label` | `str` | The decal actor's label, or the component name when it has no actor. |

## Enums

Compare with the enum values, not with strings:

```python
if p.entry_kind == unreal.MatPeekMenuEntryKind.MATERIAL:
    ...
if p.sampling_mode == unreal.MatPeekSamplingMode.CPU_RAYCAST:
    ...
```

| Enum | Python | Values |
|---|---|---|
| Entry kind | `unreal.MatPeekMenuEntryKind` | `MESH`, `BLUEPRINT`, `MATERIAL`, `TEXTURE`, `DECAL` |
| Chain role | `unreal.MatPeekChainRole` | `HIT`, `PARENT`, `MASTER` — the first entry is Hit, the last is Master; a chain of one material is Master. |
| Sampling mode | `unreal.MatPeekSamplingMode` | `AUTO`, `WORLD_TRACE`, `COMPONENT_TRACE`, `HIT_PROXY`, `CPU_RAYCAST` — shown in the drop-down as Auto, World Trace, Component Trace, Hit Proxy, CPU Raycast. |

## Menus, sections and entries

| Menu | Parent | Opened by |
|---|---|---|
| `MatPeek.AssetEntry` | — | never opened itself; its sections and entries appear in all the menus below |
| `MatPeek.MeshEntry` | `MatPeek.AssetEntry` | the mesh entry |
| `MatPeek.BlueprintEntry` | `MatPeek.AssetEntry` | the parent Blueprint entry |
| `MatPeek.MaterialEntry` | `MatPeek.AssetEntry` | every Material Hierarchy entry |
| `MatPeek.TextureEntry` | `MatPeek.AssetEntry` | every Textures entry |
| `MatPeek.DecalEntry` | `MatPeek.AssetEntry` | every Decals entry |

| Section | Registered on | MatPeek's entries |
|---|---|---|
| `AssetActions` | `MatPeek.AssetEntry` | `Open`, `FindInContentBrowser`, `CopyAssetPath` |
| `Collection` | `MatPeek.AssetEntry` | `CollectionSeparator`, `Collection` (submenu, greyed out on non-assets) |
| `Sequencer` | `MatPeek.MaterialEntry` | `SequencerSeparator`, `Sequencer` (submenu, greyed out when no Sequencer is open or the slot is not valid) |

An entry with no object opens no menu. For example, the mesh entry of a Geometry Cache, or a texture parameter with no texture. The *Collection* and *Sequencer* submenus cannot be extended from scripts.

Next: [Editor Utility Blueprints](12-editor-utility-blueprints.md).
