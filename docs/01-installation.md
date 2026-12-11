---
title: Installation
nav_order: 2
description: "Install MatPeek from Fab in Unreal Engine 5.6, 5.7 or 5.8, enable it, and remove it."
---

# Installation

## Requirements

| | |
|---|---|
| Unreal Engine | 5.6, 5.7 or 5.8 |
| Platforms | Windows (Win64), macOS |
| Type | Editor-only code plugin |
| Runtime impact | None. The plugin is not part of packaged games |
| Python (optional) | Not needed by MatPeek. Only to [add your own menu entries](09-customizing-with-python.md) from Python: then enable the engine's **Python Editor Script Plugin** |

## Install from Fab

1. Add MatPeek to your library on [Fab](https://www.fab.com).
2. Open the **Epic Games Launcher** and go to **Unreal Engine > Library**.
3. Find MatPeek under **Fab Library**.
4. Click **Install to Engine** and choose your engine version.

## Enable the plugin

1. Open your project.
2. Go to **Edit > Plugins**.
3. Search for **MatPeek**.
4. Check **Enabled**.
5. Restart the editor when prompted.

![Edit > Plugins filtered on MatPeek, plugin enabled](images/install-plugins-window.png)

## Check that it works

- The mode selector of the level editor lists a **MatPeek** mode.
- The toolbar of the Static Mesh and Skeletal Mesh editors has a **MatPeek** button.

![The editor mode selector open, with the MatPeek mode in the list](images/install-mode-selector.png)

If neither appears, open **Window > Output Log** and search for `MatPeek`: loading errors are reported there. See also [Troubleshooting](14-troubleshooting.md).

## Uninstall

1. Go to **Edit > Plugins**, uncheck **MatPeek**, and restart the editor.
2. To remove it from the engine, open the **Epic Games Launcher** and go to **Unreal Engine > Library**.
3. Under your engine version, click **Installed Plugins**.
4. Find **MatPeek** and click **Remove**.

MatPeek does not change your assets or levels, so nothing else needs to be cleaned up.

Next: [Quick start](02-quick-start.md).
