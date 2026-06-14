# Samu-Terminal Framework: samut_exes.acs

This document describes the execution dispatcher defined in `samut_exes.acs`.

## Quick Links
- [Purpose](#purpose)
- [Execution Routing](#execution-routing)
- [Dispatcher Notes](#dispatcher-notes)

## Purpose
`samut_exes.acs` routes component actions into execute handlers. Most of the file is internal network and dispatch plumbing.

## Execution Routing

### `SamuTerm_CallOpExecute(int cmd, int arg1, int arg2, int arg3)`
Top-level execution router.

Behavior:
- commands greater than `0` run locally on the client
- commands less than `0` request server execution
- zero does nothing

Parameters:
- `cmd`: Execute command id.
- `arg1`, `arg2`, `arg3`: Execute arguments.

Example:
```c
SamuTerm_CallOpExecute(STEXE_CLOSE, 0, 0, 0);
```

Authoring note:
- Buttons and other interactive widgets usually store `cmd`, `arg1`, `arg2`, and `arg3` in their component data.
- When the user activates the widget, the framework calls `SamuTerm_CallOpExecute()` with those stored values.
- To make an action run server side, define that execute constant as a negative number.
- To make an action run only in the local terminal session, define it as a positive number.

## Dispatcher Notes
- `SamuTerm_CallOpExecute()` is the main function intended for external use.
- Client/server sync checks, NET scripts, and the raw dispatcher internals are intentionally omitted from the reference.
- Game-specific execute handlers implemented elsewhere should not be treated as framework API.
