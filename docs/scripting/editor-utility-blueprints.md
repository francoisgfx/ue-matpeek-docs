---
title: Editor Utility Blueprints
parent: Customizing with Python
nav_order: 3
permalink: /docs/scripting/editor-utility-blueprints/
---

# Editor Utility Blueprints

The same menu entries can be made without Python, with an **Editor Utility Blueprint**. The payload and the menu names are the same as in Python; see the [payload reference]({{ '/docs/scripting/payload-reference/' | relative_url }}).

## Create the entry

1. In the Content Browser, **right-click → Editor Utilities → Editor Utility Blueprint**.
2. As parent class, pick **EditorUtilityToolMenuEntry**.
3. Open it. In **My Blueprint → Functions → Override**, choose **Execute**.
4. In the Execute graph:
   1. From the **Context** pin, call **Find By Class** with class **MatPeekMenuContext**. The return value is already a *MatPeekMenuContext* reference: no Cast is needed.
   2. Read the fields you need, for example **Get Asset Path**, **Get Slot Index**, **Get Sampling Mode**.
   3. Do your action. For example **Get Sampling Mode → Enum to String → Print String** prints `CPU Raycast`.
5. To walk the lists, use **For Each Loop** on **Material Chain**, **Textures** or **Decals**, and **Break MatPeekChainEntry**, **Break MatPeekTextureInfo** or **Break MatPeekDecalInfo** on each element.

{% include screenshot.html file="eub-execute-graph.png" alt="Execute graph: Find By Class MatPeekMenuContext, Get Sampling Mode, Enum to String, Print String" caption="The Execute function reading the payload." %}

To grey out or hide the entry, override **Can Execute** or **Is Visible** the same way and return a boolean.

## Register the entry

1. Add a custom event or function named **Run**.
2. In it, call **Init Entry** with:
   - *Owner Name*: your studio's owner name, for example `MyStudioTools`;
   - *Menu*: a [MatPeek menu name]({{ '/docs/scripting/#choose-the-menu' | relative_url }}), for example `MatPeek.AssetEntry`;
   - *Section*: an existing section, or a section added beforehand;
   - *Name*: a unique entry name;
   - *Label*: the text of the menu entry.
3. Then call **Register Menu Entry**.
4. In **Class Defaults**, tick **Run on Start-up**: the editor calls *Run* after it has found all the assets.

To register it right away without restarting, right-click the asset in the Content Browser → **Run Editor Utility Blueprint**.

{% include screenshot.html file="eub-run-graph.png" alt="Run event calling Init Entry with MatPeek.AssetEntry and then Register Menu Entry" caption="Registering the entry from the Run event." %}

{: .note }
The Execute graph above was checked in the editor. Registration through *Run on Start-up* follows the engine's standard mechanism but was not tested with MatPeek; if your entry does not appear after a restart, register it from Python as shown in the [overview]({{ '/docs/scripting/' | relative_url }}).
