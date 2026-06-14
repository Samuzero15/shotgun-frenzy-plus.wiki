# Samu-Terminal Framework: Components/samut_comps_cursor.acs

This document describes the cursor component API defined in `Components/samut_comps_cursor.acs`.

## Quick Links
- [Purpose](#purpose)
- [Accessors](#accessors)
- [Setters](#setters)
- [Lifecycle and Movement](#lifecycle-and-movement)
- [Tooltip Background Generation](#tooltip-background-generation)
- [Example Flow](#example-flow)

## Purpose
The cursor component tracks the current pointer position, hover anchor, tooltip offsets, and cursor visuals.

The cursor is a singleton component. The framework stores only one cursor rect and updates it every tick while the terminal is active.

## Accessors

### `Cursor_getRect(void)`
Returns the rect handle used by the cursor component.

Parameters:
- None.

Example:
```c
int cursorRect = Cursor_getRect();
```

### `Cursor_getWidth(void)`
Returns the current width of the cursor rect.

Parameters:
- None.

Example:
```c
int cursorWidth = Cursor_getWidth();
```

### `Cursor_getHeight(void)`
Returns the current height of the cursor rect.

Parameters:
- None.

Example:
```c
int cursorHeight = Cursor_getHeight();
```

### `Cursor_getIcon(void)`
Returns the patch name used to draw the cursor icon.

Parameters:
- None.

Example:
```c
str icon = Cursor_getIcon();
```

### `Cursor_getToolTipXAlignFix(void)`
Returns the horizontal threshold used when the tooltip needs alignment correction.

Parameters:
- None.

Example:
```c
int tooltipXFix = Cursor_getToolTipXAlignFix();
```

### `Cursor_getToolTipYAlignFix(void)`
Returns the vertical threshold used when the tooltip needs alignment correction.

Parameters:
- None.

Example:
```c
int tooltipYFix = Cursor_getToolTipYAlignFix();
```

### `Cursor_getTooltipWrapWidth(void)`
Returns the maximum tooltip text width before wrapping.

Parameters:
- None.

Example:
```c
int wrapWidth = Cursor_getTooltipWrapWidth();
```

### `Cursor_getToolTipOffX(void)`
Returns the horizontal tooltip offset relative to the cursor.

Parameters:
- None.

Example:
```c
int tooltipOffX = Cursor_getToolTipOffX();
```

### `Cursor_getToolTipOffY(void)`
Returns the vertical tooltip offset relative to the cursor.

Parameters:
- None.

Example:
```c
int tooltipOffY = Cursor_getToolTipOffY();
```

### `Cursor_getBack(void)`
Returns the generated tooltip background string.

Parameters:
- None.

Example:
```c
str tooltipBack = Cursor_getBack();
```

## Setters

### `Cursor_setRect(int rect)`
Assigns the rect handle that represents the cursor.

Parameters:
- `rect`: Rect handle created elsewhere, usually by `RectCreate()`.

Example:
```c
int rect = RectCreate(CursorX(), CursorY(), 8.0, 8.0);
Cursor_setRect(rect);
```

### `Cursor_setIcon(str icon)`
Changes the cursor image patch.

Parameters:
- `icon`: Lump or patch name used when drawing the cursor.

Example:
```c
Cursor_setIcon("PNTR");
```

### `Cursor_SetToolTipXAlignFix(int range)`
Sets the horizontal alignment correction threshold for tooltip placement.

Parameters:
- `range`: Fixed-point distance used by the tooltip alignment logic.

Example:
```c
Cursor_SetToolTipXAlignFix(64.0);
```

### `Cursor_SetToolTipYAlignFix(int range)`
Sets the vertical alignment correction threshold for tooltip placement.

Parameters:
- `range`: Fixed-point distance used by the tooltip alignment logic.

Example:
```c
Cursor_SetToolTipYAlignFix(0.0);
```

### `Cursor_SetTooltipWrapWidth(int width)`
Defines how wide tooltip text can grow before wrapping.

Parameters:
- `width`: Fixed-point width limit for tooltip text.

Example:
```c
Cursor_SetTooltipWrapWidth(8 * 24);
```

### `Cursor_SetToolTipOffX(int offset)`
Sets the horizontal tooltip offset from the cursor position.

Parameters:
- `offset`: Fixed-point X offset.

Example:
```c
Cursor_SetToolTipOffX(0.0);
```

### `Cursor_SetToolTipOffY(int offset)`
Sets the vertical tooltip offset from the cursor position.

Parameters:
- `offset`: Fixed-point Y offset.

Example:
```c
Cursor_SetToolTipOffY(-12.0);
```

### `Cursor_SetBack(str string)`
Stores the generated background string used behind tooltip text.

Parameters:
- `string`: Generated tile string that describes the tooltip box layout using font glyphs.

Note:
- The cursor tooltip background is not raw ASCII art.
- The string is rendered through the font selected by the renderer, where glyphs `A` through `I` map to graphic patches defined in `FONTDEF`.
- Each glyph tile is 8x8 pixels in the Samu-Terminal backdrop fonts.

Example:
```c
Cursor_SetBack("ABC\nDEF\nGHI");
```

## Lifecycle and Movement

### `Cursor_Initialize(int w, int h)`
Creates the cursor rect at the current hardware cursor position and then applies the default cursor settings.

Parameters:
- `w`: Initial cursor width.
- `h`: Initial cursor height.

Example:
```c
Cursor_Initialize(8.0, 8.0);
```

### `Cursor_SetDefaultProps(void)`
Applies the default icon and default tooltip offsets used by the framework.

Parameters:
- None.

Default values set by this function:
- `icon = "PNTR"`
- `tooltip offset X = 0.0`
- `tooltip offset Y = -12.0`
- `tooltip align fix X = 64.0`
- `tooltip align fix Y = 0.0`
- `tooltip wrap width = 8 * 24`

Example:
```c
Cursor_SetDefaultProps();
```

### `Cursor_UpdatePosition(void)`
Moves the framework cursor rect to the current engine cursor coordinates.

Parameters:
- None.

Example:
```c
Cursor_UpdatePosition();
```

### `Cursor_MoveToRect(int rect)`
Moves the cursor to the center point of another rect.

Parameters:
- `rect`: Target rect handle. The cursor is moved to that rect's center.

Example:
```c
Cursor_MoveToRect(ImgButton_getRect(buttonId));
```

### `Cursor_MoveToPoint(int x, int y)`
Moves the cursor to an explicit point and updates both the engine cursor and the framework rect.

Parameters:
- `x`: Target X position in fixed-point screen coordinates.
- `y`: Target Y position in fixed-point screen coordinates.

Example:
```c
Cursor_MoveToPoint(160.0, 100.0);
```

## Tooltip Background Generation

### `Cursor_GenerateBack(str string)`
Builds a framed tooltip background string from plain text content and stores it through `Cursor_SetBack()`.

Parameters:
- `string`: Tooltip text used to calculate the size of the background box. Color codes are stripped before sizing.

Behavior notes:
- Returns immediately if `string == 0`.
- Counts line breaks and wrapped width.
- Uses a 24-character wrap target.
- Produces a tile string made of `A` through `I` markers.
- Those markers are later rendered through the active backdrop font, where `A` through `I` map to graphic patches from `FONTDEF`.
- In practice, this builds an 8x8-tiled graphic backdrop behind the tooltip text.

Example:
```c
Cursor_GenerateBack("Open the inventory\nPress use to confirm");
```

## Example Flow

Typical cursor setup flow:

```c
Cursor_Initialize(8.0, 8.0);
Cursor_setIcon("PNTR");
Cursor_SetToolTipOffY(-12.0);
Cursor_GenerateBack("Ammo terminal");
Cursor_MoveToRect(StrButton_getRect(myButton));
```

## Notes
- The cursor is a singleton component in the framework.
- It is also used indirectly by keyboard-style selection movement and tooltip rendering.
- Most numeric parameters in this file are fixed-point ACS values, so examples use values like `8.0`, `64.0`, and `-12.0`.
