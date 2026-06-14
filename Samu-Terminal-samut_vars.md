# Samu-Terminal Framework: samut_vars.acs

This document describes the constants, storage arrays, and helper functions defined in `samut_vars.acs`.

## Quick Links
- [Purpose](#purpose)
- [Important Constants](#important-constants)
- [Stored Runtime State](#stored-runtime-state)
- [Helper Functions](#helper-functions)

## Purpose
`samut_vars.acs` is the central configuration and state module of the framework. It defines HUD IDs, component limits, layout caches, prompt state, input state, and page/tag state.

## Important Constants

### Visual settings
- `STSET_WIDTH`
- `STSET_HEIGHT`
- `STSET_BACK`

Purpose:
- define the virtual HUD resolution and default background patch.

Example:
```c
HudSetVirtualSize(STSET_WIDTH, STSET_HEIGHT);
```

### HUD ID ranges
- `ST_HID_*`

These IDs separate rendering layers for background, panels, images, labels, buttons, prompt, toast, tooltip, and cursor.

Usage example:
```c
HudPrintText(320.0, 24.0, ST_HID_LBL, "Hello", "SMALLFNT", CR_WHITE);
```

### Component types
- `STCOMP_IBTN`
- `STCOMP_LBL`
- `STCOMP_IMG`
- `STCOMP_SBTN`
- `STCOMP_PANEL`
- `STCOMP_NUMINPUT`

Purpose:
- identify the arrays and dispatch branches used by the framework.

### Core framework execute IDs
- `STEXE_OPEN`
- `STEXE_CLOSE`
- `STEXE_SYSOFF`
- `STEXE_GTCAT`
- `STEXE_OKAY`
- `STEXE_YES`
- `STEXE_NO`
- `STEXE_SELECT`
- `STEXE_PANEL_SCROLL`
- `STEXE_NUMINPUT_MOVE`

Purpose:
- reserve stable command ids for the framework-owned execution flow.

### Page/tag fields
- `STTAGS_ALPHA`
- `STTAGS_LAST`
- `STTAGS_NOW`

Purpose:
- track alpha-tag visibility, previous page tag, and current visible page tag.

## Stored Runtime State

This file stores most of the framework's internal arrays and counters, but those storage arrays are implementation detail rather than public API.

## Helper Functions

### `Vars_SetMessage(int id, int msg)`
Stores a framework message string reference, typically used for login/logout text.

Parameters:
- `id`: Message slot such as `STMSGS_LOGIN` or `STMSGS_LOGOUT`.
- `msg`: String id or message value to store.

Example:
```c
Vars_SetMessage(STMSGS_LOGIN, someMessageId);
```

### `Vars_Mid_Wid(void)`
Returns the horizontal midpoint of the framework virtual resolution.

Parameters:
- None.

Example:
```c
int centerX = Vars_Mid_Wid();
```

### `Vars_Mid_Hei(void)`
Returns the vertical midpoint of the framework virtual resolution.

Parameters:
- None.

Example:
```c
int centerY = Vars_Mid_Hei();
```

### `Vars_PrintVersion(void)`
Prints the current Samu-Terminal version.

Parameters:
- None.

### `langstring(str lang, int randme)`
Resolves a localized string and replaces `%p` with the current player name.

Parameters:
- `lang`: Base language key.
- `randme`: Random variant count. Values greater than `1` append a random suffix.

Example:
```c
str hello = langstring("ST_HELLO", 3);
```

### Gameplay-side utility helpers in this file
These are present in `samut_vars.acs` but belong to Shotgun Frenzy integration rather than the reusable UI core:
- `SFPlus_getPlayCredits(void)`
- `SFPlus_getPlayUPts(void)`
- `SFPlus_getTeamCredits(void)`

### Font measurement helpers
- `StringWidth(str wut)` returns the measured width of a string using `DBIGFONT` rules.
- `DBIGFONT_CharWidth(int c)` returns the width of one character for `DBIGFONT`.

Examples:
```c
int width = StringWidth("Upgrade");
int charWidth = DBIGFONT_CharWidth('W');
```

## Notes
- This file is mostly declarative.
- Most of the framework depends on its constants and shared arrays.
- If you port the framework, this is one of the first files that would need adaptation.
- Internal cleanup helpers and raw storage arrays are intentionally omitted here to keep the page focused on the usable constants and helper functions.
