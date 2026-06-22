# Samu-Terminal Framework: Components/samut_comps_numinput.acs

This document describes the numeric input widget API defined in `Components/samut_comps_numinput.acs`.

## Quick Links
- [Purpose](#purpose)
- [Getters](#getters)
- [Setters](#setters)
- [Lifecycle and Update Functions](#lifecycle-and-update-functions)
- [Typical Usage](#typical-usage)

## Purpose
Numeric inputs are reusable step-based value selectors composed of buttons plus a display label.

Numeric inputs are identified by a numeric input id, usually named `id`.

## Getters

### Geometry and linked component getters
Functions:
- `NumInput_getRect(int id)`
- `NumInput_getX(int id)`
- `NumInput_getY(int id)`
- `NumInput_getNextButton(int id)`
- `NumInput_getPrevButton(int id)`
- `NumInput_getLabelNum(int id)`

Parameters:
- `id`: Numeric input id.

Example:
```c
int nextBtn = NumInput_getNextButton(numId);
```

### State getters
Functions:
- `NumInput_getTag(int id)`
- `NumInput_getShow(int id)`
- `NumInput_getBtnDistance(int id)`
- `NumInput_getValue(int id)`
- `NumInput_getMaxValue(int id)`
- `NumInput_getMinValue(int id)`
- `NumInput_getStepValue(int id)`
- `NumInput_getShowNumber(int id)`
- `NumInput_getLabelText(int id)`
- `NumInput_getColor(int id)`
- `NumInput_getLoopValues(int id)`

Parameters:
- `id`: Numeric input id.

Example:
```c
int value = NumInput_getValue(numId);
int maxValue = NumInput_getMaxValue(numId);
```

## Setters

Functions:
- `NumInput_setRect(int id, int rect)`
- `NumInput_setPosition(int id, int x, int y)`
- `NumInput_setNextButton(int id, int sbid)`
- `NumInput_setPrevButton(int id, int sbid)`
- `NumInput_setLabelNum(int id, int lbl)`
- `NumInput_setTag(int id, int tag)`
- `NumInput_setShow(int id, int show)`
- `NumInput_setBtnDistance(int id, int width)`
- `NumInput_setValue(int id, int val)`
- `NumInput_setMaxValue(int id, int maxval)`
- `NumInput_setMinValue(int id, int minval)`
- `NumInput_setStepValue(int id, int step)`
- `NumInput_setShowNumber(int id, int shownum)`
- `NumInput_setLabelText(int id, str string)`
- `NumInput_setColor(int id, int color)`
- `NumInput_setLoopValues(int id, int loop)`
- `NumInput_SetLabelOffsets(int ni, int offx, int offy)`

Parameters:
- `id`: Numeric input id.
- `rect`: Container rect handle.
- `x`, `y`: Fixed-point position.
- `sbid`: Previous or next string-button id.
- `lbl`: Label id used to show the value.
- `tag`: Visibility/page tag.
- `show`: Visible state.
- `width`: Distance between navigation buttons.
- `val`: Current numeric value.
- `maxval`, `minval`: Allowed bounds.
- `step`: Increment or decrement amount.
- `shownum`: Whether the label is shown.
- `string`: Value label template, such as `{n} / {M}`.
- `color`: Shared color for the widget.
- `loop`: Whether min/max wrap around.
- `offx`, `offy`: Fixed-point offsets applied to the value label position (relative to its default centered position).

Example:
```c
NumInput_setMinValue(numId, 1);
NumInput_setMaxValue(numId, 10);
NumInput_setLabelText(numId, "Wave {n} / {M}");

NumInput_SetLabelOffsets(numId, 0.0, 16.0); // shift label 16px down
```

## Lifecycle and Update Functions

### `NumInput_SetDefaultProps(int i)`
Creates the internal previous button, next button, and value label, then assigns default numeric settings.

Parameters:
- `i`: Numeric input id.

Defaults applied:
- hidden by default
- tag `-1`
- button distance `64.0`
- value `1`
- min `1`, max `5`, step `1`
- shows label by default
- label template `{n} / {M}`
- white color
- looping disabled

Example:
```c
NumInput_SetDefaultProps(numId);
```

### `NumInput_Add(int x, int y)`
Creates a numeric input container rect and initializes its internal controls.

Parameters:
- `x`, `y`: Fixed-point top-left position.

Example:
```c
int numId = NumInput_Add(96.0, 120.0);
```

### `NumInput_AddMid(int x, int y)`
Creates a numeric input centered around a point.

Parameters:
- `x`, `y`: Fixed-point center point.

Example:
```c
int numId = NumInput_AddMid(320.0, 240.0);
```

### `NumInput_Update(int i)`
Synchronizes the widget every frame: clamps the value, updates visibility, updates tags, repositions the linked controls, and rebuilds the formatted label text.

Parameters:
- `i`: Numeric input id.

Example:
```c
NumInput_Update(numId);
```

## Typical Usage

```c
int numId = NumInput_Add(96.0, 120.0);
NumInput_setMinValue(numId, 1);
NumInput_setMaxValue(numId, 20);
NumInput_setStepValue(numId, 1);
NumInput_setLabelText(numId, "Level {n} / {M}");
NumInput_setShow(numId, true);
NumInput_Update(numId);
```

## Notes
- Runtime stepping is handled by the generic execute helper `STExecute_NumInputBtns()`.
- `NumInput_Update()` is called from the framework update loop.
