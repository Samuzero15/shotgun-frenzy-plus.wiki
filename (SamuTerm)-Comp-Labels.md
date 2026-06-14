# Samu-Terminal Framework: Components/samut_comps_lbls.acs

This document describes the label component API defined in `Components/samut_comps_lbls.acs`.

## Quick Links
- [Purpose](#purpose)
- [Getters](#getters)
- [Setters](#setters)
- [Constructors and Duplication](#constructors-and-duplication)
- [Layout Helpers](#layout-helpers)
- [Panel Helpers](#panel-helpers)
- [Defaults](#defaults)

## Purpose
Labels are the framework's generic text display components. They support alignment, wrapping, duplication, and optional panel ownership.

Each label is identified by a label id, usually named `bid` in the source.

## Getters

### Geometry getters
Functions:
- `Label_getRect(int bid)`
- `Label_getX(int bid)`
- `Label_getY(int bid)`

Parameters:
- `bid`: Label id.

Example:
```c
int labelRect = Label_getRect(labelId);
```

### Property getters
Functions:
- `Label_getTag(int bid)`
- `Label_getText(int bid)`
- `Label_getShow(int bid)`
- `Label_getFont(int bid)`
- `Label_getColor(int bid)`
- `Label_getParent(int bid)`
- `Label_getParentId(int bid)`
- `Label_getAlignX(int bid)`
- `Label_getAlignY(int bid)`
- `Label_getHudId(int bid)`
- `Label_getWrapWidth(int bid)`
- `Label_getOffsetX(int bid)`
- `Label_getOffsetY(int bid)`

Parameters:
- `bid`: Label id.

Example:
```c
str text = Label_getText(labelId);
int wrap = Label_getWrapWidth(labelId);
```

### `Label_isPanelAbsolute(int bid)`
Returns whether the label is registered as an absolute child inside a panel.

Parameters:
- `bid`: Label id.

Example:
```c
bool absolute = Label_isPanelAbsolute(labelId);
```

## Setters

### Core setters
Functions:
- `Label_setRect(int bid, int rect)`
- `Label_setTag(int bid, int tag)`
- `Label_setPosition(int bid, int x, int y)`
- `Label_setText(int bid, str text)`
- `Label_setShow(int bid, bool visible)`
- `Label_setFont(int bid, str font)`
- `Label_setColor(int bid, int color)`
- `Label_setParent(int bid, int parent)`
- `Label_setHudID(int bid, int hudId)`
- `Label_setWrapWidth(int bid, int wrap)`
- `Label_setParentId(int bid, int pid)`

Parameters:
- `bid`: Label id.
- `rect`: Rect handle.
- `tag`: Visibility/page tag.
- `x`, `y`: Fixed-point position.
- `text`: Label text.
- `visible`: Visibility state.
- `font`: Font lump name.
- `color`: HUD color constant.
- `parent`: Panel id.
- `hudId`: HUD slot for rendering.
- `wrap`: Word-wrap width.
- `pid`: Panel child slot id.

Example:
```c
Label_setText(labelId, "Current Price");
Label_setFont(labelId, "SMALLFNT");
Label_setColor(labelId, CR_GREEN);
```

### Alignment and offset setters
Functions:
- `Label_setAligns(int bid, int alx, int aly)`
- `Label_setOffsets(int bid, int offx, int offy)`

Parameters:
- `bid`: Label id.
- `alx`, `aly`: HUD alignment constants.
- `offx`, `offy`: Fixed-point offsets.

Example:
```c
Label_setAligns(labelId, HUD_ALIGN_CENTER, HUD_ALIGN_TOP);
Label_setOffsets(labelId, 0.0, 8.0);
```

## Constructors and Duplication

### Direct constructor

#### `Label_Add(int x, int y)`
Creates a label at an explicit position.

Parameters:
- `x`, `y`: Fixed-point position.

Example:
```c
int labelId = Label_Add(32.0, 48.0);
```

### Layout constructors
Functions:
- `Label_AddGrid(int grid, int row, int col)`
- `Label_AddGridOff(int grid, int row, int col, int offx, int offy)`
- `Label_AddCard(int grid, int cell)`
- `Label_AddCardOff(int grid, int cell, int offx, int offy)`

Example:
```c
int labelId = Label_AddGrid(menuGrid, 0, 1);
```

### Duplication helpers
Functions:
- `Label_Dup(int copy, int x, int y)`
- `Label_DupGrid(int copy, int grid, int row, int col)`
- `Label_DupCard(int copy, int grid, int cell)`
- `Label_DupGridOff(int copy, int grid, int row, int col, int offx, int offy)`
- `Label_DupCardOff(int copy, int grid, int cell, int offx, int offy)`

Parameters:
- `copy`: Existing label id to duplicate.
- Remaining parameters select the destination.

Example:
```c
int duplicateLabel = Label_Dup(labelId, 32.0, 64.0);
```

## Layout Helpers

Functions:
- `Label_SetPosToGridOff(int i, int grid, int row, int col, int offx, int offy)`
- `Label_SetPosToCardOff(int i, int card, int cell, int offx, int offy)`
- `Label_SetPosToGrid(int i, int grid, int row, int col)`
- `Label_SetPosToCard(int i, int card, int cell)`

Purpose:
- Repositions an existing label according to a grid or card layout.

Example:
```c
Label_SetPosToCard(labelId, infoCard, 2);
```

## Panel Helpers

### Panel add helpers
Functions:
- `Label_AddToPanelAbsPos(int panel, int pos, int x, int y)`
- `Label_AddToPanelAbs(int panel, int x, int y)`
- `Label_AddToPanelPosOff(int panel, int pos, int offx, int offy)`
- `Label_AddToPanelOff(int panel, int offx, int offy)`
- `Label_AddToPanelPos(int panel, int pos)`
- `Label_AddToPanel(int panel)`
- `Label_AddToPanelEX(int panel, int pos, int offx, int offy, bool absolute)`

Parameters:
- `panel`: Panel id.
- `pos`: Optional anchored slot index.
- `x`, `y`: Absolute child position.
- `offx`, `offy`: Anchored offsets.
- `absolute`: Whether the child ignores anchored panel flow.

Example:
```c
int panelLabel = Label_AddToPanelOff(panelId, 8.0, 8.0);
```

### Panel duplication helpers
Functions:
- `Label_DupToPanelAbsPos(int copy, int panel, int pos, int x, int y)`
- `Label_DupToPanelAbs(int copy, int panel, int x, int y)`
- `Label_DupToPanelPosOff(int copy, int panel, int pos, int offx, int offy)`
- `Label_DupToPanelOff(int copy, int panel, int offx, int offy)`
- `Label_DupToPanelPos(int copy, int panel, int pos)`
- `Label_DupToPanel(int copy, int panel)`
- `Label_DupToPanelEX(int copy, int panel, int pos, int offx, int offy, bool absolute)`

Example:
```c
int copiedPanelLabel = Label_DupToPanelOff(labelId, panelId, 0.0, 16.0);
```

## Defaults

### `Label_SetDefaultProps(int i)`
Applies the default label styling and visibility state.

Parameters:
- `i`: Label id.

Defaults applied:
- text `"This is a label"`
- hidden by default
- font `"SMALLFNT"`
- color `CR_WHITE`
- centered alignment
- no wrapping
- default HUD id
- no parent panel
- tag `-1`

Example:
```c
Label_SetDefaultProps(labelId);
```

## Notes
- Labels are used heavily by prompt, title, wallet, and panel content flows.
- The combination of wrap width and panel clip rect is important for readable long text.
