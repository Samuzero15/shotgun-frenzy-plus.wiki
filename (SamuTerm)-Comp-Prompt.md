# Samu-Terminal Framework: Components/samut_comps_prompt.acs

This document describes the prompt/modal dialog API defined in `Components/samut_comps_prompt.acs`.

## Quick Links
- [Purpose](#purpose)
- [State Accessors](#state-accessors)
- [Configuration Setters](#configuration-setters)
- [Initialization](#initialization)
- [Prompt Modes](#prompt-modes)
- [Public Prompt Helpers](#public-prompt-helpers)
- [Typical Usage](#typical-usage)

## Purpose
Prompt is the framework's modal dialog system. It combines a panel, label, action buttons, prompt-specific binds, and optional scrollable content.

## State Accessors

The prompt is a singleton component, so its getters do not take an id parameter.

### Geometry and visual getters
Functions:
- `Prompt_GetRect(void)`
- `Prompt_GetX(void)`
- `Prompt_GetY(void)`
- `Prompt_GetWidth(void)`
- `Prompt_GetHeight(void)`
- `Prompt_GetTag(void)`
- `Prompt_GetTitle(void)`
- `Prompt_GetWindowId(void)`
- `Prompt_GetValue(void)`
- `Prompt_GetColor(void)`
- `Prompt_GetBack(void)`
- `Prompt_GetState(void)`
- `Prompt_GetSourceTag(void)`

Parameters:
- None.

Example:
```c
bool promptOpen = Prompt_GetState();
str title = Prompt_GetTitle();
```

### Execute-action getters
Functions:
- `Prompt_GetExecute_YesAction(void)`
- `Prompt_GetExecute_NoAction(void)`
- `Prompt_GetExeArg1_YesAction(void)`
- `Prompt_GetExeArg2_YesAction(void)`
- `Prompt_GetExeArg3_YesAction(void)`
- `Prompt_GetExeArg1_NoAction(void)`
- `Prompt_GetExeArg2_NoAction(void)`
- `Prompt_GetExeArg3_NoAction(void)`

Purpose:
- Read the deferred actions that will run when the user accepts or declines the prompt.

Example:
```c
int yesCmd = Prompt_GetExecute_YesAction();
```

## Configuration Setters

### Core prompt setters
Functions:
- `Prompt_SetRect(int rect)`
- `Prompt_SetTag(int tag)`
- `Prompt_SetTitle(str title)`
- `Prompt_SetWindowId(int windowid)`
- `Prompt_SetValue(int value)`
- `Prompt_SetColor(int color)`
- `Prompt_SetBack(str back)`
- `Prompt_SetState(bool state)`
- `Prompt_SetSourceTag(int tag)`

Parameters:
- `rect`: Prompt rect handle.
- `tag`: Prompt visibility tag or source page tag.
- `title`: Prompt title string.
- `windowid`: Reserved prompt window id.
- `value`: Reserved prompt value field.
- `color`: Prompt accent color.
- `back`: Background string.
- `state`: Whether the prompt is active.

Example:
```c
Prompt_SetTitle("Confirm Purchase");
Prompt_SetColor(CR_GOLD);
Prompt_SetState(true);
```

### Deferred execute setters
Functions:
- `Prompt_SetExecute_YesAction(int execute)`
- `Prompt_SetExecute_NoAction(int execute)`
- `Prompt_SetExeArgs_YesAction(int arg1, int arg2, int arg3)`
- `Prompt_SetExeArgs_NoAction(int arg1, int arg2, int arg3)`

Parameters:
- `execute`: Command id to run after the answer.
- `arg1`, `arg2`, `arg3`: Command arguments.

Example:
```c
Prompt_SetExecute_YesAction(STEXE_GTCAT);
Prompt_SetExeArgs_YesAction(tagId, 0, 0);
```

## Initialization

### `Prompt_Initialize(void)`
Builds the prompt panel, scroll buttons, action buttons, and text label.

Parameters:
- None.

Important side effects:
- creates the prompt panel
- creates okay/yes/no buttons
- creates the prompt label
- assigns dedicated HUD ids
- sets clip height for the message area
- resets mode and state

Example:
```c
Prompt_Initialize();
```

### `Prompt_SetDefaultProps(void)`
Applies the default title, state, and color.

Parameters:
- None.

Defaults applied:
- title `"Prompt Title"`
- state `false`
- color `CR_BRICK`

Example:
```c
Prompt_SetDefaultProps();
```

## Prompt Modes

### `Prompt_SetOptions(int style)`
Switches between okay-only and yes/no prompt modes.

Parameters:
- `style`: Mode selector. `1` enables yes/no, any other value enables okay-only.

Example:
```c
Prompt_SetOptions(1);
```

### `Prompt_ResetOptions(void)`
Resets button visibility, tags, and prompt panel offset state.

Parameters:
- None.

Example:
```c
Prompt_ResetOptions();
```

## Public Prompt Helpers

### `Prompt_Ask(str title, str msg, str color)`
Opens a standard yes/no prompt.

Parameters:
- `title`: Prompt title.
- `msg`: Prompt body text.
- `color`: Prompt accent color.

Example:
```c
Prompt_Ask("Exit", "Leave the terminal?", CR_RED);
```

### `Prompt_AskEx(str title, str msg, str color, int virt_w, int virt_h)`
Opens an extended prompt with custom virtual scroll size.

Parameters:
- `title`: Prompt title.
- `msg`: Prompt body text.
- `color`: Prompt accent color.
- `virt_w`, `virt_h`: Virtual scroll area for long content.

Important behavior:
- clears current binds
- binds accept and cancel inputs
- updates the prompt label and colors
- enables yes/no mode
- moves the cursor to the No button by default

Example:
```c
Prompt_AskEx("Warning", "This action cannot be undone.", CR_BRICK, 0.0, 64.0);
```

### `Prompt_ExecuteOnTrue(int cmd, int arg1, int arg2, int arg3)`
Assigns the command executed after a positive answer.

Parameters:
- `cmd`: Execute command id.
- `arg1`, `arg2`, `arg3`: Execute arguments.

Example:
```c
Prompt_ExecuteOnTrue(STEXE_GTCAT, targetTag, 0, 0);
```

### `Prompt_ExecuteOnFalse(int cmd, int arg1, int arg2, int arg3)`
Assigns the command executed after a negative answer.

Parameters:
- `cmd`: Execute command id.
- `arg1`, `arg2`, `arg3`: Execute arguments.

Example:
```c
Prompt_ExecuteOnFalse(STEXE_CLOSE, 0, 0, 0);
```

### `Prompt_Notify(str title, str msg, str color)`
Opens an okay-style notification prompt.

Parameters:
- `title`: Prompt title.
- `msg`: Prompt body text.
- `color`: Prompt accent color.

Behavior:
- enables okay-only mode
- binds use to acknowledge
- recolors the prompt and scroll buttons
- moves the cursor to the Okay button

Example:
```c
Prompt_Notify("Saved", "Profile updated successfully.", CR_GREEN);
```

## Typical Usage

```c
Prompt_Ask("Purchase", "Spend 50 credits on shells?", CR_GOLD);
Prompt_ExecuteOnTrue(STEXE_GTCAT, targetTag, 0, 0);
Prompt_ExecuteOnFalse(STEXE_CLOSE, 0, 0, 0);
```

## Notes
- Prompt mode temporarily overrides standard page input binds.
- Positive/negative execute actions are handled by framework execute handlers in `stexec_funs.acs`.
