---
title: Keyboard shortcuts
nav_order: 9
description: "MatPeek keyboard shortcuts in the level viewport, and how to change them."
---

# Keyboard shortcuts

These shortcuts work while the MatPeek mode is active in the level viewport. To lock a result with the mouse, see [Lock a result](03-the-panel.md#lock-a-result).

| Command | Default shortcut | What it does |
|---|---|---|
| **Sync Material** | Ctrl+Shift+M (Windows), Cmd+Shift+M (macOS) | Shows the picked material in the Content Browser. On a dynamic material instance, it shows the first parent that is an asset. |
| **Toggle Lock** | none | Locks or unlocks the current result, like a click in the viewport. Does nothing when there is no result to lock. |

## Change a shortcut

1. In UE 5.8, go to **Edit > Keyboard Shortcuts**. In UE 5.6 and 5.7, go to **Edit > Editor Preferences > Keyboard Shortcuts**.
2. Search for **MatPeek**.
3. Click the shortcut of **Sync Material** or **Toggle Lock** and press the new keys.

![Editor Preferences, Keyboard Shortcuts, MatPeek category with Sync Material and Toggle Lock](images/shortcuts-editor-preferences.png)

## Where shortcuts work

While the MatPeek mode is active, its shortcuts work anywhere **in the main editor window**. You do not need to click in the viewport first.

They do nothing:

- while you type in a text box (a search field, the console, a value in the Details panel);
- in other windows: a floating asset editor, a panel undocked into its own window, a menu, a dialog.

While the mode is active, MatPeek's shortcuts win over any other editor command on the same keys. The keys are free again as soon as you leave the mode.

Next: [Customizing with Python](09-customizing-with-python.md).
