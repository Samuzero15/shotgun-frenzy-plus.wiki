# Samu-Terminal Framework: Components/samut_comps_imgs.acs

This document describes the image component API defined in `Components/samut_comps_imgs.acs`.

## Quick Links
- [Purpose](#purpose)
- [Getters](#getters)
- [Setters](#setters)
- [Constructors and Duplication](#constructors-and-duplication)
- [Layout Helpers](#layout-helpers)
- [Panel Helpers](#panel-helpers)
- [Other Helpers](#other-helpers)

## Purpose
Images are non-interactive visual components used for decoration, icons, framing, and static page art.

Each image component is identified by an image id, usually named `bid`.

## Getters

### Geometry getters
Functions:
- `Image_getRect(int bid)`
- `Image_getX(int bid)`
- `Image_getY(int bid)`

Parameters:
- `bid`: Image id.

Example:
```c
int imageRect = Image_getRect(imageId);
```

### Property getters
Functions:
- `Image_getTag(int bid)`
- `Image_getFile(int bid)`
- `Image_getShow(int bid)`
- `Image_getParent(int bid)`
- `Image_getParentId(int bid)`
- `Image_getAlignX(int bid)`
- `Image_getAlignY(int bid)`
- `Image_getOffsetX(int bid)`
- `Image_getOffsetY(int bid)`
- `Image_getHudId(int bid)`
- `Image_getScaleX(int bid)`
- `Image_getScaleY(int bid)`

Parameters:
- `bid`: Image id.

Example:
```c
str patch = Image_getFile(imageId);
int scaleX = Image_getScaleX(imageId);
```

### `Image_isPanelAbsolute(int bid)`
Returns whether the image is registered as an absolute panel child.

Parameters:
- `bid`: Image id.

Example:
```c
bool absolute = Image_isPanelAbsolute(imageId);
```

## Setters

### Core setters
Functions:
- `Image_setRect(int bid, int rect)`
- `Image_setTag(int bid, int tag)`
- `Image_setPosition(int bid, int x, int y)`
- `Image_setFile(int bid, str file)`
- `Image_setParent(int bid, int parent)`
- `Image_setParentId(int bid, int parid)`
- `Image_setHudID(int bid, int hudId)`
- `Image_setShow(int bid, bool visible)`

Parameters:
- `bid`: Image id.
- `rect`: Rect handle.
- `tag`: Visibility/page tag.
- `x`, `y`: Fixed-point position.
- `file`: Patch or graphic name.
- `parent`: Panel id.
- `parid`: Panel child slot id.
- `hudId`: HUD slot used for drawing.
- `visible`: Visibility state.

Example:
```c
Image_setFile(imageId, "AMMOICON");
Image_setShow(imageId, true);
```

### Alignment and scale setters
Functions:
- `Image_setAligns(int bid, int alx, int aly)`
- `Image_setOffsets(int bid, int offx, int offy)`
- `Image_setScale(int bid, int scalex, int scaley)`

Parameters:
- `bid`: Image id.
- `alx`, `aly`: HUD alignment constants.
- `offx`, `offy`: Fixed-point offsets.
- `scalex`, `scaley`: Fixed-point draw scale.

Example:
```c
Image_setScale(imageId, 2.0, 2.0);
Image_setOffsets(imageId, 4.0, 0.0);
```

## Constructors and Duplication

### Direct constructors
Functions:
- `Image_Add(int x, int y, str file)`
- `Image_AddGrid(int grid, int row, int col, str file)`
- `Image_AddCard(int grid, int cell, str file)`
- `Image_AddCardOff(int grid, int cell, str file, int offx, int offy)`

Parameters:
- `x`, `y`: Explicit fixed-point position.
- `grid`, `row`, `col`, `cell`: Layout destination.
- `file`: Graphic patch name.
- `offx`, `offy`: Optional fixed-point offsets.

Example:
```c
int imageId = Image_Add(40.0, 32.0, "LOGO");
```

### Duplication constructors
Functions:
- `Image_AddDup(int x, int y, int w, int h)`
- `Image_AddDupGrid(int grid, int row, int col, int w, int h)`
- `Image_AddDupCard(int grid, int cell, int w, int h)`

Purpose:
- Create a new image component using properties loaded from the current duplication buffer.

Example:
```c
int copyId = Image_AddDup(64.0, 64.0, 16.0, 16.0);
```

## Layout Helpers

Functions:
- `Image_SetPosToGridOff(int i, int grid, int row, int col, int offx, int offy)`
- `Image_SetPosToCardOff(int i, int card, int cell, int offx, int offy)`
- `Image_SetPosToGrid(int i, int grid, int row, int col)`
- `Image_SetPosToCard(int i, int card, int cell)`

Example:
```c
Image_SetPosToGrid(imageId, iconGrid, 1, 1);
```

## Panel Helpers

### Panel add helpers
Functions:
- `Image_AddToPanelAbs(str file, int panel, int offx, int offy)`
- `Image_AddToPanelOff(str file, int panel, int offx, int offy)`
- `Image_AddToPanelPos(str file, int panel, int pos)`
- `Image_AddToPanel(str file, int panel)`
- `Image_AddToPanelEX(str file, int panel, int pos, int offx, int offy, bool absolute)`

Parameters:
- `file`: Patch name.
- `panel`: Panel id.
- `pos`: Optional anchored slot.
- `offx`, `offy`: Absolute or anchored offsets.
- `absolute`: Whether the child uses absolute placement.

Example:
```c
int bannerId = Image_AddToPanelOff("BANNER", panelId, 0.0, 0.0);
```

### Panel duplication helpers
Functions:
- `Image_DupToPanelAbs(int copy, int panel, int offx, int offy)`
- `Image_DupToPanelOff(int copy, int panel, int offx, int offy)`
- `Image_DupToPanelPos(int copy, int panel, int pos)`
- `Image_DupToPanel(int copy, int panel)`
- `Image_DupToPanelEX(int copy, int panel, int pos, int offx, int offy, bool absolute)`

Example:
```c
int copiedBanner = Image_DupToPanelOff(imageId, panelId, 8.0, 8.0);
```

## Other Helpers

### `UpdateImage(int bid, int condit)`
Updates the visibility of a panel-owned image.

Parameters:
- `bid`: Image id.
- `condit`: Boolean-like visible state.

Example:
```c
UpdateImage(imageId, true);
```

### `Image_SetDefaultProps(int i)`
Applies the default image state.

Parameters:
- `i`: Image id.

Defaults applied:
- empty image file
- hidden by default
- left/top alignment
- zero offsets
- no parent panel
- default HUD id
- tag `-1`
- scale `1.0, 1.0`

Example:
```c
Image_SetDefaultProps(imageId);
```

### `ImgButton_CheckHover(int which)`
Returns whether a visible image button is currently hovered.

Parameters:
- `which`: Image button id.

Example:
```c
if (ImgButton_CheckHover(buttonId)) {
	SamuTerm_Say("Hovered");
}
```

## Notes
- Images share many placement patterns with labels and buttons.
- They are commonly used as background or frame elements inside the framework.
