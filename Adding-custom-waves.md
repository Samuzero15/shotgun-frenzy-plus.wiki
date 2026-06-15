# Adding Custom Waves

So, you want to make your own waves? Good!

**Note:** `<value>` is the value you want, without the `<>`.

Before doing this little mod, here are a few things to know.
1) The max. wave level is 20.
2) The max. monster sets are 50.
3) There are 4 spawn filters on monsters: Easy, Medium, Hard, and Boss. The Boss spawn filter will only spawn the first time the AIDir reaches the desired level.

With that out of the way, here you have the full recipe.

Important update:
- You no longer need a separate ACS registration step for custom wave sets.
- If your spawner actors exist and the set is defined in `SFMWAVES`, the monster wave set can be loaded from there.
- See also: [SFMWAVES: Custom Demon Waves](/Samuzero15/shotgun-frenzy-plus/wiki/SFMWAVES)

## I) Decorate

1) Make a Decorate lump in your wad.
2) Inside it, add this:

```c
/* the name of the actor is important, so do not get it wrong!
FPSpawn_<index letter of your set><difficulty 1st letter (E=Easy, M=Medium, H=Hard, B=Boss)><Wave number (1-20)>
and the dropitem command must call any of the FPSSpot_<monster> actors 
(referenced in fp_aidspawn_spot.dec under core>Actors>monsters>Spawners), 
the random chance and the weight numbers are optional. More info about RandomSpawner here:
https://zdoom.org/wiki/Classes:RandomSpawner

If you want to call a new monster that is not defined in fp_aidspawn_spot.dec
copy this into the header of your Decorate file (and make sure you define the new monster!)

Actor FPSSpot_<your_monster_actor_name>{states{Spawn: 
	TNT1 A 0 NoDelay A_SpawnItemEx("<your_monster_actor_name>",0,0,0,0,0,0,0,0,0,tid)  
stop}}

Remember, the only wave you must add is the wave 1, the rest of the waves are optional too.
If you don't define a wave, the script will use the last successful spawner.
And if you don't add the first wave, the spawner will go back to the default spawner.
*/
Actor FPSpawn_<index letter of your set>E1 : RandomSpawner { // this is a must.
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

Actor FPSpawn_<index letter of your set>E2 : RandomSpawner { // optional
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

// The rest of them...

Actor FPSpawn_<index letter of your set>E20 : RandomSpawner { // optional too, but this is the limit.
	dropitem "FPSSpot_StoneDemon"			,256
}

//////////////////////////////////
// (MEDI) Medium levels			//
//////////////////////////////////

Actor FPSpawn_<index letter of your set>M1 : RandomSpawner { // this is a must.
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

Actor FPSpawn_<index letter of your set>M2 : RandomSpawner { // optional
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

// The rest of them...

Actor FPSpawn_<index letter of your set>M20 : RandomSpawner {  // optional too, but this is the limit.
	dropitem "FPSSpot_StoneDemon"			,256
}

//////////////////////////////////
// (HARD) Hard levels			//
//////////////////////////////////

Actor FPSpawn_<index letter of your set>H1 : RandomSpawner { // this is a must.
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

Actor FPSpawn_<index letter of your set>H2 : RandomSpawner { // optional
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

// The rest of them...

Actor FPSpawn_<index letter of your set>H20 : RandomSpawner {  // optional too, but this is the limit.
	dropitem "FPSSpot_StoneDemon"			,256
}

// These monsters will appear once.
//////////////////////////////////
// (BOSS) Boss levels			//
//////////////////////////////////

Actor FPSpawn_<index letter of your set>B1 : RandomSpawner { // this is a must.
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

Actor FPSpawn_<index letter of your set>B2 : RandomSpawner { // optional
	dropitem "FPSRSpot_ZombieScientist", 	256, 5
}

// The rest of them...

Actor FPSpawn_<index letter of your set>B20 : RandomSpawner {  // optional too, but this is the limit.
	dropitem "FPSSpot_StoneDemon"			,256
}
```

## II) SFMWAVES

After defining the `FPSpawn_...` actors, add your set to the `SFMWAVES` lump.

Syntax:

```
<index>, <display_name>, <boss_start_level>
```

Example:

```
D, Default, 6
R, Rusher, 3
X, Experimental, 0
```

Notes:
- `<index>` must match the index letter used by your `FPSpawn_<Index><Difficulty><Level>` actors.
- `<display_name>` is the visible name of the set.
- `<boss_start_level>` decides when `B` spawners begin to be used.
- If you set `boss_start_level` to `0`, boss spawners are effectively disabled for that set.

DONE! Now you can add your own custom waves with ease!

## III) Picking a monster set.

1) In the game console, use `rcon pukename "SFPlus_ListEnemySets"` to see the registered waves.
2) Now "`rcon sfp_monsterset <number_of_the_desired_enemy_set>`" and then restart the map. (you can also go `rcon sfp_monsterset -1` for some random selections.)
3) Done! Now spawners will start obeying your waves!

