# Samu-Terminal Framework: Components/samut_comps_sbtns.acs

This document describes the string button API defined in `Components/samut_comps_sbtns.acs`.

## Quick Links
- [Purpose](#purpose)
- [Geometry and State Getters](#geometry-and-state-getters)
- [Behavior Getters](#behavior-getters)
- [Setters](#setters)
- [Constructors and Duplication](#constructors-and-duplication)
- [Panel Helpers](#panel-helpers)
- [Sizing Helpers](#sizing-helpers)

## Purpose
String buttons are text-based buttons with dynamically generated backing visuals and integrated execute callbacks.

Each string button is identified by a button id, usually named `bid`.

## Geometry and State Getters

### `StrButton_getRect(int bid)`
Returns the rect handle of the string button.

Parameters:
- `bid`: String button id.

Example:
```c
int rect = StrButton_getRect(buttonId);
```

### Bounds and offset getters
Functions:
- `StrButton_getX1(int bid)`
- `StrButton_getX2(int bid)`
- `StrButton_getY1(int bid)`
- `StrButton_getY2(int bid)`
- `StrButton_getXM(int bid)`
- `StrButton_getYM(int bid)`
- `StrButton_getOffsetX(int bid)`
- `StrButton_getOffsetY(int bid)`
- `Strbutton_GetX1Offseted(int bid)`
- `Strbutton_GetY1Offseted(int bid)`
- `Strbutton_GetX2Offseted(int bid)`
- `Strbutton_GetY2Offseted(int bid)`
- `Strbutton_GetXMOffseted(int bid)`
- `Strbutton_GetYMOffseted(int bid)`
- `StrButton_getWidth(int bid)`
- `StrButton_getHeight(int bid)`

Parameters:
- `bid`: String button id.

Example:
```c
int textCenterX = Strbutton_GetXMOffseted(buttonId);
```

### State getters
Functions:
- `StrButton_getTag(int bid)`
- `StrButton_getText(int bid)`
- `StrButton_getDesc(int bid)`
- `StrButton_getShow(int bid)`
- `StrButton_getColor(int bid)`
- `StrButton_getHudId(int bid)`
- `StrButton_getBack(int bid)`
- `StrButton_getParent(int bid)`
- `StrButton_getParentId(int bid)`
- `StrButton_getBackHudId(int bid)`

Parameters:
- `bid`: String button id.

Example:
```c
str label = StrButton_getText(buttonId);
str back = StrButton_getBack(buttonId);
```

## Behavior Getters

### Execute getters
Functions:
- `StrButton_getExecute(int bid)`
- `StrButton_getExeArg1(int bid)`
- `StrButton_getExeArg2(int bid)`
- `StrButton_getExeArg3(int bid)`
- `StrButton_getExeHover(int bid)`
- `StrButton_getExeHoverArg1(int bid)`
- `StrButton_getExeHoverArg2(int bid)`
- `StrButton_getExeHoverArg3(int bid)`

Parameters:
- `bid`: String button id.

Example:
```c
int command = StrButton_getExecute(buttonId);
```

### `StrButton_isPanelAbsolute(int bid)`
Returns whether the button is an absolute-position panel child.

Parameters:
- `bid`: String button id.

Example:
```c
bool absolute = StrButton_isPanelAbsolute(buttonId);
```

## Setters

### Core rect and text setters
Functions:
- `StrButton_setRect(int bid, int rect)`
- `StrButton_setPosition(int bid, int x, int y)`
- `StrButton_setDimensions(int bid, int w, int h)`
- `StrButton_setTag(int bid, int tag)`
- `StrButton_setText(int bid, str text)`
- `StrButton_setDescription(int bid, str description)`

Parameters:
- `bid`: String button id.
- `rect`: Rect handle.
- `x`, `y`: Fixed-point position.
- `w`, `h`: Fixed-point size.
- `tag`: Visibility/page tag.
- `text`: Text shown inside the button.
- `description`: Extra descriptive text, commonly used as metadata or tooltip-style content.

Example:
```c
StrButton_setText(buttonId, "Buy Ammo");
StrButton_setDescription(buttonId, "Purchase one ammo stack");
```

### Display and parent setters
Functions:
- `StrButton_setShow(int bid, bool show)`
- `StrButton_setShowEx(int bid, bool show, bool update_panel_flag)`
- `StrButton_setColor(int bid, int color)`
- `StrButton_setHudId(int bid, int hudid)`
- `StrButton_setBackHudId(int bid, int hudid)`
- `StrButton_setBack(int bid, str back)`
- `StrButton_setParent(int bid, str panel)`
- `StrButton_setParentId(int bid, str panel_id)`
- `StrButton_setOffsets(int bid, int x, int y)`

Parameters:
- `bid`: String button id.
- `show`: Visibility state.
- `update_panel_flag`: Reserved flag in the current implementation.
- `color`: Text color.
- `hudid`: HUD id for text or generated background.
- `back`: Generated tile string used with the button backdrop font.
- `panel`, `panel_id`: Parent panel bookkeeping values.
- `x`, `y`: Fixed-point offsets.

Note:
- String button backgrounds are rendered with `BTNFONT`.
- In `FONTDEF`, glyphs `A` through `I` point to button-frame graphics such as `BP1` through `BP9`.
- Each tile is 8x8 pixels, so the generated string becomes a tiled graphic frame rather than literal text.

Example:
```c
StrButton_setColor(buttonId, CR_GOLD);
StrButton_setShow(buttonId, true);
```

### Execute setters
Functions:
- `StrButton_setExecute(int bid, int execute)`
- `StrButton_setExeArgs(int bid, int arg1, int arg2, int arg3)`
- `StrButton_setExeHover(int bid, int exe)`
- `StrButton_setExeHoverArgs(int bid, int arg1, int arg2, int arg3)`

Parameters:
- `bid`: String button id.
- `execute` or `exe`: Execute command id.
- `arg1`, `arg2`, `arg3`: Execution arguments.

Example:
```c
StrButton_setExecute(buttonId, STEXE_GTCAT);
StrButton_setExeArgs(buttonId, tagId, 0, 0);
```

### `StrButton_setTextAdjust(int bid, str text)`
Sets the button text and immediately rebuilds the generated backing and dimensions.

Parameters:
- `bid`: String button id.
- `text`: New button text.

Example:
```c
StrButton_setTextAdjust(buttonId, "Confirm Purchase");
```

## Constructors and Duplication

### Direct constructors

#### `StrButton_Add(int x, int y, str string)`
Creates a string button at an explicit position.

Parameters:
- `x`, `y`: Fixed-point position.
- `string`: Initial button text.

Example:
```c
int buttonId = StrButton_Add(120.0, 96.0, "Continue");
```

#### Layout constructors
Functions:
- `StrButton_AddMid(int x, int y, str string)`
- `StrButton_AddGrid(int grid, int row, int col, str string)`
- `StrButton_AddCard(int card, int cell, str string)`
- `StrButton_AddCardOff(int card, int cell, str string, int offx, int offy)`
- `StrButton_AddGridOff(int card, int row, int col, str string, int offx, int offy)`

Purpose:
- Create buttons from a centered point or from grid/card layout slots.

Example:
```c
int buttonId = StrButton_AddMid(320.0, 240.0, "Start");
```

### Duplication helpers
Functions:
- `StrButton_Dup(int copy, int x, int y)`
- `StrButton_DupCard(int copy, int grid, int cell)`
- `StrButton_DupMid(int copy, int x, int y)`

Parameters:
- `copy`: Existing string button id.
- `x`, `y`: New target position.
- `grid`, `cell`: Layout destination for card duplication.

Example:
```c
int cloned = StrButton_Dup(buttonId, 120.0, 128.0);
```

### Position helpers
Functions:
- `StrButton_SetPosToGridOff(int i, int grid, int row, int col, int offx, int offy)`
- `StrButton_SetPosToCardOff(int i, int card, int cell, int offx, int offy)`
- `StrButton_SetPosToGrid(int i, int grid, int row, int col)`
- `StrButton_SetPosToCard(int i, int card, int cell)`

Example:
```c
StrButton_SetPosToGrid(buttonId, menuGrid, 2, 0);
```

## Panel Helpers

### Panel add helpers
Functions:
- `StrButton_AddToPanelAbs(str string, int panel, int x, int y)`
- `StrButton_AddToPanelOff(str string, int panel, int offx, int offy)`
- `StrButton_AddToPanelPos(str string, int panel, int pos)`
- `StrButton_AddToPanel(str string, int panel)`
- `StrButton_AddToPanelEX(str string, int panel, int pos, int offx, int offy, bool absolute)`

Parameters:
- `string`: Button label.
- `panel`: Panel id.
- `pos`: Optional anchored slot index.
- `x`, `y`: Absolute coordinates inside the panel area.
- `offx`, `offy`: Relative offsets.
- `absolute`: Whether the button uses absolute or anchored panel placement.

Example:
```c
int panelButton = StrButton_AddToPanelOff("Accept", panelId, 8.0, 8.0);
```

### Panel duplicate helpers
Functions:
- `StrButton_DupToPanelAbs(int copy, int panel, int x, int y)`
- `StrButton_DupToPanelOff(int copy, int panel, int offx, int offy)`
- `StrButton_DupToPanelPos(int copy, int panel, int pos)`
- `StrButton_DupToPanel(int copy, int panel)`
- `StrButton_DupToPanelEX(int copy, int panel, int pos, int offx, int offy, bool absolute)`

Example:
```c
int cloneInPanel = StrButton_DupToPanelOff(buttonId, panelId, 0.0, 24.0);
```

## Sizing Helpers

### `StrButton_SetDefaultProps(int i)`
Applies the default visual and execution state to a string button.

Parameters:
- `i`: String button id.

Defaults applied:
- empty text and description
- `CR_GRAY` text color
- hidden by default
- no execute command
- default HUD ids for foreground and background
- no panel parent

Example:
```c
StrButton_SetDefaultProps(buttonId);
```

### `StrButton_Setup(int id)`
Measures the current text, generates the background frame, and resizes the button.

Parameters:
- `id`: String button id.

Example:
```c
StrButton_Setup(buttonId);
```

### `StrButton_GenerateBack(int w, int h)`
Generates the tile string used by the string button background.

Parameters:
- `w`: Horizontal interior tile count.
- `h`: Vertical interior tile count.

Note:
- The returned string is intended to be drawn with `BTNFONT`.
- Glyphs `A` through `I` map to button-frame graphics through `FONTDEF`.
- Because those glyphs are graphic tiles, `w` and `h` describe backdrop tile counts, not character counts.

Example:
```c
str back = StrButton_GenerateBack(2, 1);
```

`StrButton_Setup()` recalculates the button size and generated background based on the current text.
