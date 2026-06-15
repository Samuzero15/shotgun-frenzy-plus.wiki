# ACS: Important Source Code Systems

This page summarizes the most important ACS parts of Shotgun Frenzy Plus for modders and mappers.

## 1) ACS Entry Point

### Global `sfplus` Library
`sfplus.acs` imports/modularizes core systems:
- Startup and messages (`fp_hello.acs`)
- Terminals (`samuterm.acs`)
- Kills/spawns (`fp_mKill.acs`, `fp_mSpwn.acs`)
- Economy and save flow (`fp_credd.acs`, `fp_save.acs`)
- Music (`fp_music.acs`)
- HUDs (`fp_huds.acs`)
- Text labels (`textlbls.acs`)

It also exposes utility scripts such as `SFPlus_ClearSector`.

## 2) Global State and Game Database

### `f_IntDB.acs` (state core)
This is the most important file for shared runtime state.

Responsibilities:
- Global match variables:
  - Game state (`g_Status`, `g_GameStarted`, `g_GameOver`)
  - Guardian state (`g_GuardianState`)
  - AI and difficulty parameters
  - Player/commander economy
- CVAR read + clamp logic (`InitDB_ReadConsole`, `InitDB_Clamp`)
- Global initialization (`SFPlus_InitializeEverything` OPEN)
- System definition loading (`IntDB_LoadStuff`):
  - weapons, items, upgrades, runes, music

Important guardian states:
- 1: standby
- 2: prepared
- 3: attack
- 4: defeat

Gametype constants:
- `INTDB_GAMETYPE_COMBATFRENZY`: Combat Frenzy
- `INTDB_GAMETYPE_SHOTGUNFRENZY`: Shotgun Frenzy
- `INTDB_GAMETYPE_SURVIVALDEFENDER`: Survival Defender

## 3) Configuration by Map Type

Each mode defines defaults in map libraries:

### `fp_cf.acs`
- Configures Combat Frenzy
- Uses `f_SecMan.acs` + `f_AIDRL.acs` + `f_FinalF.acs`

### `fp_sf.acs`
- Configures Shotgun Frenzy
- Adds commander flow (`fc_Comm.acs`)

### `fp_sd.acs`
- Configures Survival Defender
- Uses `f_ScManS.acs` (survival-specific sector manager)
- Includes core-heal script (`script 405`)

Common pattern in maps (`cf01`, `sf01`, `sd01`):
- An `OPEN` script calls `SFPlus_DefaultVars()`
- The map then runs its own local logic (waves, doors, events)

## 4) Sector Control and Match Pacing

### `f_SecMan.acs` (CF/SF)
Controls:
- Per-sector and total monster counting
- Door open/close flow
- Active battery switching
- Sector recapture
- Sector teleport (`script 104`)
- Main sector progression loop (`SFPlus_SecManMainLoop` OPEN)

### `f_ScManS.acs` (SD)
Controls:
- Wave system
- Inter-wave timers
- Spawn progress (`g_SurvProgress`)
- Wave cleanup/closeout
- Wave rewards

## 5) Enemy AI and Wave Sets

### `fp_AISet.acs`
Defines and selects enemy wave sets.

Key points:
- Maximum sets: 50
- Maximum levels per set: 20
- Loaded from lump `SFMWAVES` via parser (`LumpRead_LoadFile`)
- Set availability is driven by the lines defined in `SFMWAVES`
- In-game listing:
  - `SFPlus_ListEnemySets`
  - `SFPlus_ListEnemySetsClientsided`

Spawner actor naming convention:
- `FPSpawn_<Index><Difficulty><Level>`
- Difficulty tags: `E`, `M`, `H`, `B`

### `f_AIDir.acs`
Dynamic difficulty director:
- Calculates score from:
  - kills
  - player count
  - current sector
  - commander credits
  - weapon/upgrade/rune trackers
  - recaptures
- Produces spawn level through `AIDir_CurrentLevel()`

## 6) Guardian Wave and Endgame Flow

### `f_FinalF.acs`
Coordinates the transition into guardian wave:
- `script 107 OPEN` handles:
  - main match timer
  - pre-guardian timer
- `script 108`:
  - shuts down sector/AI loops
  - clears remaining enemies
  - triggers map script 90 for boss/guardian spawn

## 7) Numeric Scripts Used by Mapping

These scripts are defined in ACS source and are commonly used from linedefs:

- `script 106` in `f_StokP.acs`
  - Restock logic (health/ammo/pads/dispenser variants)
- `script 130` in `fc_Comm.acs`
  - Enter commander mode
- `script 140` in `fc_AStr.acs`
  - Draw target line for airstrike
- `script 155` in `f_PMen.acs`
  - Boot terminal categories (redirects to SamuTerminal)

## 8) SamuTerminal (ACS UI Subsystem)

### `samuterm.acs`
This is the core of the modern terminal system.

Includes:
- Variables/layout/components/pages/input/update/display modules
- Main script `SamuTerminal`
- Client loops:
  - `SamuTerminal_Loop`
  - `SamuTerm_UpdateLoop`
  - `SamuTerm_DisplayLoop`
- UI variable sync:
  - `SamuTerm_VariableSync` ENTER

Summary:
- The current terminal is not a single screen script; it is a modular ACS mini-framework.

See also: [SamuTerm Framework](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Framework)

## 9) Recommended Extension Points

If you want to extend ACS without breaking base flow:
- Register new wave sets through `SFMWAVES` and matching `FPSpawn_...` actors
- Adjust mode defaults in each `fp_*.acs` `SFPlus_DefaultVars`
- Add map-local scripts in each `mapname.acs` without touching `f_IntDB` unless truly needed
- Reuse existing scripts 106/130/155 for mapping compatibility
