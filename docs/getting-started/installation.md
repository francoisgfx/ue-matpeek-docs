---
title: Installation
parent: Getting started
nav_order: 1
permalink: /docs/getting-started/installation/
---

# Installation
{: .no_toc }

1. TOC
{:toc}

---

## Requirements

| | |
|---|---|
| Engine | Unreal Engine **5.6**, **5.7** or **5.8**. Each version is built and tested on its own. UE 5.5 and earlier are not supported. |
| Platforms | **Windows** (Win64) and **macOS** |
| Type | Editor only. MatPeek adds nothing to your packaged game and has no runtime dependency. |
| Project | Any project: Blueprint or C++. MatPeek works on what is placed in the level; it needs no change to your assets. |
| Python (optional) | Only if you want to [add your own menu entries]({{ '/docs/scripting/' | relative_url }}) from Python: the engine's **Python Editor Script Plugin** must be enabled in the project. MatPeek itself does not need it. |

## Install from Fab

1. Open the **Epic Games Launcher**, go to **Unreal Engine → Library**, and find **MatPeek** in the **Fab Library** section.
2. Click **Install to Engine** and choose your engine version (5.6, 5.7 or 5.8).
3. Open your project and go to **Edit → Plugins**.
4. Search for **MatPeek**, tick **Enabled**, and click **Restart Now**.

{% include screenshot.html file="install-plugins-window.png" alt="The Plugins window with MatPeek found by the search and enabled" caption="Edit → Plugins: search for MatPeek and enable it." %}

Installed this way, the plugin lives in the engine folder (`Engine/Plugins/Marketplace/`) and can be enabled in every project of that engine version.

## Install from source into one project

Use this if you received the plugin source (the `MatPeek` folder) and want it in a single project, for example to keep it in your project's version control.

1. Close the editor.
2. Copy the `MatPeek` folder into the `Plugins` folder of your project (create `Plugins` next to your `.uproject` file if it does not exist):

   ```
   MyProject/
   ├── MyProject.uproject
   └── Plugins/
       └── MatPeek/
           ├── MatPeek.uplugin
           ├── Resources/
           └── Source/
   ```

3. Build the editor target of your project. The project must be able to compile C++: Visual Studio on Windows, Xcode on macOS.

   **Windows** — right-click the `.uproject` file → **Generate Visual Studio project files**, open the `.sln`, choose the **Development Editor** configuration and build. Or from a command prompt:

   ```bat
   "C:\Program Files\Epic Games\UE_5.6\Engine\Build\BatchFiles\Build.bat" ^
       MyProjectEditor Win64 Development ^
       -Project="C:\Path\To\MyProject\MyProject.uproject"
   ```

   **macOS** — from Terminal:

   ```bash
   "/Users/Shared/Epic Games/UE_5.6/Engine/Build/BatchFiles/Mac/Build.sh" \
       MyProjectEditor Mac Development \
       -Project="/Path/To/MyProject/MyProject.uproject"
   ```

   The target name is your project name followed by `Editor` (`MyProject` → `MyProjectEditor`). Change `UE_5.6` to your engine version.

4. Open the project. The plugin is enabled by default when it sits in the project's `Plugins` folder; check it under **Edit → Plugins** if in doubt.

## Check the installation

After the restart:

- The **mode selector** of the level editor lists a **MatPeek** mode with the MatPeek icon.
- Open any Static Mesh or Skeletal Mesh asset: its editor toolbar has a **MatPeek** button.

{% include screenshot.html file="install-mode-selector.png" alt="The editor mode selector open, with the MatPeek mode in the list" caption="MatPeek appears among the editor modes." %}

If neither appears, open **Window → Output Log** and search for `MatPeek`: a build or loading error is reported there. See also [Troubleshooting]({{ '/docs/troubleshooting/' | relative_url }}).

## Update or uninstall

- **Update** — install the new version the same way (Fab: the launcher offers the update; source: replace the `MatPeek` folder and build again).
- **Disable** — untick MatPeek in **Edit → Plugins** and restart. Your project is not changed by the plugin, so nothing else needs to be cleaned up.
- **Remove** — disable it, then remove it from the engine in the launcher (Fab install) or delete `Plugins/MatPeek` from your project (source install).
