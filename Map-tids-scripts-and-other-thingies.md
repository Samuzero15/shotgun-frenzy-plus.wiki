# Map TIDs, Scripts and Other Thingies

Mapping TIDs and scripts for new maps.

For ACS architecture and module-level documentation, see [ACS: Important Systems](/Samuzero15/shotgun-frenzy-plus/wiki/ACS-important-systems).

### Scripts

These are the most common numeric scripts that matter when wiring map events, linedefs, terminals, and final-wave behavior.

| Script Number | Arg1 | Arg2 | Arg3 | Description | 
| ------------- | ---- | ---- | ---- | ----------- |
| 90 | - | - | - | Map-local guardian/final-wave script. Each map usually defines `script 90` to spawn or enable its own guardian-wave setup after the shared final-fight flow reaches that stage. |
| 106 | 1 | 1 | - | Restocks Health (If GenLab Building is researched, for SF) |
| 106 | 2 | 1 | - | Restocks Ammo  (If Armory Building is researched, for SF) |
| 106 | 4 | 1 | - | Restocks Health |
| 106 | 3 | 1 | - | Restocks Ammo |
| 130 | - | - | - | Boots Commander Terminal | 
| 140 | `tid1` | `tid2` | `amount` | Draws the airstrike target line between two marker TIDs using the requested number of spots. |
| 155 | 1 | - | - | Boots Ammo Terminal |
| 155 | 10 | - | - | Boots Health Terminal | 
| 155 | 20 | - | - | Boots Mech Terminal |  

### Shared Final-Wave and Ending Flow

These scripts are not usually called directly from linedefs, but they are important to understand because they drive the guardian wave and the map's final state.

| Script Number | Where | Purpose |
| ------------- | ----- | ------- |
| 107 OPEN | `f_FinalF.acs` | Runs the match timer and the pre-guardian countdown. When time runs out, it hands control to `script 108`. |
| 108 | `f_FinalF.acs` | Starts the guardian-wave state: shuts down sector loops, grants survival rewards, opens the final access doors, clears the regular combat phase, and then relies on the map's own `script 90` to spawn or enable the guardian encounter. |

### Script Notes

#### `script 90`
- This is the common map-side script for the guardian/final wave.
- The shared final-fight code reaches this point after `script 108` has prepared the map for the last phase.
- In practice, each map can implement `script 90` differently.
- A common pattern is: start a short pre-spawn event, stop that event after a delay, and then call the guardian checker/spawner logic.

#### `script 106`
- Defined in `f_StokP.acs`.
- Used by dispenser and restock interactions.
- `arg1` selects the restock type.
- The common mapper-visible values are:
	- `1`: health pad behavior with GenLab-aware handling
	- `2`: ammo pad behavior with Armory-aware handling
	- `3`: basic ammo restock
	- `4`: basic health restock

#### `script 130`
- Defined in `fc_Comm.acs`.
- Enters commander mode.
- It changes the player camera, freezes the player body, reserves the commander slot, and boots the commander SamuTerm page.
- Useful when a map contains a commander chair or commander-console interaction.

#### `script 140`
- Defined in `fc_AStr.acs`.
- Builds the visible airstrike marker line.
- `arg1`: starting marker TID.
- `arg2`: ending marker TID.
- `arg3`: number of marker spots to place.
- This is for target-line visualization, not sector entering/exiting.

#### `script 155`
- Defined in `f_PMen.acs`.
- Boots the player terminal into a category.
- Common categories visible to mappers include:
	- `1`: ammo terminal page
	- `10`: health terminal page
	- `20`: mech terminal page
- The script also checks technology unlocks before opening some pages.

#### Guardian wave and ending usage
- If a map needs a guardian/final-wave encounter, reserve and implement `script 90` in that map's ACS.
- The shared system handles the countdown in `107` and the transition in `108`.
- In other words: mappers usually implement `90`, while `107` and `108` are part of the global match flow and are normally left alone.
- The map-specific part is usually the guardian spawn/event logic inside `script 90`.
- Ending music and outcome tracks are configured separately through `SFMAPMUS`.

### Other Useful Map Scripts and Functions

These are not the main numeric linedef scripts above, but they are still useful to know when building or extending maps in this project.

#### `function void SFPlus_DefaultVars(void)`
- Defined per mode in `fp_cf.acs`, `fp_sf.acs`, and `fp_sd.acs`.
- This is the usual map bootstrap function for setting the match defaults of that mode.
- It configures values such as:
	- game type
	- start cash
	- door type and speed
	- game length
	- AI difficulty multiplier
	- adaptive spawning flags
	- whether commander support, nukes, ions, or terminal setup are enabled
- If you are making a proper project-style map, this is one of the first things your map ACS should call through its mode library.

#### `script 88 OPEN`
- Commonly used in map ACS files as the local startup script.
- Its usual job is simply to call `SFPlus_DefaultVars()` for the current map type.
- This is a good place for map-wide startup state before other local scripts begin running.

#### `script "SFPlus_ClearSector" (int sector)`
- Defined in `sfplus.acs`.
- Removes the sector monster TID bucket `110 + sector`.
- Useful when a map or custom event needs to forcibly clear a tracked sector-spawn group.
- This is a strong cleanup tool, so it is better suited for event logic than for routine combat flow.

#### `script "SFPlus_AirstrikeTarget" (int fun)`
- Defined in `fc_AStr.acs`.
- Handles the commander airstrike targeting helpers.
- Supported behaviors visible in the code include:
	- `0`: place a single target point
	- `1`: place the first line-target marker
	- `2`: place the second line-target marker and build the line
	- `-1`: clear all current targeting markers
	- `-2`: cycle the amount of strike waves
- Useful if a map extends or customizes commander airstrike interactions.

#### `script "SFPlus_BarrierScript" (int scriptpriceid, int l_Tag, int l_DoorOrFloor)`
- Defined in `f_PMen.acs`.
- Temporarily constructs a battlefield barricade by closing a door tag or raising a floor tag, then restores it after the configured duration expires.
- `l_DoorOrFloor = 0` means door logic.
- Any other value uses floor logic.
- Useful for timed defensive events or purchasable map barricades.

#### `script "SFPlus_PayScript" (int scriptpriceid, int execstring)`
- Defined in `f_PMen.acs`.
- Checks whether the player can pay for a scripted action and then executes the named script string if the player has enough credits.
- Useful for map-side paid actions that should reuse the project's price-table logic.

#### `script 405 (int l_BypassProperty)`
- Defined in `fp_sd.acs`.
- Survival Defender helper for healing the core after a short warning.
- It announces the event, waits 5 seconds, triggers the core-heal flow, and then restores health to the active core target.
- Relevant mainly to Survival Defender style maps.

#### `script "SFPlus_GuardianWaveChecker" (int surv)`
- Defined in `f_FinalF.acs`.
- Watches the guardian-wave cleanup phase, counts remaining guardian/final-wave monsters, and eventually hands off to the ending kill-and-end logic.
- Map `script 90` implementations often call or rely on this flow after spawning the final wave.

### Monster spawning TIDs

| TID Number | Name | CF | SF | SD |
| --- | ---------------- | --- | --- | --- |
| 110 | Base TID Spawn                         | ✅ | ✅ | ❌ |
| 111 | Sector 1 Monster                       | ✅ | ✅ | ❌ |
| 112 | Sector 2 Monster                       | ✅ | ✅ | ❌ |
| 113 | Sector 3 Monster                       | ✅ | ✅ | ❌ |
| 114 | Marine Base Monster                    | ✅ | ✅ | ✅ |
| 115 | Mon. Spawnspot (Easy level)            | ✅ | ✅ | ✅ |
| 116 | Mon. Spawnspot (Medium Level)          | ✅ | ✅ | ✅ |
| 117 | Mon. Spawnspot (Hard Level)            | ✅ | ✅ | ✅ |
| 118 | Guardian monster spawned               | ✅ | ✅ | ❌ |

### Adaptive Spawnspot TIDs

| TID Number | Name | CF | SF | SD |
| --- | ---------------- | --- | --- | --- |
| 201 | Sector 2 Mon. Spawnspot (Easy level)   | ✅ | ✅ | ✅ |
| 202 | Sector 2 Mon. Spawnspot (Medium level) | ✅ | ✅ | ✅ |
| 203 | Sector 2 Mon. Spawnspot (Hard Level)   | ✅ | ✅ | ✅ |
| 204 | Sector 3 Mon. Spawnspot (Easy level)   | ✅ | ✅ | ✅ |
| 205 | Sector 3 Mon. Spawnspot (Medium level) | ✅ | ✅ | ✅ |
| 206 | Sector 3 Mon. Spawnspot (Hard Level)   | ✅ | ✅ | ✅ |
| 207 | Base Mon. Spawnspot (Easy level)       | ✅ | ✅ | ✅ |
| 208 | Base Mon. Spawnspot (Medium level)     | ✅ | ✅ | ✅ |
| 209 | Base Mon. Spawnspot (Hard Level)       | ✅ | ✅ | ✅ |

### Sector Battery / Cores TIDs

| TID Number | Name | CF | SF | SD |
| --- | ------------------- | --- | -- | --- |
| 101 | Sector 1 Battery    | ✅ | ✅ | ❌ |
| 102 | Sector 2 Battery    | ✅ | ✅ | ❌ |
| 103 | Sector 3 Battery    | ✅ | ✅ | ❌ |
| 104 | Base Core           | ✅ | ✅ | ✅ |

### Teleport spots when entering and exiting sectors.

| TID Number | Name | CF | SF | SD |
| --- | ------------------------ | --- | -- | --- |
| 121 | Sector 1 Teleport Spot   | ✅ | ✅ | ❌ |
| 122 | Sector 2 Teleport Spot   | ✅ | ✅ | ❌ |
| 123 | Sector 3 Teleport Spot   | ✅ | ✅ | ❌ |

### Commander TIDs

| TID Number | Name | CF | SF | SD |
| --- | ------------------------ | --- | -- | --- |
| 130 | Commander Camera     | ❌ | ✅ | ❌ |
| 131 | Camera Min Y Limit   | ❌ | ✅ | ❌ |
| 132 | Camera Max Y Limit   | ❌ | ✅ | ❌ |
| 133 | Camera Min X Limit   | ❌ | ✅ | ❌ |
| 134 | Camera Max X Limit   | ❌ | ✅ | ❌ |
