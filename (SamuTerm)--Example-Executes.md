# Samu-Terminal Framework: Execute/stexec_funs.acs

This document describes the framework-owned execute handlers defined in `Execute/stexec_funs.acs`.

## Quick Links
- [Purpose](#purpose)
- [How to Trigger ACS Events from a Button](#how-to-trigger-acs-events-from-a-button)
- [Prompt Flow Handlers](#prompt-flow-handlers)
- [Navigation and Session Handlers](#navigation-and-session-handlers)
- [Widget Helpers](#widget-helpers)
- [Selection Navigation](#selection-navigation)
- [Typical Usage](#typical-usage)

## Purpose
`stexec_funs.acs` contains example execute handlers that run when the framework triggers action executions from buttons or hover actions.

## How to Trigger ACS Events from a Button

The button itself does not run ACS logic directly. Instead, it stores an execute command id plus up to three arguments, and the framework routes that command through `SamuTerm_CallOpExecute()`.

Typical author workflow:
1. Create or reuse an execute constant.
2. Assign that command to a button with `StrButton_setExecute()` or the equivalent image-button setter.
3. Pass any arguments with `StrButton_setExeArgs()`.
4. Add a matching `case` inside `SamuTerm_Execute()`.
5. Call your handler function from that `case`.

Minimal example:

```c
int buttonId = StrButton_Add(120.0, 96.0, "Unlock Door");
StrButton_setShow(buttonId, true);
StrButton_setExecute(buttonId, STEXE_UNLOCK_DOOR);
StrButton_setExeArgs(buttonId, 12, 0, 0);

function void SamuTerm_Execute(int cmd, int arg1, int arg2, int arg3)
{
	switch(cmd)
	{
		case STEXE_UNLOCK_DOOR: STExecute_UnlockDoor(arg1); break;
	}
}

function void STExecute_UnlockDoor(int sectorTag)
{
	Door_Open(sectorTag, 16);
}
```

Client/server rule:
- If the execute command is `> 0`, the framework runs it clientside.
- If the execute command is `< 0`, the framework sends it to the server side.
- If the execute command is `0`, nothing runs.

Practical rule of thumb:
- Use positive commands for UI-only behavior, category changes, prompts, cursor movement, and other terminal-local updates.
- Use negative commands for world changes, inventory changes, doors, teleports, or any action that must be authoritative on the server.

Server-side example:

```c
StrButton_setExecute(buttonId, STEXE_UNLOCK_DOOR);
StrButton_setExeArgs(buttonId, 12, 0, 0);
```

If `STEXE_UNLOCK_DOOR` is defined as a negative value, pressing the button requests server execution before the handler runs.

## Prompt Flow Handlers

### `Samuterm_HelloPrompt(void)`
Example/demo prompt setup that showcases a framework message with scrolling prompt content.

Parameters:
- None.

Behavior:
- sets prompt virtual size to `0.0, 64.0`
- sets prompt scroll amount to `0.0, 8.0`
- opens a notification prompt with a multi-line tutorial message

### `STExecute_SayHi(void)`
Example/demo prompt-like greeting handler.

Parameters:
- None.

Behavior:
- sets prompt virtual size to `0.0, 128.0`
- sets prompt scroll amount to `0.0, 8.0`
- opens the Amy/S.A.M.U. greeting prompt

### `STExecute_Ask(void)`
Example/demo yes/no prompt.

Parameters:
- None.

Example:
```c
STExecute_Ask();
```

### Demo-only toast helpers
The following handlers are example behavior rather than mandatory core API:
- `STExecute_AYesFun(void)`
- `STExecute_ANoFun(void)`

They generate random toast responses for the demo prompt flow.

## Navigation and Session Handlers

### `STExecute_GoToCategory(int tagCategory, str title)`
Switches the current visible page/category by updating page tags.

Parameters:
- `tagCategory`: Target visible tag.
- `title`: Title string. The current implementation accepts this parameter but does not apply it.

Behavior:
- copies `pagetags[STTAGS_NOW]` into `pagetags[STTAGS_LAST]`
- sets `pagetags[STTAGS_NOW]` to `tagCategory`

Example:
```c
STExecute_GoToCategory(20, "Healing");
```

### `STExecute_Open(int taggy)`
Starts the main terminal loop for the selected alpha tag.

Parameters:
- `taggy`: Alpha/category tag to open.

Example:
```c
STExecute_Open(0);
```

### `STExecute_Close(void)`
Closes the current terminal session as a normal exit.

Parameters:
- None.

Behavior:
- starts terminal cooldown
- restores status-bar visibility state
- clears forced-exit state
- resets page tags
- clears hover tracking
- stores `exitResult = 0`

Example:
```c
STExecute_Close();
```

### `STExecute_Shutdown(void)`
Forcefully shuts down the session and clears terminal runtime state.

Parameters:
- None.

Behavior:
- performs the same runtime cleanup as `STExecute_Close()`
- stores `exitResult = -1` to mark a forced exit

Example:
```c
STExecute_Shutdown();
```

## Widget Helpers

### `STExecute_PanelScroll(int panel, int scrollx, int scrolly)`
Applies bounded scrolling to a panel's virtual offset.

Parameters:
- `panel`: Panel id.
- `scrollx`, `scrolly`: Requested scroll deltas.

Behavior:
- adds the deltas to the current virtual offset
- clamps horizontal and vertical offsets so they cannot move outside the virtual content bounds
- refreshes scroll button state after moving

Example:
```c
STExecute_PanelScroll(panelId, 0, -8.0);
```

### `STExecute_NumInputBtns(int npid, int dir)`
Steps a numeric input value forward or backward, with optional looping.

Parameters:
- `npid`: Numeric input id.
- `dir`: Direction multiplier, usually `1` or `-1`.

Behavior:
- reads the current min, max, step, and value
- wraps between min and max if looping is enabled
- otherwise clamps inside the allowed range
- stores the updated value back into the numeric input

Example:
```c
STExecute_NumInputBtns(numInputId, 1);
```

## Selection Navigation

### `StExecute_SelectComponent(int selectDirection, int y)`
Moves selection focus to the nearest eligible component in the requested direction.

Parameters:
- `selectDirection`: Direction selector.
	- `1`: left
	- `2`: right
	- `3`: down
	- `4`: up
- `y`: Currently unused compatibility argument.

Behavior:
- clears the selectable-component cache
- collects visible image and string buttons, both standalone and panel-contained
- measures distance from the current cursor or hovered component
- picks the nearest valid candidate in the requested direction
- moves the cursor to the target component center

Example:
```c
StExecute_SelectComponent(2, 0);
```

## Typical Usage

```c
Prompt_Ask("Confirm", "Spend 100 credits?", CR_GOLD);
Prompt_ExecuteOnTrue(STEXE_GTCAT, 20, 0, 0);
Prompt_ExecuteOnFalse(STEXE_CLOSE, 0, 0, 0);

int buyButton = StrButton_Add(96.0, 80.0, "Buy");
StrButton_setShow(buyButton, true);
StrButton_setExecute(buyButton, STEXE_ITEMBUY);
StrButton_setExeArgs(buyButton, itemId, 0, 0);
```

## Notes
- This file defines the framework's most reusable command handlers.
- The demo-style handlers can be kept, replaced, or ignored when porting the framework.
- Prompt confirmation internals such as `STExecute_OkayAction()`, `STExecute_YesAction()`, and `STExecute_NoAction()` are intentionally omitted because they are framework control flow rather than author-facing API.
