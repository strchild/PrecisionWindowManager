Precision Window Manager
========================

A free, portable, native Windows utility for precise window positioning, saved desktop layouts, graphical layout editing and automatic window placement.

Download - v7.3
---------------

- Download ZIP: https://github.com/strchild/PrecisionWindowManager/releases/download/v7.3/PrecisionWindowManager-v7.3.zip (471 KiB, recommended)
- Download standalone EXE: https://github.com/strchild/PrecisionWindowManager/releases/download/v7.3/PrecisionWindowManager-v7.3.exe (875 KiB)
- Latest release: https://github.com/strchild/PrecisionWindowManager/releases/latest  |  Release history: https://github.com/strchild/PrecisionWindowManager/releases

Compatible with 64-bit Windows 8.1, Windows 10 and Windows 11. No installation required. Extract the ZIP to a permanent folder and run the EXE. The application starts in the notification area (system tray); check the hidden-icons area if necessary.

Right-click the tray icon to open Precision Window Manager, Layout Manager or Watchdog, enable Start with Windows, change administrator preferences, toggle Dark mode or exit. Closing the PWM panel hides it rather than exiting the resident application.

Precision Window Manager
------------------------

Open Precision Window Manager from the tray. Select an application by clicking its window, or right-click the PWM panel and choose Hover to select window to select by resting the pointer over a window. The default Automatic (last active window) mode follows the active application.

Click the directional controls or use the matching keyboard shortcuts. The panel displays the current operation and selected window. The small pin indicator toggles the panel's always-on-top state; the red X hides the panel.

Directional hotkeys
~~~~~~~~~~~~~~~~~~~

These shortcuts operate on the selected window while the PWM panel is visible and keyboard handling is available. They also work on the selected representation when Layout Preview has focus.

  Arrow keys (Up, Down, Left, Right):
    Snap: move toward the next applicable screen or neighboring window edge.
  Shift + Arrow:
    Backstep: move in the reverse direction using the corresponding edge.
  Ctrl + Arrow:
    Stretch: extend the corresponding window edge.
  Ctrl + Shift + Arrow:
    Shrink: retract the corresponding window edge.
  Alt + Arrow:
    Snap Center: move toward the monitor center guide.
  Alt + Shift + Arrow:
    Backstep Center: reverse toward the center guide.
  Alt + Ctrl + Arrow:
    Stretch Center: extend an edge toward the center guide.
  Alt + Ctrl + Shift + Arrow:
    Shrink Center: retract an edge toward the center guide.

In Layout Preview, Alt operations use the adjustable subdivision guides instead of only the midpoint.

Center control / Home key
~~~~~~~~~~~~~~~~~~~~~~~~~

  Home:
    Stretch vertically (top and bottom).
  Shift + Home:
    Shrink vertically.
  Ctrl + Home:
    Stretch horizontally (left and right).
  Ctrl + Shift + Home:
    Shrink horizontally.
  Alt + Home:
    Center the entire window on its monitor without resizing it.
  Alt + Shift + Home:
    Center the entire window.
  Alt + Ctrl + Home:
    Center the entire window.
  Alt + Ctrl + Shift + Home:
    Center the entire window.

Right-click the PWM panel to enable Respect text input focus to suspend geometry shortcuts while editing text in the target application. The panel displays Text input focus when suspended. The shortcuts are not general system-wide hotkeys when PWM is hidden; Layout Preview has its own focused keyboard handling.

Layout Manager
--------------

1. Open Layout Manager from the tray.
2. In Manager mode, check the windows you want to capture. Parent application entries and individual child/document entries have independent checkboxes. Use a parent entry to capture application-level placement rather than a specific document.
3. Click Save, enter a layout name, and confirm. When overwriting a named layout, Inclusive adds or updates selected entries while preserving the others; Exclusive replaces the saved contents with the selection.
4. Choose a saved layout from the dropdown. Check the entries you want to restore and click Apply. Saved layouts can also be applied from the Layout Manager tray submenu.
5. Use Editor mode to modify an existing saved layout. Uncheck entries to remove them when saving. Delete removes the selected saved layout.

Space toggles the selected checkbox in the Layout Manager tree. Escape dismisses the modal save/delete dialogs.

Wildcard rules
~~~~~~~~~~~~~~

Right-click a window or parent entry in Layout Manager or Watchdog and select Add wildcard (or Edit wildcard). The dialog starts with the captured name or existing pattern. Use * for zero or more characters and ? for exactly one character. Matching is case-insensitive and remains restricted to the captured executable and window class. Child patterns match the full document name shown in the tree; parent patterns can match the application name, document name or window title, and require an eligible primary window. Exact contextual rules take priority over wildcard contextual rules, followed by qualified and unrestricted parent rules. Ambiguous competing rules are skipped. Clearing the pattern restores the original identity. Existing saved rules are updated immediately; new Manager entries are saved with the layout. The original identity is retained. Layout files containing wildcards require v7.2 or newer; earlier layouts remain readable.

Layout Preview
--------------

Click Preview in Layout Manager to display the monitors and included windows graphically. Select a window by clicking its representation or selecting its entry in the tree. With Click-through enabled, repeated clicks cycle overlapping representations. Disable it to retain an already-selected representation when clicking or dragging. Tab navigation remains available for overlapping windows. Click an empty monitor area to deselect.

- Drag the window representation to move it, or drag any of its eight resize handles to resize it.
- Use the maximize/restore control on a representation, or double-click its title area.
- Identify displays monitor identification overlays.
- Snapping enables proximity snapping while dragging. Live previews enables live DWM window thumbnails.
- Select a window to edit its exact width (W) and height (H) in pixels.
- Undo window reverses the selected window's last edit; Undo global reverses the most recent edit across the preview.
- Preview edits are drafts: use Layout Manager's Apply to reposition real windows and Save to commit changes to a saved layout.

Right-click a virtual window and choose Bring to front to edit its draft stacking order. Selection alone may temporarily promote its visual representation but does not edit the saved order. Undo window and Undo global cover explicit stacking changes as well as geometry changes. Save commits the draft; Apply restores relative stacking among eligible windows without changing their topmost status. Owned windows and inaccessible windows are excluded from Z-order changes.

Tab navigation proceeds by display number, maximized windows first, vertical then horizontal position, foreground Z-order, parent before child, then alphabetical name. Maximized windows bypass positional comparisons. Temporary selection promotion does not change this order.

Preview-specific shortcuts
~~~~~~~~~~~~~~~~~~~~~~~~~~

  Tab:
    Select the next included window; after the last, deselect.
  Shift + Tab:
    Select the previous included window; before the first, deselect.
  Arrow keys / Home with modifiers:
    Apply the geometry operations listed above to the selected representation.
  Hold Alt:
    Display subdivision guides for alignment.
  Alt + mouse wheel:
    Change guide subdivisions.
  Tab / Shift + Tab in W or H field:
    Switch between the two dimension fields.
  Enter in W or H field:
    Accept the numeric edit.
  Escape in W or H field:
    Cancel the numeric edit.

Watchdog
--------

Open Watchdog from the tray, select a saved layout, check the entries you want monitored and enable Enable monitoring for this layout. The resident application monitors matching windows and reapplies their saved placement as necessary, even when the Watchdog dialog is closed. Its selection is independent of the Layout Manager checkboxes. Disable monitoring when you do not want automatic repositioning. Watchdog uses saved, committed layouts rather than unsaved preview drafts. It enforces geometry, not Z-order. Space toggles the selected tree checkbox.

Settings and compatibility
--------------------------

- Use the tray's Dark mode option for the suite, or the individual dialog context menus on empty areas for local appearance preferences. Dark-mode custom dialogs use subtle charcoal borders.
- Start with Windows is optional. Keep the executable in its permanent location if using it.
- Ordinary operation does not require administrator permissions. Elevated or protected windows may require running PWM with matching privileges; use administrator mode only when appropriate and authorized.
- Windows may impose minimum sizes, resizing restrictions or other limits that prevent exact placement. Live thumbnails depend on DWM support.
- Layouts and preferences are stored locally. Personal layouts are not included in this download.

Distribution
------------

This repository provides compiled binaries and documentation only. Source code is not distributed. The utility is offered at no charge. No application telemetry is included. Older v6.9 direct repository download links remain available: ZIP: https://github.com/strchild/PrecisionWindowManager/raw/refs/heads/main/bin/PrecisionWindowManager-v6.9.zip and EXE: https://github.com/strchild/PrecisionWindowManager/raw/refs/heads/main/bin/PrecisionWindowManager-v6.9.exe.
