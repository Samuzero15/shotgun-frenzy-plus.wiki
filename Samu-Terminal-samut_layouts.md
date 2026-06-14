# Samu-Terminal Framework: samut_layouts.acs

This document describes the layout helpers defined in `samut_layouts.acs`.

## Quick Links
- [Purpose](#purpose)
- [Card Layout API](#card-layout-api)
- [Grid Layout API](#grid-layout-api)
- [Usage Pattern](#usage-pattern)
- [Examples](#examples)

## Purpose
`samut_layouts.acs` provides lightweight layout generators for positioning UI components without manually computing each coordinate.

It exposes two placement models:
- card layout: linear slot placement
- grid layout: row/column placement

## Card Layout API

### Builder functions

#### `Card_SetPosition(int x, int y)`
Sets the starting point of the card layout.

Parameters:
- `x`, `y`: Fixed-point origin of the first card cell.

Example:
```c
Card_SetPosition(64.0, 80.0);
```

#### `Card_SetCells(int cells)`
Defines how many card slots will be generated.

Parameters:
- `cells`: Number of card entries.

Example:
```c
Card_SetCells(5);
```

#### `Card_SetStep(int step)`
Sets the distance between consecutive card slots.

Parameters:
- `step`: Fixed-point spacing between cells.

Example:
```c
Card_SetStep(24.0);
```

#### `Card_SetVerticalOri(bool yorient)`
Chooses vertical or horizontal card flow.

Parameters:
- `yorient`: `true` for vertical flow, `false` for horizontal flow.

Example:
```c
Card_SetVerticalOri(true);
```

#### `Card_Generate(void)`
Finalizes the current card layout and stores all computed positions.

Parameters:
- None.

Returns:
- Card layout id on success.
- `-1` if the layout save pool is full.

Example:
```c
int cardId = Card_Generate();
```

### Query and cleanup functions

#### `Card_GetX(int card, int cell)`
Returns the X coordinate of a 1-based card cell.

Parameters:
- `card`: Card layout id.
- `cell`: 1-based cell index.

Example:
```c
int x = Card_GetX(cardId, 2);
```

#### `Card_GetY(int card, int cell)`
Returns the Y coordinate of a 1-based card cell.

Parameters:
- `card`: Card layout id.
- `cell`: 1-based cell index.

Example:
```c
int y = Card_GetY(cardId, 2);
```

#### `Card_Clear(int cardid)`
Clears the saved data for one card layout.

Parameters:
- `cardid`: Card layout id.

#### `Card_ClearAll(void)`
Clears every saved card layout and resets the card layout stack.

## Grid Layout API

### Builder functions

#### `Grid_SetPosition(int x, int y)`
Sets the top-left grid origin.

Parameters:
- `x`, `y`: Fixed-point origin of the first grid cell.

Example:
```c
Grid_SetPosition(32.0, 32.0);
```

#### `Grid_SetCellSize(int csx, int csy)`
Sets horizontal and vertical cell spacing.

Parameters:
- `csx`: Fixed-point horizontal step.
- `csy`: Fixed-point vertical step.

Example:
```c
Grid_SetCellSize(48.0, 24.0);
```

#### `Grid_SetDimensions(int rows, int cols)`
Defines the logical size of the grid.

Parameters:
- `rows`: Number of rows.
- `cols`: Number of columns.

Example:
```c
Grid_SetDimensions(3, 4);
```

#### `Grid_Generate(void)`
Finalizes the grid and stores all generated cell positions.

Parameters:
- None.

Returns:
- Grid layout id on success.
- `-1` if the grid save pool is full.

Example:
```c
int gridId = Grid_Generate();
```

### Query and cleanup functions

#### `Grid_GetX(int grid, int row, int col)`
Returns the X coordinate of a 1-based grid cell.

Parameters:
- `grid`: Grid layout id.
- `row`, `col`: 1-based grid coordinates.

Example:
```c
int x = Grid_GetX(gridId, 2, 3);
```

#### `Grid_GetY(int grid, int row, int col)`
Returns the Y coordinate of a 1-based grid cell.

Parameters:
- `grid`: Grid layout id.
- `row`, `col`: 1-based grid coordinates.

Example:
```c
int y = Grid_GetY(gridId, 2, 3);
```

#### `Grid_Clear(int gridid)`
Clears the saved data for one grid layout.

Parameters:
- `gridid`: Grid layout id.

#### `Grid_ClearAll(void)`
Clears every saved grid layout and resets the grid layout stack.

## Usage Pattern
A typical workflow is:
1. Set temporary layout properties.
2. Call `Card_Generate()` or `Grid_Generate()`.
3. Pass the resulting layout ID into component constructors like `*_AddGrid` or `*_AddCard`.

This keeps page-building code compact and avoids hardcoding every component position.

## Examples

Card layout example:

```c
Card_SetPosition(64.0, 80.0);
Card_SetCells(4);
Card_SetStep(24.0);
Card_SetVerticalOri(true);
int cardId = Card_Generate();
```

Grid layout example:

```c
Grid_SetPosition(32.0, 48.0);
Grid_SetCellSize(48.0, 24.0);
Grid_SetDimensions(3, 4);
int gridId = Grid_Generate();
```
