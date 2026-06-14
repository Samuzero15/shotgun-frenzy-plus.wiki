# SFITMDEF: Custom Items, Runes, Powerups and Drops

SFITMDEF is a custom lump that is used to define items, runes, powerups, item drops from monsters and more.

Items defined here can be used inside the monster drops table, it also defines new items, powerups and runes that can be sold on the Health Terminal and shown on the Item HUD.


## Quick Links
- [Parsing Notes](#parsing-notes)
- [ItemDrop](#itemdrop)
- [ItemDropChampion](#itemdropchampion)
- [ItemDropRune](#itemdroprune)
- [AddRune](#addrune)
- [AddHidden](#addhidden)
- [AddDeployable](#adddeployable)
- [AddItem](#additem)
- [AddPowerup](#addpowerup)
- [ReplaceRune](#replacerune)
- [ClearAllDrops](#clearalldrops)
- [ClearDropsForMonsterClass](#cleardropsformonsterclass)
- [ClearAllItems](#clearallitems)
- [Examples](#examples)
- [ClearAllRunes](#clearallrunes)

## Parsing Notes
- Command names are case-insensitive.
- The shared lump parser supports `//` and `/* ... */` comments.
- String values may be quoted.
- Arguments are comma-separated.

---

## ItemDrop
Adds an item to be dropped by standard monsters.

### Syntax
```
ItemDrop, int Monster_class_0_6, str actor, fixed chance_percent, [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`Monster_class_0_6`** | `int` | The monster class (from **0** to **6**) that can drop the item. |
| **`actor`** | `string` | The actor or class name of the item to be dropped. |
| **`chance_percent`** | `fixed` | The chance (as a percentage) for the item to drop. |
| **`for_class`** | `string` (Optional) | Restricts the drop to specific player classes (space-separated). |

---

## ItemDropChampion
Adds an item to be dropped specifically by champion monsters.

### Syntax
```
ItemDropChampion, int Monster_class_0_6, str actor, fixed chance_percent, [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`Monster_class_0_6`** | `int` | The champion monster class (from **0** to **6**) that can drop the item. |
| **`actor`** | `string` | The actor or class name of the item to be dropped. |
| **`chance_percent`** | `fixed` | The chance (as a percentage) for the item to drop. |
| **`for_class`** | `string` (Optional) | Restricts the drop to specific player classes (space-separated). |

---

## ItemDropRune
Adds a chance for a rune to be dropped by monsters.

### Syntax
```
ItemDropRune, int Monster_class_0_6, int rune_tier_1_4, fixed chance_percent
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`Monster_class_0_6`** | `int` | The monster class (from **0** to **6**) that can drop the rune. |
| **`rune_tier_1_4`** | `int` | The tier of the rune that can be dropped (from **1** to **4**). |
| **`chance_percent`** | `fixed` | The chance (as a percentage) for the rune to drop. |

---

## AddRune
Adds a Rune to the pool, allowing it to be spawned by champions and sold at the health terminal.

### Syntax
```
AddRune, int rune_tier_1_4, str rune_giver, str rune_power, str title, str buttonsprite
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`rune_tier_1_4`** | `int` | The tier of the rune (from **1** to **4**). |
| **`rune_giver`** | `string` | The actor or class name of the rune item that grants the power. |
| **`rune_power`** | `string` | The powerup actor for the actual power/effect granted by the rune. |
| **`title`** | `string` | The language string identifier for the rune's display title. |
| **`buttonsprite`** | `string` | The sprite name used for the rune's button in the terminal UI. |

---

## AddHidden
Adds an item that is not sold on any shop terminal, but it is defined and shown on the Item HUD.

### Syntax
```
AddHidden, str item_actor, int max_items, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`item_actor`** | `string` | The actor or class name of the item. |
| **`max_items`** | `int` | The maximum number of this item a player can carry. |
| **`lang_data`** | `string` | The language string identifier for the item's display name and description. |
| **`show_in_hud`** | `bool` (Optional) | If **`true`**, the item is shown in the Item HUD. |
| **`not_in_classic`** | `bool` (Optional) | If **`true`**, the item is excluded from classic mode. |
| **`for_class`** | `string` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddDeployable
Adds a deployable item to be sold in the **Ammo Terminal**.

### Syntax
```
AddDeployable, str item_actor, int max_items, str cvar_price, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`item_actor`** | `string` | The actor or class name of the item. |
| **`max_items`** | `int` | The maximum number of this item a player can carry. |
| **`cvar_price`** | `string` | The cvar to control the item's buy price on the terminal. |
| **`lang_data`** | `string` | The language string identifier for the item's display name and description. |
| **`show_in_hud`** | `bool` (Optional) | If **`true`**, the item is shown in the Item HUD. |
| **`not_in_classic`** | `bool` (Optional) | If **`true`**, the item is excluded from classic mode. |
| **`for_class`** | `string` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddItem
Adds a general item to be sold in the **Ammo Terminal**.

### Syntax
```
AddItem, str item_actor, int max_items, str cvar_price, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`item_actor`** | `string` | The actor or class name of the item. |
| **`max_items`** | `int` | The maximum number of this item a player can carry. |
| **`cvar_price`** | `string` | The cvar to control the item's buy price on the terminal. |
| **`lang_data`** | `string` | The language string identifier for the item's display name and description. |
| **`show_in_hud`** | `bool` (Optional) | If **`true`**, the item is shown in the Item HUD. |
| **`not_in_classic`** | `bool` (Optional) | If **`true`**, the item is excluded from classic mode. |
| **`for_class`** | `string` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddPowerup
Adds a powerup to be sold by the **Health Terminal**.

### Syntax
```
AddPowerup, str item_actor, int max_items, str cvar_price, str lang_data, int color, int powerid, str announcer_sound, [bool show_in_hud], [bool not_in_classic], [str for_class]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`item_actor`** | `string` | The actor or class name of the item. |
| **`max_items`** | `int` | The maximum number of this item a player can carry. |
| **`cvar_price`** | `string` | The cvar to control the item's buy price on the terminal. |
| **`lang_data`** | `string` | The language string identifier for the item's display name and description. |
| **`color`** | `int` | A numerical value representing the powerup's color. |
| **`powerid`** | `int` | A unique ID associated with the powerup's effect. |
| **`announcer_sound`** | `string` | The sound identifier for the announcer when the powerup is activated. |
| **`show_in_hud`** | `bool` (Optional) | If **`true`**, the item is shown in the Item HUD. |
| **`not_in_classic`** | `bool` (Optional) | If **`true`**, the item is excluded from classic mode. |
| **`for_class`** | `string` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## ReplaceRune
Replaces an existing rune definition with new data.

### Syntax
```
ReplaceRune, int rune_tier_1_4, str old_rune_giver, str new_rune_giver, str new_rune_power, str new_title, [str new_buttonsprite]
```

---

## ClearAllDrops
Clears all standard/champion/rune drop definitions.

### Syntax
```
ClearAllDrops
```

---

## ClearDropsForMonsterClass
Clears drop entries for one monster class index.

### Syntax
```
ClearDropsForMonsterClass, int Monster_class_0_6
```

---

## ClearAllItems
Clears all registered item definitions from SFITMDEF.

### Syntax
```
ClearAllItems
```

---

## Examples
```
AddItem, "Inventory_Medkit", 3, "sfp_price_medkit", "ITEM_MEDKIT", true, false, 0
AddDeployable, "Inventory_TurretKit", 2, "sfp_price_turretkit", "ITEM_TURRETKIT", true, false, 0
AddHidden, "Inventory_Keycard", 1, "ITEM_KEYCARD", false, false, 0

AddPowerup, "Inventory_Berserk2", 1, "sfp_price_berserk", "ITEM_BERSERK", 2, 101, "announcer/berserk", true, false, 0

ItemDrop, 2, "Inventory_Medkit", 15.0
ItemDropChampion, 4, "Inventory_Megasphere", 10.0
ItemDropRune, 5, 3, 8.0

AddRune, 2, "RuneGift_Speed", "RunePower_Speed", "RUNE_SPEED", "RNSPEED"
ReplaceRune, 2, "RuneGift_Speed", "RuneGift_SpeedPlus", "RunePower_SpeedPlus", "RUNE_SPEED_PLUS", "RNSPDP"

ClearAllDrops
ClearDropsForMonsterClass, 4
ClearAllItems
ClearAllRunes
```

---

## ClearAllRunes
Clears all registered rune definitions.

### Syntax
```
ClearAllRunes
```