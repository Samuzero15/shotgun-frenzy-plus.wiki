# Samu-Terminal Framework: samut_input.acs

This document describes the input and interaction system defined in `samut_input.acs`.

## Quick Links
- [Purpose](#purpose)
- [Bind Management](#bind-management)
- [Notes](#notes)

## Purpose
`samut_input.acs` handles runtime input processing for the framework. Most of the file is internal click, hover, prompt, and selection plumbing. The functions that are normally useful from outside are the bind registration helpers.

## Bind Management

### `Input_AddBind(int input, int execute, int exearg1, int exearg2, int exearg3)`
Registers a key/button binding that triggers a framework execute command.

Parameters:
- `input`: Doom input constant such as `BT_JUMP` or `BT_MOVELEFT`.
- `execute`: Execute command id.
- `exearg1`, `exearg2`, `exearg3`: Arguments passed to the dispatcher.

Example:
```c
Input_AddBind(BT_JUMP, STEXE_CLOSE, 0, 0, 0);
```

### `Input_ClearBinds(void)`
Clears all registered runtime binds.

Parameters:
- None.

Example:
```c
Input_ClearBinds();
```

### `Input_BindDirections(void)`
Applies the framework's default directional and close bindings for the current alpha page.

Parameters:
- None.

Behavior:
- uses special bindings for alpha tag `40`
- uses a command-exit binding for alpha tag `10`
- otherwise binds directional selection plus close

Example:
```c
Input_BindDirections();
```

## Notes
- `Input_AddBind()`, `Input_ClearBinds()`, and `Input_BindDirections()` are the main externally useful API.
- Hover scanning, click dispatch, selectable-component bookkeeping, and prompt-specific routing are internal framework mechanics and are intentionally omitted here.
