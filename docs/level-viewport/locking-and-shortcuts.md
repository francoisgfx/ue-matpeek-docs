---
title: Locking and shortcuts
parent: Level viewport
nav_order: 2
permalink: /docs/level-viewport/locking-and-shortcuts/
---

# Locking and shortcuts
{: .no_toc }

1. TOC
{:toc}

---

## Lock a result

The panel follows the cursor, so as soon as you move toward the panel the result changes. To keep it:

- **Click** in the viewport over the surface. The status line becomes `Locked — click viewport to unlock` and the panel stops updating.
- **Click** in the viewport again to unlock.

Clicking empty space (nothing under the cursor) does not lock anything.

While a result is locked you can use every action of the panel: open assets, right-click menus, Sequencer tracks, collections.

## Keyboard shortcuts

| Command | Default shortcut | What it does |
|---|---|---|
| **Sync Material** | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (Windows) / <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (macOS) | Shows the picked material in the Content Browser. For a dynamic material instance, the first parent that is an asset is shown. |
| **Toggle Lock** | none | Locks or unlocks the current result, like a click in the viewport. Does nothing when there is no result to lock. |

### Change a shortcut

1. Open **Edit → Editor Preferences**.
2. Go to **General → Keyboard Shortcuts**.
3. Find the **MatPeek** category, and set a chord for **Sync Material** or **Toggle Lock**.

{% include screenshot.html file="shortcuts-editor-preferences.png" alt="Editor Preferences, Keyboard Shortcuts, MatPeek category with Sync Material and Toggle Lock" caption="The MatPeek commands in Editor Preferences → Keyboard Shortcuts." %}

### Where shortcuts work

While the MatPeek mode is active, its shortcuts work wherever the keyboard focus is **in the main editor window**: you do not need to click in the viewport first.

They do nothing:

- while you type in a text box (a search field, the console, a value in the Details panel);
- in other windows: a floating asset editor, a panel undocked into its own window, a menu, a dialog.

While the mode is active, the MatPeek shortcuts take priority over any other editor command bound to the same keys in the main window. They are free again as soon as you leave the mode.
