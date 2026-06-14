# Samu-Terminal Framework: Components/samut_comps_panels.acs

This document describes the panel/container API defined in `Components/samut_comps_panels.acs`.

## Quick Links
- [Purpose](#purpose)
- [Panel State Accessors](#panel-state-accessors)
- [Configuration Setters](#configuration-setters)
- [Creation and Child Registration](#creation-and-child-registration)
- [Interaction Helpers](#interaction-helpers)
- [Layout and Scroll Helpers](#layout-and-scroll-helpers)
- [Defaults](#defaults)

## Purpose
Panels are scrollable, clipped container widgets. They are one of the most important framework primitives because they provide grouping, automatic child placement, clipping, anchoring, and scroll button support.

## Panel State Accessors

Panels are identified by a panel id, usually named `pid`.

### Geometry and visual state getters
Functions:
- `Panel_getRect(int pid)`
- `Panel_getX(int pid)`
- `Panel_getY(int pid)`
- `Panel_getWidth(int pid)`
- `Panel_getHeight(int pid)`
- `Panel_getTag(int pid)`
- `Panel_getColor(int pid)`
- `Panel_getBack(int pid)`
- `Panel_getShow(int pid)`
- `Panel_getHudId(int pid)`

Parameters:
- `pid`: Panel id.

Example:
```c
int width = Panel_getWidth(panelId);
int color = Panel_getColor(panelId);
```

### Virtual area and component count getters
Functions:
- `Panel_GetVirtualOffsetX(int pid)`
- `Panel_GetVirtualOffsetY(int pid)`
- `Panel_GetVirtualWidth(int pid)`
- `Panel_GetVirtualHeight(int pid)`
- `Panel_GetNumberOfComps(int pid)`
- `Panel_GetNumberOfCompsAbs(int pid)`

Purpose:
- Read the current scroll offset, scrollable size, and how many children are registered.

Example:
```c
int scrollX = Panel_GetVirtualOffsetX(panelId);
int childCount = Panel_GetNumberOfComps(panelId);
```

### Title, scroll, spacing, and clip getters
Functions:
- `Panel_GetTitle(int pid)`
- `Panel_GetTitleHudId(int pid)`
- `Panel_GetTitleAnchorX(int pid)`
- `Panel_GetTitleAnchorY(int pid)`
- `Panel_GetScrollX(int pid)`
- `Panel_GetScrollY(int pid)`
- `Panel_GetColumns(int pid)`
- `Panel_GetSpacingX(int pid)`
- `Panel_GetSpacingY(int pid)`
- `Panel_GetClipX1(int pid)`
- `Panel_GetClipY1(int pid)`
- `Panel_GetClipWidth(int pid)`
- `Panel_GetClipHeight(int pid)`
- `Panel_GetClipX2(int pid)`
- `Panel_GetClipY2(int pid)`

Example:
```c
int clipWidth = Panel_GetClipWidth(panelId);
int spacingY = Panel_GetSpacingY(panelId);
```

### Anchor and scroll-behavior getters
Functions:
- `Panel_GetAnchorX(int pid)`
- `Panel_GetAnchorY(int pid)`
- `Panel_GetAnchorPointX(int pid)`
- `Panel_GetAnchorPointY(int pid)`
- `Panel_GetAnchorPointOffX(int pid)`
- `Panel_GetAnchorPointOffY(int pid)`
- `Panel_GetScrollSpace(int pid)`
- `Panel_GetScrollSpeedDiv(int pid)`
- `Panel_GetScrollSpeedCap(int pid)`
- `Panel_GetAutoscroll(int pid)`
- `Panel_GetBackFont(int pid)`

Example:
```c
int anchorX = Panel_GetAnchorX(panelId);
int speedCap = Panel_GetScrollSpeedCap(panelId);
```

## Configuration Setters

### Core panel setters
Functions:
- `Panel_setRect(int pid, int rect)`
- `Panel_setTag(int pid, int tag)`
- `Panel_setColor(int pid, int color)`
- `Panel_setBack(int pid, str back)`
- `Panel_setHudId(int pid, int hid)`
- `Panel_setShow(int pid, bool show)`
- `Panel_SetTitle(int pid, int title)`
- `Panel_SetTitleHudId(int pid, int hid)`

Parameters:
- `pid`: Panel id.
- `rect`: Rect handle.
- `tag`: Visibility/page tag.
- `color`: HUD color constant.
- `back`: Generated tile string used with the panel backdrop font.
- `hid`: HUD id.
- `show`: Visibility state.
- `title`: Title string.

Note:
- Panel backdrops are drawn with `WINFONT` by default.
- In `FONTDEF`, glyphs such as `A` through `M` map to panel-frame graphics like `WP1` through `WP13`.
- Each tile used by the backdrop font is 8x8 pixels.

Example:
```c
Panel_setColor(panelId, CR_RED);
Panel_SetTitle(panelId, "Vendor");
Panel_setShow(panelId, true);
```

### Virtual area and scrolling setters
Functions:
- `Panel_SetOffsetX(int pid, int xoff)`
- `Panel_SetOffsetY(int pid, int yoff)`
- `Panel_SetVirtualOffset(int pid, int xoff, int yoff)`
- `Panel_ResetVirtualOffset(int pid)`
- `Panel_SetVirtualSize(int pid, int w, int h)`
- `Panel_SetScrollAmount(int pid, int x, int y)`
- `Panel_SetScrollSpace(int pid, int scrollspace)`
- `Panel_SetScrollSpeedDiv(int pid, int speeddiv)`
- `Panel_SetScrollSpeedCap(int pid, int speedcap)`
- `Panel_SetAutoscroll(int pid, int automove)`

Parameters:
- `pid`: Panel id.
- `xoff`, `yoff`: Fixed-point scroll offset.
- `w`, `h`: Virtual content size.
- `x`, `y`: Scroll step size.
- `scrollspace`: Space used before autoscroll triggers.
- `speeddiv`: Scroll speed divisor.
- `speedcap`: Maximum scroll speed.
- `automove`: Boolean-like autoscroll flag.

Example:
```c
Panel_SetVirtualSize(panelId, 0.0, 128.0);
Panel_SetScrollAmount(panelId, 0.0, 8.0);
```

### Clip and anchor setters
Functions:
- `Panel_SetClipWidth(int pid, int w)`
- `Panel_SetClipHeight(int pid, int h)`
- `Panel_ResetClipRect(int pid)`
- `Panel_SetClipRect(int pid, int x, int y, int w, int h)`
- `Panel_SetColumns(int pid, int x)`
- `Panel_SetSpacing(int pid, int x, int y)`
- `Panel_SetTitleAnchors(int pid, int anchorx, int anchory)`
- `Panel_SetAnchors(int pid, int anchorx, int anchory)`
- `Panel_SetAnchorPoint(int pid, int x, int y)`
- `Panel_SetAnchorOffset(int pid, int x, int y)`
- `Panel_SetBackFont(int pid, int backfont)`

Parameters:
- `pid`: Panel id.
- `x`, `y`, `w`, `h`: Clip or anchor geometry values.
- `anchorx`, `anchory`: Anchor constants.
- `backfont`: Font name used by the background generator.

Example:
```c
Panel_SetClipRect(panelId, -1, -1, -1, -1);
Panel_SetSpacing(panelId, 0.0, 16.0);
Panel_SetAnchors(panelId, STPANEL_ANCHOR_LEFT, STPANEL_ANCHOR_TOP);
```

### Component count setters
Functions:
- `Panel_ResetCompNumber(int pid)`
- `Panel_AddCompNumber(int pid)`
- `Panel_ResetCompAbsNumber(int pid)`
- `Panel_AddCompAbsNumber(int pid)`

Purpose:
- Maintain the internal counters used while registering children.

## Creation and Child Registration

### `Panel_Add(int x, int y, int wx8, int hx8)`
Creates a panel with generated frame/background visuals.

Parameters:
- `x`, `y`: Top-left fixed-point panel position.
- `wx8`, `hx8`: Interior size measured in 8-pixel tiles.

Example:
```c
int panelId = Panel_Add(64.0, 48.0, 20, 10);
```

### `Panel_AddCompEx(...)`
Registers a child component into a panel, places it, and tracks whether it is absolute or anchored.

Real signature:
- `Panel_AddCompEX(int p, int type, int id, int numb_pos, int offx, int offy, bool absolute)`

Parameters:
- `p`: Panel id.
- `type`: Component type constant such as `STCOMP_IBTN` or `STCOMP_LBL`.
- `id`: Child component id.
- `numb_pos`: Anchored slot index. Use `-1` for automatic append.
- `offx`, `offy`: Fixed-point offsets.
- `absolute`: Whether the child ignores anchored flow placement.

Example:
```c
Panel_AddCompEX(panelId, STCOMP_LBL, labelId, -1, 0.0, 8.0, false);
```

### `Panel_MakeScrollButton(...)`
Creates one of the panel's scroll buttons.

Real signature:
- `Panel_MakeScrollButton(int i, int id, int x, int y, int scrollx, int scrolly, int img, int char)`

Parameters:
- `i`: Panel id.
- `id`: Scroll button slot index.
- `x`, `y`: Fixed-point button position.
- `scrollx`, `scrolly`: Scroll delta applied when clicked.
- `img`: Patch or tile index used by the button.
- `char`: Display character used by draw-mode rendering.

Example:
```c
Panel_MakeScrollButton(panelId, 0, 64.0, 56.0, 0, 8.0, "BTNARW", 'A');
```

## Interaction Helpers

### Button hit tests
Functions:
- `Panel_ImgBtnIsClicked(int panel, int ibtn, int key)`
- `Panel_ImgBtnIsHovered(int panel, int ibtn)`
- `Panel_StrBtnIsClicked(int panel, int ibtn, int key)`
- `Panel_StrBtnIsHovered(int panel, int ibtn)`

Parameters:
- `panel`: Panel id.
- `ibtn`: Button id.
- `key`: Input key constant. Use `-1` for hover-only checks.

Example:
```c
if (Panel_ImgBtnIsClicked(panelId, buttonId, BT_USE)) {
	SamuTerm_Say("Clicked");
}
```

### Low-level clip tests
Functions:
- `Panel_ButtonIsClicked(int panel, int btnx1, int btny1, int btnx2, int btny2, int key, bool absolute)`
- `Panel_ContainsComponent(int panel, int btnx1, int btny1, int btnx2, int btny2)`
- `Panel_IntersectsImgButton(int panel, int ibtn)`
- `Panel_IntersectsStrButton(int panel, int ibtn)`

Purpose:
- Test button clipping, hoverability, and panel containment.

Example:
```c
bool inside = Panel_ContainsComponent(panelId, x1, y1, x2, y2);
```

These helpers make panel-contained components obey clipping and panel-relative interaction rules.

## Layout and Scroll Helpers

### `Panel_ApplyClipRect(int pid, int word_wrap_size)`
Applies the panel clip rect to the HUD renderer.

Parameters:
- `pid`: Panel id.
- `word_wrap_size`: Wrap width passed to the HUD clip API.

Example:
```c
Panel_ApplyClipRect(panelId, 32);
```

### `Panel_UpdateAnchorPoint(int pan)`
Recomputes the anchored origin used for flowed panel children.

Parameters:
- `pan`: Panel id.

Example:
```c
Panel_UpdateAnchorPoint(panelId);
```

### `Panel_UpdateScrollButtons(int pan)`
Refreshes the position, visibility, tag, and color of the panel scroll buttons.

Parameters:
- `pan`: Panel id.

Example:
```c
Panel_UpdateScrollButtons(panelId);
```

### `Panel_GenerateBack(int i)`
Builds the panel background tile string from the panel size.

Parameters:
- `i`: Panel id.

Note:
- The returned string is not meant as readable text.
- It is drawn with `WINFONT`, whose glyph letters point to graphic frame tiles from `FONTDEF`.
- Panel backdrops extend beyond `A` through `I` because `WINFONT` also defines extra tiles such as `J` through `M`.

Example:
```c
str frame = Panel_GenerateBack(panelId);
```

## Defaults
### `Panel_SetDefaultProps(int i)`
Applies the framework default configuration for new panels, including title HUD IDs, clipping, scroll speed, and anchor settings.

Parameters:
- `i`: Panel id.

Defaults applied:
- visible state `false`
- tag `0`
- white color
- default HUD ids for background and title
- scroll step `1.0, 1.0`
- one column
- centered title anchors
- left/top flow anchors
- auto clip rect
- default scroll tuning
- background font `"WINFONT"`

Example:
```c
Panel_SetDefaultProps(panelId);
```
