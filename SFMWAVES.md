# SFMWAVES: Custom Demon Waves

SFMWAVES is a custom lump used to define new monster wave sets that can be selected through the game settings.

Defining a set here is enough for the project to load that monster wave definition, as long as the matching `FPSpawn_...` actors also exist.


## Index
- [Parsing Notes](#parsing-notes)
- [Line Format](#line-format)
- [Rules and Limits](#rules-and-limits)
- [Spawner Naming Contract](#spawner-naming-contract)
- [Examples](#examples)

## Parsing Notes
- Command names are case-insensitive where command tokens are used.
- The shared lump parser supports `//` and `/* ... */` comments.
- String values may be quoted.
- Arguments are comma-separated.

---

## Line Format

### Syntax
```
<index>, <display_name>, <boss_start_level>
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`index`** | `string` | Short set key used in spawner actor naming. Example: `D`, `R`, `X`. |
| **`display_name`** | `string` | Human-readable set name shown in listing output. |
| **`boss_start_level`** | `int` | First level where `B` (boss) spawners are used. Clamped to `0..20`. |

---

## Rules and Limits
- Exactly **3 arguments** are required per line.
- Maximum registered sets: **50**.
- If `boss_start_level` is `0`, ACS internally stores it as `-1` (boss levels effectively disabled).
- Script-level wave range is **1..20**.
- Once the line is present in `SFMWAVES`, the set is available when the game starts.

---

## Spawner Naming Contract

You must define these random spawners in a Decorate file. This format is used because it gives you more freedom when building different monster combinations for the waves.

`index` must match your actor naming convention:

```
Actor FPSpawn_<Index><Difficulty><Level> : RandomSpawner {}
```

Where:
- `<Difficulty>` is one of: `E`, `M`, `H`, `B`
- `<Level>` is `1..20`

Example with index `D`:
- `FPSpawn_DE1`
- `FPSpawn_DM10`
- `FPSpawn_DH20`
- `FPSpawn_DB6`

If those actors are missing, that set will not spawn as expected.

---

## Examples

### Minimal Example
```
D, Default, 6
R, Rusher, 3
S, Survival, 1
Z, Zombies, 20
```

### Disabling Boss Tier for a Set
```
X, NoBossChallenge, 0
```

### Quoted Names
Quotes are valid for string fields:

```
A, "Classic Arena", 5
B, "Heavy Demons", 8
```
