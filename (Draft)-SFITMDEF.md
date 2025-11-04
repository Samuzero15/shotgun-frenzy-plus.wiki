# 💰 Item and Drop Configuration Directives

This document outlines the syntax and parameters for various configuration directives related to monster drops, runes, and terminal-sold items.

---

## ItemDrop
Adds an item to be dropped by standard monsters.

### Syntax
\`\`\`
ItemDrop, int Monster_class_0_6, str actor, fixed chance_percent, [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`Monster_class_0_6\`** | \`int\` | The monster class (from **0** to **6**) that can drop the item. |
| **\`actor\`** | \`string\` | The actor or class name of the item to be dropped. |
| **\`chance_percent\`** | \`fixed\` | The chance (as a percentage, e.g., \`0.05\` for 5%) for the item to drop. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the drop to specific player classes (space-separated). |

---

## ItemDropChampion
Adds an item to be dropped specifically by champion monsters.

### Syntax
\`\`\`
ItemDropChampion, int Monster_class_0_6, str actor, fixed chance_percent, [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`Monster_class_0_6\`** | \`int\` | The champion monster class (from **0** to **6**) that can drop the item. |
| **\`actor\`** | \`string\` | The actor or class name of the item to be dropped. |
| **\`chance_percent\`** | \`fixed\` | The chance (as a percentage) for the item to drop. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the drop to specific player classes (space-separated). |

---

## ItemDropRune
Adds a chance for a rune to be dropped by monsters.

### Syntax
\`\`\`
ItemDropRune, int Monster_class_0_6, int rune_tier_1_4, fixed chance_percent
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`Monster_class_0_6\`** | \`int\` | The monster class (from **0** to **6**) that can drop the rune. |
| **\`rune_tier_1_4\`** | \`int\` | The tier of the rune that can be dropped (from **1** to **4**). |
| **\`chance_percent\`** | \`fixed\` | The chance (as a percentage) for the rune to drop. |

---

## AddRune
Adds a Rune to the pool, allowing it to be spawned by champions and sold at the health terminal.

### Syntax
\`\`\`
AddRune, int rune_tier_1_4, str rune_giver, str rune_power, str title, str buttonsprite
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`rune_tier_1_4\`** | \`int\` | The tier of the rune (from **1** to **4**). |
| **\`rune_giver\`** | \`string\` | The actor or class name of the rune item that grants the power. |
| **\`rune_power\`** | \`string\` | The identifier for the actual power/effect granted by the rune. |
| **\`title\`** | \`string\` | The language string identifier for the rune's display title. |
| **\`buttonsprite\`** | \`string\` | The sprite name used for the rune's button in the terminal UI. |

---

## AddHidden
Adds a deployable item to be sold in the **Ammo Terminal** which is **hidden** from the UI.

### Syntax
\`\`\`
AddHidden, str item_actor, int max_items, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`item_actor\`** | \`string\` | The actor or class name of the item. |
| **\`max_items\`** | \`int\` | The maximum number of this item a player can carry. |
| **\`lang_data\`** | \`string\` | The language string identifier for the item's display name and description. |
| **\`show_in_hud\`** | \`bool\` (Optional) | If **\`true\`**, the item count is shown in the HUD. |
| **\`not_in_classic\`** | \`bool\` (Optional) | If **\`true\`**, the item is excluded from classic mode. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddDeployable
Adds a deployable item to be sold in the **Ammo Terminal**.

### Syntax
\`\`\`
AddDeployable, str item_actor, int max_items, str cvar_price, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`item_actor\`** | \`string\` | The actor or class name of the item. |
| **\`max_items\`** | \`int\` | The maximum number of this item a player can carry. |
| **\`cvar_price\`** | \`string\` | The cvar to control the item's buy price on the terminal. |
| **\`lang_data\`** | \`string\` | The language string identifier for the item's display name and description. |
| **\`show_in_hud\`** | \`bool\` (Optional) | If **\`true\`**, the item count is shown in the HUD. |
| **\`not_in_classic\`** | \`bool\` (Optional) | If **\`true\`**, the item is excluded from classic mode. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddItem
Adds a general item to be sold in the **Ammo Terminal**.

### Syntax
\`\`\`
AddItem, str item_actor, int max_items, str cvar_price, str lang_data, [bool show_in_hud], [bool not_in_classic], [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`item_actor\`** | \`string\` | The actor or class name of the item. |
| **\`max_items\`** | \`int\` | The maximum number of this item a player can carry. |
| **\`cvar_price\`** | \`string\` | The cvar to control the item's buy price on the terminal. |
| **\`lang_data\`** | \`string\` | The language string identifier for the item's display name and description. |
| **\`show_in_hud\`** | \`bool\` (Optional) | If **\`true\`**, the item count is shown in the HUD. |
| **\`not_in_classic\`** | \`bool\` (Optional) | If **\`true\`**, the item is excluded from classic mode. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the item to specific player classes (space-separated). |

---

## AddPowerup
Adds a powerup to be sold by the **Health Terminal**.

### Syntax
\`\`\`
AddPowerup, str item_actor, int max_items, str cvar_price, str lang_data, int color, int powerid, str announcer_sound, [bool show_in_hud], [bool not_in_classic], [str for_class]
\`\`\`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **\`item_actor\`** | \`string\` | The actor or class name of the item. |
| **\`max_items\`** | \`int\` | The maximum number of this item a player can carry. |
| **\`cvar_price\`** | \`string\` | The cvar to control the item's buy price on the terminal. |
| **\`lang_data\`** | \`string\` | The language string identifier for the item's display name and description. |
| **\`color\`** | \`int\` | A numerical value representing the powerup's color. |
| **\`powerid\`** | \`int\` | A unique ID associated with the powerup's effect. |
| **\`announcer_sound\`** | \`string\` | The sound identifier for the announcer when the powerup is activated. |
| **\`show_in_hud\`** | \`bool\` (Optional) | If **\`true\`**, the item count is shown in the HUD. |
| **\`not_in_classic\`** | \`bool\` (Optional) | If **\`true\`**, the item is excluded from classic mode. |
| **\`for_class\`** | \`string\` (Optional) | Restricts the item to specific player classes (space-separated). |