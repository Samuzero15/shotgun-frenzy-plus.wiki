# Samu-Terminal Framework: samuterm.acs

This document describes the framework-side lifecycle scripts and helper functions defined in `samuterm.acs`.

Scope:
- Covers only the entry points and helpers that are usable from outside the framework internals.
- Does not list the loop scripts and lock/release plumbing that the framework uses internally to stay alive.

## Quick Links
- [Purpose](#purpose)
- [Core Functions](#core-functions)
- [Public Script Entry](#public-script-entry)
- [Framework Notes](#framework-notes)

## Purpose
`samuterm.acs` is the runtime entry layer of the framework. For documentation purposes, the public-facing part of this file is very small: it is mainly the terminal entry script plus a few session-state helpers.

## Core Functions

### `Samuterm_InUse(void)`
Returns whether the terminal is currently active for the player.

Parameters:
- None.

Returns:
- `true` if `SamuTInv_UsingTerminal` is set.

Example:
```c
if (Samuterm_InUse()) {
	terminate;
}
```

### `SamuTerm_SetBack(str what)`
Changes the active terminal background image.

Parameters:
- `what`: Patch name to use as the background.

Example:
```c
SamuTerm_SetBack("BGR");
```

### `SamuTerm_ResetBack(void)`
Restores the default framework background.

Parameters:
- None.

Example:
```c
SamuTerm_ResetBack();
```

## Public Script Entry

### `script "SamuTerminal" (int homeTag, int hidestatusbar)`
Public bootstrap script for opening the terminal.

Parameters:
- `homeTag`: Initial alpha/category tag.
- `hidestatusbar`: Whether the status bar should be hidden.

Behavior:
- prevents reentry while already in use
- aborts when the terminal is on cooldown or global init is incomplete
- resets action sync keys
- dispatches `STEXE_OPEN`
- stores the status-bar preference
- waits until the session closes
- triggers the save-update integration hook after exit

Example:
```c
ACS_NamedExecuteAlways("SamuTerminal", 0, 0, true);
```

## Framework Notes
- This file is the session coordinator of the framework.
- The public API of this file is intentionally small.
- Internal loop scripts, death hooks, lock handshakes, and integration-specific sync code are intentionally omitted here to keep the reference focused on usable entry points.
