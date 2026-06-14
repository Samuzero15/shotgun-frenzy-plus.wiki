# Samu-Terminal Framework: Components/samut_comps_toast.acs

This document describes the toast notification API defined in `Components/samut_comps_toast.acs`.

## Quick Links
- [Purpose](#purpose)
- [Getters](#getters)
- [Setters](#setters)
- [Lifecycle and Display Functions](#lifecycle-and-display-functions)
- [Typical Usage](#typical-usage)

## Purpose
Toast is the framework's lightweight notification widget for short transient messages.

Toast is a singleton component, so its getters and setters do not use a toast id.

## Getters

Functions:
- `Toast_getRect(void)`
- `Toast_getX(void)`
- `Toast_getY(void)`
- `Toast_getString(void)`
- `Toast_getColor(void)`
- `Toast_getBack(void)`
- `Toast_GetLogMessage(void)`

Parameters:
- None.

Purpose:
- Read the toast position, current text, visual background, color, and whether it should also be logged.

Example:
```c
str msg = Toast_getString();
int color = Toast_getColor();
```

## Setters

Functions:
- `Toast_SetRect(int rect)`
- `Toast_setPosition(int x, int y)`
- `Toast_SetString(str string)`
- `Toast_SetColor(int color)`
- `Toast_SetBack(str back)`
- `Toast_SetLogMessage(str logmsg)`

Parameters:
- `rect`: Toast rect handle.
- `x`, `y`: Fixed-point screen position.
- `string`: Toast message text.
- `color`: HUD color constant.
- `back`: Generated tile string used with the toast backdrop font.
- `logmsg`: Boolean-like flag for mirrored logging.

Note:
- Toast backdrops are rendered with `TOSFONT`.
- In `FONTDEF`, glyphs `A` through `I` map to toast-frame graphics such as `TP1` through `TP9`.
- Each tile is 8x8 pixels.

Example:
```c
Toast_SetString("New message");
Toast_SetColor(CR_GREEN);
```

## Lifecycle and Display Functions

### `Toaster_Initialize(void)`
Creates the toast rect and assigns a default message and color.

Parameters:
- None.

Example:
```c
Toaster_Initialize();
```

### `Toaster_ShowToast(str msg, str color)`
Shows a transient toast message without enabling log mirroring.

Parameters:
- `msg`: Toast text.
- `color`: Toast color.

Example:
```c
Toaster_ShowToast("Purchase complete", CR_GREEN);
```

### `Toaster_ShowToastLog(str msg, str color)`
Shows a toast and temporarily marks it as loggable.

Parameters:
- `msg`: Toast text.
- `color`: Toast color.

Example:
```c
Toaster_ShowToastLog("Configuration updated", CR_GOLD);
```

### `Toaster_SetProps(str string, int color)`
Updates the text, rebuilds the background, and stores the color.

Parameters:
- `string`: New toast text.
- `color`: New toast color.

Example:
```c
Toaster_SetProps("Wave unlocked", CR_BLUE);
```

### `Toaster_Setup(str string)`
Measures the text, builds the border string, and stores it as the toast background.

Parameters:
- `string`: Text used to calculate the toast frame size.

Behavior notes:
- strips color codes before measuring
- expands vertically on line breaks
- produces a tile string using `A` through `I` markers
- those markers are rendered through `TOSFONT`, where `A` through `I` are graphic backdrop tiles defined in `FONTDEF`
- each generated tile corresponds to an 8x8 graphic patch

Example:
```c
Toaster_Setup("Ammo refilled\nReady to go");
```

## Typical Usage

```c
Toaster_ShowToast("Objective updated", CR_GREEN);
Toaster_ShowToastLog("Terminal profile saved", CR_GOLD);
```

## Notes
- Toast is commonly used for short feedback after button actions.
- `Toaster_Setup()` dynamically generates the toast backing visual to fit the current message.
