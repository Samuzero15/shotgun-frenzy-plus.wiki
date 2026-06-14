# Samu-Terminal Framework: samut_disp.acs

This document describes the rendering helpers defined in `samut_disp.acs`.

## Quick Links
- [Purpose](#purpose)
- [UI Message Helpers](#ui-message-helpers)
- [Notes](#notes)

## Purpose
`samut_disp.acs` is the rendering module of the framework. Most of the file is internal drawing code that turns component state into HUD calls.

## UI Message Helpers

### `SamuTerm_ShowControls(int xoff, int yoff, int text)`
Displays the framework control hint overlay.

Parameters:
- `xoff`, `yoff`: Fixed-point offsets from screen center.
- `text`: Text string to draw. The current implementation also builds a local control string.

Example:
```c
SamuTerm_ShowControls(0.0, 100.0, "Press use to confirm");
```

### `SamuTerm_Say(str msg)`
Shows a toast notification through the toast subsystem.

Parameters:
- `msg`: Toast text.

Example:
```c
SamuTerm_Say("Saved");
```

## Notes
- `SamuTerm_ShowControls()` and `SamuTerm_Say()` are the main externally useful helpers in this module.
- Low-level HUD wrappers, per-component draw functions, and the display loop itself are internal rendering machinery and are intentionally omitted here.
