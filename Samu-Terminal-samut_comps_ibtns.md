# Samu-Terminal Framework: Components/samut_comps_ibtns.acs

This document describes the image button API defined in `Components/samut_comps_ibtns.acs`.

## Quick Links
- [Purpose](#purpose)
- [Geometry and State Getters](#geometry-and-state-getters)
- [Behavior Getters](#behavior-getters)
- [Setters](#setters)
- [Creation and Duplication](#creation-and-duplication)
- [Position Helpers](#position-helpers)
- [Panel Integration](#panel-integration)
- [Defaults](#defaults)

## Purpose
Image buttons are the framework's primary clickable visual controls.

Each image button is identified by a button id, usually named `bid` in the ACS source.

## Geometry and State Getters

### `ImgButton_getRect(int bid)`
Returns the rect handle of the image button.

Parameters:
- `bid`: Image button id.

Example:
```c
int rect = ImgButton_getRect(buttonId);
```

### Position and size getters
These functions read the button bounds from its rect.

Functions:
- `ImgButton_getX1(int bid)`
- `ImgButton_getY1(int bid)`
- `ImgButton_getX2(int bid)`
- `ImgButton_getY2(int bid)`
- `ImgButton_getWidth(int bid)`
- `ImgButton_getHeight(int bid)`
- `ImgButton_getXM(int bid)`
- `ImgButton_getYM(int bid)`

Parameters:
- `bid`: Image button id.

Example:
```c
int centerX = ImgButton_getXM(buttonId);
int centerY = ImgButton_getYM(buttonId);
```

### Offset-aware bounds getters
These helpers include panel or manual offsets when checking interaction.

Functions:
- `Imgbutton_GetX1Offseted(int bid)`
- `Imgbutton_GetY1Offseted(int bid)`
- `Imgbutton_GetX2Offseted(int bid)`
- `Imgbutton_GetY2Offseted(int bid)`
- `Imgbutton_GetXMOffseted(int bid)`
- `Imgbutton_GetYMOffseted(int bid)`

Parameters:
- `bid`: Image button id.

Example:
```c
int hoverLeft = Imgbutton_GetX1Offseted(buttonId);
```

### State getters
These functions return the main stored properties of the button.

Functions:
- `ImgButton_getTag(int bid)`
- `ImgButton_getImage(int bid)`
- `ImgButton_getHoverImage(int bid)`
- `ImgButton_getShow(int bid)`
- `ImgButton_getHudId(int bid)`
- `ImgButton_getParent(int bid)`
- `ImgButton_getParentId(int bid)`
- `ImgButton_getOffsetX(int bid)`
- `ImgButton_getOffsetY(int bid)`
- `ImgButton_getColor(int bid)`
- `ImgButton_getGrabable(int bid)`
- `ImgButton_getGrabState(int bid)`
- `ImgButton_getTooltip(int bid)`
- `ImgButton_getDrawMode(int bid)`
- `ImgButton_getDispCharacter(int bid)`

Parameters:
- `bid`: Image button id.

Example:
```c
str patch = ImgButton_getImage(buttonId);
int color = ImgButton_getColor(buttonId);
```

## Behavior Getters

### Execute getters
These getters describe what the button does on click or hover.

Functions:
- `ImgButton_getExecute(int bid)`
- `ImgButton_getExeArg1(int bid)`
- `ImgButton_getExeArg2(int bid)`
- `ImgButton_getExeArg3(int bid)`
- `ImgButton_getExeHover(int bid)`
- `ImgButton_getExeHoverArg1(int bid)`
- `ImgButton_getExeHoverArg2(int bid)`
- `ImgButton_getExeHoverArg3(int bid)`

Parameters:
- `bid`: Image button id.

Example:
```c
int clickCmd = ImgButton_getExecute(buttonId);
int hoverCmd = ImgButton_getExeHover(buttonId);
```

### `ImgButton_isPanelAbsolute(int bid)`
Returns whether the button belongs to a panel as an absolute-position child.

Parameters:
- `bid`: Image button id.

Example:
```c
bool isAbsolute = ImgButton_isPanelAbsolute(buttonId);
```

## Setters

### Core rect setters
Functions:
- `ImgButton_setRect(int bid, int rect)`
- `ImgButton_setPosition(int bid, int x, int y)`
- `ImgButton_setDimensions(int bid, int w, int h)`

Parameters:
- `bid`: Image button id.
- `rect`: Rect handle to assign.
- `x`, `y`: New fixed-point position.
- `w`, `h`: New fixed-point size.

Example:
```c
ImgButton_setPosition(buttonId, 96.0, 72.0);
ImgButton_setDimensions(buttonId, 32.0, 32.0);
```

### Visual and grouping setters
Functions:
- `ImgButton_setTag(int bid, int tag)`
- `ImgButton_setImage(int bid, str img)`
- `ImgButton_setHoverImage(int bid, str img)`
- `ImgButton_setHudId(int bid, int hid)`
- `ImgButton_setTooltip(int bid, str stringme)`
- `ImgButton_setShow(int bid, bool state)`
- `ImgButton_setOffsets(int bid, int x, int y)`
- `ImgButton_setColor(int bid, int color)`
- `ImgButton_setDrawMode(int bid, int mode)`
- `ImgButton_setDispCharacter(int bid, str character)`

Parameters:
- `bid`: Image button id.
- `tag`: Visibility/page tag.
- `img`: Patch name for the normal or hover image.
- `hid`: HUD id used while drawing.
- `stringme`: Tooltip text.
- `state`: Visibility state.
- `x`, `y`: Fixed-point offsets.
- `color`: HUD color constant.
- `mode`: Draw mode used by the renderer.
- `character`: Character used for alternate draw modes.

Example:
```c
ImgButton_setImage(buttonId, "BTNBUY");
ImgButton_setHoverImage(buttonId, "BTNHOV");
ImgButton_setTooltip(buttonId, "Buy shells");
ImgButton_setShow(buttonId, true);
```

### Behavior setters
Functions:
- `ImgButton_setExecute(int bid, int execute)`
- `ImgButton_setArgs(int bid, int arg1, int arg2, int arg3)`
- `ImgButton_setExeHover(int bid, int execute)`
- `ImgButton_setArgsHover(int bid, int arg1, int arg2, int arg3)`
- `ImgButton_setParent(int bid, int parent)`
- `ImgButton_setParentId(int bid, int parent)`
- `ImgButton_setGrabable(int bid, int state)`
- `ImgButton_setGrabState(int bid, int state)`

Parameters:
- `bid`: Image button id.
- `execute`: Command id dispatched on click or hover.
- `arg1`, `arg2`, `arg3`: Execution arguments.
- `parent`: Panel id or panel-slot id depending on the function.
- `state`: Boolean-like integer used for drag support.

Example:
```c
ImgButton_setExecute(buttonId, STEXE_OPEN);
ImgButton_setArgs(buttonId, tagId, 0, 0);
ImgButton_setExeHover(buttonId, 0);
```

## Creation and Duplication

### Direct constructors

#### `ImgButton_Add(int x, int y, int w, int h)`
Creates a new button at an explicit position.

Parameters:
- `x`, `y`: Fixed-point screen position.
- `w`, `h`: Fixed-point size.

Example:
```c
int buttonId = ImgButton_Add(64.0, 80.0, 32.0, 32.0);
```

#### Layout constructors
Functions:
- `ImgButton_AddGrid(int grid, int row, int col, int w, int h)`
- `ImgButton_AddCard(int grid, int cell, int w, int h)`
- `ImgButton_AddCardOff(int grid, int cell, int w, int h, int offx, int offy)`

Parameters:
- `grid` or `card`: Layout id.
- `row`, `col`, `cell`: Slot selection inside that layout.
- `w`, `h`: Button size.
- `offx`, `offy`: Optional fixed-point offsets.

Example:
```c
int buttonId = ImgButton_AddGrid(myGrid, 1, 2, 32.0, 32.0);
```

### Duplication constructors
These constructors copy the properties currently saved through the component duplication path.

Functions:
- `ImgButton_Dup(int x, int y, int w, int h)`
- `ImgButton_DupGrid(int grid, int row, int col, int w, int h)`
- `ImgButton_DupCard(int grid, int cell, int w, int h)`
- `ImgButton_DupGridOff(int grid, int row, int col, int w, int h, int offx, int offy)`
- `ImgButton_DupCardOff(int grid, int cell, int w, int h, int offx, int offy)`

Parameters:
- Follow the same layout and size rules as the add variants.

Example:
```c
int cloneId = ImgButton_DupGrid(myGrid, 0, 0, 32.0, 32.0);
```

## Position Helpers

Functions:
- `ImgButton_SetPosToGridOff(int i, int grid, int row, int col, int offx, int offy)`
- `ImgButton_SetPosToCardOff(int i, int card, int cell, int offx, int offy)`
- `ImgButton_SetPosToGrid(int i, int grid, int row, int col)`
- `ImgButton_SetPosToCard(int i, int card, int cell)`

Purpose:
- Repositions an existing image button using a grid or card layout.

Example:
```c
ImgButton_SetPosToCard(buttonId, myCard, 3);
```

## Panel Integration

### Parent-relative helpers

#### `ImgButton_Add_P(int coffx, int coffy, int w, int h, int align, int parent)`
Creates a button relative to another rect using alignment rules.

Parameters:
- `coffx`, `coffy`: Fixed-point offsets from the aligned anchor.
- `w`, `h`: Button size.
- `align`: Alignment constant such as `ST_COMPALIGN_NORTH` or `ST_COMPALIGN_CENTER`.
- `parent`: Parent rect handle.

Example:
```c
int closeBtn = ImgButton_Add_P(0.0, 0.0, 16.0, 16.0, ST_COMPALIGN_NORTH, Panel_getRect(panelId));
```

#### `AdjustImgButton_P(int bid, int offx, int offy, int align, int parent)`
Recomputes the aligned position of an existing button.

Parameters:
- `bid`: Image button id.
- `offx`, `offy`: Fixed-point offsets.
- `align`: Alignment constant.
- `parent`: Parent rect handle.

Example:
```c
AdjustImgButton_P(closeBtn, 4.0, 4.0, ST_COMPALIGN_NORTH, Panel_getRect(panelId));
```

### Panel child helpers
Functions:
- `ImgButton_AddToPanelAbsPos(int w, int h, int panel, int pos, int x, int y)`
- `ImgButton_AddToPanelAbs(int w, int h, int panel, int x, int y)`
- `ImgButton_AddToPanelOff(int w, int h, int panel, int offx, int offy)`
- `ImgButton_AddToPanelPosOff(int w, int h, int panel, int pos, int offx, int offy)`
- `ImgButton_AddToPanelPos(int w, int h, int panel, int pos)`
- `ImgButton_AddToPanel(int w, int h, int panel)`
- `ImgButton_AddToPanelEX(int w, int h, int panel, int pos, int offx, int offy, int absolute)`
- `ImgButton_DupToPanelAbsPos(int copy, int panel, int pos, int x, int y)`
- `ImgButton_DupToPanelAbs(int copy, int panel, int x, int y)`
- `ImgButton_DupToPanelPosOff(int copy, int panel, int pos, int offx, int offy)`
- `ImgButton_DupToPanelOff(int copy, int panel, int offx, int offy)`
- `ImgButton_DupToPanelPos(int copy, int panel, int pos)`
- `ImgButton_DupToPanel(int copy, int panel)`
- `ImgButton_DupToPanelEX(int copy, int panel, int pos, int offx, int offy, int absolute)`

Parameter meanings:
- `copy`: Existing button id to duplicate.
- `panel`: Panel id that will own the button.
- `pos`: Optional anchored slot index inside the panel.
- `x`, `y`: Absolute coordinates inside the panel clip area.
- `offx`, `offy`: Relative offsets for anchored placement.
- `absolute`: Whether the panel child should ignore anchored flow placement.

Example:
```c
int panelBtn = ImgButton_AddToPanelOff(24.0, 24.0, panelId, 8.0, 8.0);
ImgButton_setImage(panelBtn, "BTNUP");
```

## Defaults
### `ImgButton_SetDefaultProps(int i)`
Applies the default framework state to a newly created image button.

Parameters:
- `i`: Image button id.

Defaults applied:
- empty normal and hover images
- hidden by default
- no execute command
- no hover command
- no panel parent
- tag `-1`
- color `-1`
- dragging disabled
- draw mode `0`
- display character `"A"`

Example:
```c
ImgButton_SetDefaultProps(buttonId);
```
