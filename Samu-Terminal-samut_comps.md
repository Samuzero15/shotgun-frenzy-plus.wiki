# Samu-Terminal Framework: samut_comps.acs

This document describes the shared component registry and initialization helpers defined in `samut_comps.acs`.

## Quick Links
- [Purpose](#purpose)
- [Shared UI Helpers](#shared-ui-helpers)
- [Notes](#notes)

## Purpose
`samut_comps.acs` is the glue layer that ties all component modules together. Most of its functions exist so the framework can initialize, allocate, duplicate, and reset components internally.

## Shared UI Helpers

### `initTitle(void)`
Creates the framework title label component.

Parameters:
- None.

Behavior:
- creates a shared title label at `320.0, 40.0`
- applies `DBIGFONT`
- colors it white
- hides it by default

Example:
```c
initTitle();
```

### `setTitleText(str title)`
Updates the shared title label text.

Parameters:
- `title`: New title string.

Example:
```c
setTitleText("Wave Selection");
```

### `setTitleColor(int color)`
Updates the shared title label color.

Parameters:
- `color`: HUD color constant.

Example:
```c
setTitleColor(CR_GOLD);
```

## Notes
- Only the shared title helpers are kept here because they are directly useful when building pages.
- The initialization, allocation, duplication, and reset helpers from this file are framework internals and are intentionally omitted from this reference.
