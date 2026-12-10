---
title: Editor Utility Blueprints
nav_order: 13
---

# Editor Utility Blueprints

You can make the same menu entries without Python, with an **Editor Utility Blueprint**. The payload and the menu names are the same as in Python. See the [payload reference](11-payload-reference.md).

## Create the entry

1. In the Content Browser, **right-click > Editor Utilities > Editor Utility Blueprint**.
2. As parent class, pick **EditorUtilityToolMenuEntry**.
3. Open it. In **My Blueprint > Functions > Override**, choose **Execute**.
4. In the Execute graph:
   1. From the **Context** pin, call **Find By Class** with class **MatPeekMenuContext**. No Cast is needed: the result is already a *MatPeekMenuContext*.
   2. Read the fields you need, for example **Get Asset Path**, **Get Slot Index**, **Get Sampling Mode**.
   3. Do your action. For example **Get Sampling Mode > Enum to String > Print String** prints `CPU Raycast`.
5. To go through a list, use **For Each Loop** on **Material Chain**, **Textures** or **Decals**. On each element, use **Break MatPeekChainEntry**, **Break MatPeekTextureInfo** or **Break MatPeekDecalInfo**.

![Execute graph: Find By Class MatPeekMenuContext, Get Sampling Mode, Enum to String, Print String](images/eub-execute-graph.png)

To grey out or hide the entry, override **Can Execute** or **Is Visible** the same way and return a boolean.

## Register the entry

1. Add a custom event or function named **Run**.
2. In it, call **Init Entry** with:
   - *Owner Name*: your studio's owner name, for example `MyStudioTools`;
   - *Menu*: a [MatPeek menu name](09-customizing-with-python.md#choose-the-menu), for example `MatPeek.AssetEntry`;
   - *Section*: an existing section, or a section added beforehand;
   - *Name*: a unique entry name;
   - *Label*: the text of the menu entry.
3. Then call **Register Menu Entry**.
4. In **Class Defaults**, tick **Run on Start-up**. The editor then calls *Run* at every start-up, once it has found all the assets.

To register it right away, without restarting, right-click the asset in the Content Browser > **Run Editor Utility Blueprint**.

![Run event calling Init Entry with MatPeek.AssetEntry and then Register Menu Entry](images/eub-run-graph.png)

Next: [Known limitations](13-known-limitations.md).
