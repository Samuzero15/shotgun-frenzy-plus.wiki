# SFWEPDEF: Custom Weapon packs, Ammo and Starter items

SFWEPDEF is a custom lump that is used to define weapons, ammo and starter items for each player, which they can be bought on the ammo terminal, or restocked on the Health and Ammo restock pads.

Items defined here can be used inside the monster drops table, it also defines new items, powerups and runes that can be sold on the Health Terminal and shown on the Item HUD.

## Index
- [Parsing Notes](#parsing-notes)
- [AddWeaponPack](#addweaponpack)
- [AddWeaponNoPack](#addweaponnopack)
- [AddWeapon](#addweapon)
- [AddWeaponUp](#addweaponup)
- [AddAmmo](#addammo)
- [StarterItem](#starteritem)
- [StarterWeapon](#starterweapon)
- [ClearAllWeapons](#clearallweapons)
- [ClearAllAmmo](#clearallammo)
- [ReplaceWeaponPack](#replaceweaponpack)
- [ReplaceWeapon](#replaceweapon)
- [ReplaceWeaponUp](#replaceweaponup)
- [Examples](#examples)
- [ClearClasses](#clearclasses)


## Parsing Notes
- Command names are case-insensitive.
- The shared lump parser supports `//` and `/* ... */` comments.
- String values may be quoted.
- Arguments are comma-separated.

## AddWeaponPack
Defines the properties for a **weapon pack** available in the 
**Ammo terminal**.

### Syntax
```
addWeaponPack, int category, str lang_str, str cvar_buy_price, int pressure_add, [str only_for_classes]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`category`** | `int` | Sets the weapon category: **1** = Standard, **2** = Advanced, **3** = Overpowered. |
| **`lang_str`** | `string` | The language string identifier for the weapon pack's display name and descriptions. |
| **`cvar_buy_price`** | `string` | The cvar to control the buy price on the terminal. |
| **`pressure_add`** | `int` | The monster pressure gain when the pack is bought on the terminal. |
| **`only_for_classes`** | `string` (Optional) | Restricts the weapon pack to specific player classes (space-separated). **`0`** means everyone can use it. |

---

## AddWeaponNoPack
Defines the properties for a weapon's ammo type **without a pack**. This is typically used for **starter weapons** to allow them to be upgradable on the terminal.

### Syntax
```
addweaponnopack, str weapon_Actor, str lang_str, [str only_for_classes]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`weapon_Actor`** | `string` | The actor or class name representing the weapon. |
| **`lang_str`** | `string` | The language string identifier for the weapon's display name. |
| **`only_for_classes`** | `string` (Optional) | Restricts the weapon to specific player classes (space-separated). **`0`** means everyone can use it. |

---

## AddWeapon
Defines the properties for a weapon's ammo type, to be **added inside a pack**.

### Syntax
```
addweapon, str lang_pack_str, str weapon_actor, str lang_wep_str, str cvar_recycle_price, [str only_for_classes]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`lang_pack_str`** | `string` | The language keyword of the pack to add the weapon into. |
| **`weapon_actor`** | `string` | The weapon actor to be used. |
| **`lang_wep_str`** | `string` | The language keyword for the weapon name and description. |
| **`cvar_recycle_price`** | `string` | The cvar to control the recycle price on the terminal. |
| **`only_for_classes`** | `string` (Optional) | Restricts the weapon to specific player classes (space-separated). **`0`** means everyone can use it. |

---

## AddWeaponUp
Defines the properties for a **Weapon Upgrade**, requiring the base weapon to be replaced with an upgraded version.

### Syntax
```
addweaponup, str base_weapon, int up_type_id, str upgrade_weapon, str cvar_upgrade_price_up, str cvar_recycle_price
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`base_weapon`** | `string` | The actor or class name representing the weapon to be upgraded. |
| **`up_type_id`** | `int` | The upgrade type identifier (usually **0** to **8**). |
| **`upgrade_weapon`** | `string` | The actor or class name of the upgraded weapon. |
| **`cvar_upgrade_price_up`** | `string` | The cvar to control the upgrade price on the terminal, in Upgrade Points. |
| **`cvar_recycle_price`** | `string` | The cvar to control the recycle price on the terminal. |

---

## AddAmmo
Defines the properties for a weapon's **ammo type**.

### Syntax
```
AddAmmo, str Ammo_Actor, int Base_Max, int personal_backpack_ammo, [int dispenser_give], [str supply_spawn], [int max_cap], [bool dont_expand]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`Ammo_Actor`** | `string` | The actor or class name representing the ammo type. |
| **`Base_Max`** | `int` | The base maximum amount of this ammo type a player can carry **without a backpack**. |
| **`personal_backpack_ammo`** | `int` | The maximum ammo capacity for this type when the player has a **backpack**. |
| **`dispenser_give`** | `int` (Optional) | The amount of ammo given by a dispenser or the ammo rune. |
| **`supply_spawn`** | `string` (Optional) | The actor to replace when spawning the ammo with the supplier. **`0`** = Same as ammo actor, **`-1`** = Not spawnable by supplier. |
| **`max_cap`** | `int` (Optional) | The absolute maximum cap for this ammo type, regardless of upgrades. |
| **`dont_expand`** | `bool` (Optional) | If **`true`**, prevents this ammo type from being expanded by upgrades or backpacks. |

---

## StarterItem
Defines the **starting item** for each player class.

### Syntax
```
StarterItem, str player_class, str inventory_item, [int amount]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`player_class`** | `string` | The player class this starting item is for. |
| **`inventory_item`** | `string` | The inventory item or actor name. |
| **`amount`** | `int` (Optional) | The quantity of the item. |

---

## StarterWeapon
Defines the **starting weapon** for each player class, you need this in order to equip it as soon as the map loads.

### Syntax
```
StarterWeapon, str player_class, str weapon_actor
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`player_class`** | `string` | The player class this starting item is for. |
| **`weapon_actor`** | `string` | The weapon actor to equip. |

---

## ClearAllWeapons
Clears all previously defined weapons from the game, ensuring a clean slate for new weapon definitions.

### Syntax
```
ClearAllWeapons
```

## ClearAllAmmo
Clears all previously defined ammo types from the game, allowing for fresh ammo definitions.

### Syntax
```
ClearAllAmmo
```

---

## ReplaceWeaponPack
Replaces an existing weapon pack definition.

### Syntax
```
ReplaceWeaponPack, str old_lang_pack_str, int category, str new_lang_str, str cvar_buy_price, int pressure_add, [str only_for_classes]
```

---

## ReplaceWeapon
Replaces an existing weapon definition.

### Syntax
```
ReplaceWeapon, str old_weapon_actor, str lang_pack_str, str new_weapon_actor, str lang_wep_str, str cvar_recycle_price
```

---

## ReplaceWeaponUp
Replaces an existing weapon upgrade definition.

### Syntax
```
ReplaceWeaponUp, str base_weapon, int up_type_id, str old_upgrade_weapon, str new_upgrade_weapon, str cvar_upgrade_price_up, str cvar_recycle_price
```

---

## Examples
```
AddWeaponPack, 1, "WEP_PACK_SHOTGUNS", "sfp_buy_shotgunpack", 3
AddWeapon, "WEP_PACK_SHOTGUNS", "SF_Shotgun", "WEP_SF_SHOTGUN", "sfp_recycle_sfshotgun"
AddWeaponUp, "SF_Shotgun", 0, "SF_ShotgunAuto", "sfp_up_shotgun_auto", "sfp_recycle_sfshotgun_auto"

AddAmmo, "Shell", 60, 120, 10, 0, 200, false

StarterItem, "DoomPlayer", "Inventory_Stimpack", 3
StarterWeapon, "DoomPlayer", "SF_Shotgun"

ReplaceWeaponPack, "WEP_PACK_SHOTGUNS", 2, "WEP_PACK_ADV_SHOTGUNS", "sfp_buy_advshotgunpack", 5
ReplaceWeapon, "SF_Shotgun", "WEP_PACK_SHOTGUNS", "SF_CombatShotgun", "WEP_SF_COMBATSHOTGUN", "sfp_recycle_combatshotgun"

ClearAllWeapons
ClearAllAmmo
ClearClasses
```

---

## ClearClasses
Clears all starter class item/weapon assignments.

### Syntax
```
ClearClasses
```