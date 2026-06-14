# SFMAPMUS: Map Music and Endings

SFMAPMUS is a custom lump that defines the music used in certain moments of the game, including changing the music for .

## Quick Links
- [Parsing Notes](#parsing-notes)
- [DefaultMusic](#defaultmusic)
- [AddMapMusic](#addmapmusic)
- [Supported Argument Styles](#supported-argument-styles)

## Parsing Notes
- Command names are case-insensitive.
- The shared lump parser supports `//` and `/* ... */` comments.

- String values may be quoted.
- Arguments are comma-separated.

## DefaultMusic
Defines the default soundtrack values used when a map does not override a specific field.

### Syntax
```
DefaultMusic, [str main], [str old], [str boss], [str endevent], [str endvictory], [str enddemoncore], [str enddefeat], [str enddefault]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`main`** | `string` (Optional) | Main soundtrack used in normal gameplay for modern soundtrack mode. Default: `*`. |
| **`old`** | `string` (Optional) | Track used in old soundtrack mode. Default: `*`. |
| **`boss`** | `string` (Optional) | Track used during guardian/boss states in modern soundtrack mode. Default: `NONELIVE`. |
| **`endevent`** | `string` (Optional) | Ending track used for event/nuked ending. Default: `D_END1`. |
| **`endvictory`** | `string` (Optional) | Ending track used for standard victory ending. Default: `D_END2`. |
| **`enddemoncore`** | `string` (Optional) | Ending track used when demon core is destroyed. Default: `D_END3`. |
| **`enddefeat`** | `string` (Optional) | Ending track used for defeat ending. Default: `D_END4`. |
| **`enddefault`** | `string` (Optional) | Fallback ending track if no ending case matches. Default: `D_IN`. |

---

## AddMapMusic
Defines soundtrack values for a specific map.

### Syntax
```
AddMapMusic, str map, [str main], [str old], [str boss], [str endevent], [str endvictory], [str enddemoncore], [str enddefeat], [str enddefault]
```

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| **`map`** | `string` | Map name/lump name to configure (for example: `CF01`, `SF05`). This argument is required. |
| **`main`** | `string` (Optional) | Main soundtrack for this map in modern soundtrack mode. |
| **`old`** | `string` (Optional) | Track for this map in old soundtrack mode. |
| **`boss`** | `string` (Optional) | Boss/guardian track for this map in modern soundtrack mode. |
| **`endevent`** | `string` (Optional) | Event/nuked ending track for this map. |
| **`endvictory`** | `string` (Optional) | Standard victory ending track for this map. |
| **`enddemoncore`** | `string` (Optional) | Demon core ending track for this map. |
| **`enddefeat`** | `string` (Optional) | Defeat ending track for this map. |
| **`enddefault`** | `string` (Optional) | Fallback ending track for this map. |

---

## Supported Argument Styles
`SFMAPMUS` supports mixed argument styles:

1. Positional arguments.
2. Positional with gaps (empty slots).
3. Named arguments (`key=value`).
4. Mixed positional + named in the same command.

When both positional and named are present for the same field, named value takes priority.

---

## Examples
```
DefaultMusic, "*", "*", "NONELIVE", "D_END1", "D_END2", "D_END3", "D_END4", "D_IN"

AddMapMusic, "CF01", "D_MAIN", "D_OLD", "D_BOSS"
AddMapMusic, "CF02", , "D_OLD_ONLY"
AddMapMusic, "CF03", old="D_OLD", boss="D_BOSS"
AddMapMusic, "CF04", "D_MAIN", boss="D_BOSS", endvictory="D_END2X"
```