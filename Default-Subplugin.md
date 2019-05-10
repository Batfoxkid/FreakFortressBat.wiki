```
Plugin:		ffbat_defaults
Name:		Unofficial Freak Fortress 2: New Defaults
Author:		Many many people
Description:	FF2: Combined subplugin of default abilties
Version:	0.3.2
```
***
# Rages
Usually activated by arg0 being 0 (rage) or -1 (lifeloss). Being a one-time affect not usually compatible with other ability slots.

## Christian Brutal Sniper Bow Rage
0. Ability slot
1. Weapon attributes
2. Maximum amount of ammo
3. Ammo per player alive
4. Maximum clip size
5. Weapon classname
6. Weapon index
7. Weapon level
8. Weapon quality
9. Set as active weapon
```sourcepawn
	"name"		"rage_cbs_bowrage"
	"arg0"		"0"							// Ability Slot		Slot Integers		0
	"arg1"		"2 ; 3.0 ; 6 ; 0.5 ; 37 ; 0.0 ; 214 ; 333 ; 280 ; 19"	// Weapon Attributes	Attribute Strings	2 ; 3.0 ; 6 ; 0.5 ; 37 ; 0.0 ; 214 ; 333 ; 280 ; 19
	"arg2"		"9"							// Max Ammo		Positive Integers	9
	"arg3"		"1.0"							// Ammo	Per Player	Positive Floats		1.0
	"arg4"		"1"							// Max Clip		Positive Integers	1
	"arg5"		"tf_weapon_compound_bow"				// Weapon Classname	Classname Strings	tf_weapon_compound_bow
	"arg6"		"1005"							// Weapon Index		Weapon Index Integers	1005
	"arg7"		"101"							// Weapon Level		Positive Integers	101
	"arg8"		"5"							// Weapon Quality	Weapon Quality Integers	5
	"arg9"		"0"							// Set Active Weapon	Bool Integers		1
	"plugin_name"	"ffbat_defaults"
```

## Clone Attack
0. Ability slot
1. Clones use a custom model
2. Clones use a weapon
3. Use a different playermodel than boss's model
4. Clone's class
5. How many clones per players alive (eg. `3.0 * 4 Alive = Up to 12 Clones`) 0.0 will spawn all dead players
6. Weapon classname
7. Weapon index
8. Weapon attributes
9. Weapon ammo
10. Weapon clip
11. Health formula (Same as boss formula, n uses players alive) Blank, uses Clone's class max health
12. Slay minions if the boss dies
```sourcepawn
	"name"		"rage_cloneattack"
	"arg0"		"0"			// Ability Slot		Slot Integers		0
	"arg1"		"1"			// Custom Model		Bool Integers		1
	"arg2"		"1"			// Weapon Mode		Bool Integers		1
	"arg3"		""			// Player Model		Full Filepath Strings	model
	"arg4"		""			// Player Class		Classtype Integers	class
	"arg5"		"0.0"			// Spawn Ratio		Positive Floats		0.0
	"arg6"		"tf_weapon_bottle"	// Weapon Classname	Classname Strings	tf_weapon_bottle
	"arg7"		"191"			// Weapon Index		Weapon Index Integers	191
	"arg8"		"68 ; -1 ; 214 ; 55"	// Weapon Attributes	Attribute Strings	68 ; -1 ; 214 ; 55
	"arg9"		""			// Weapon Ammo		Positive Integers	-1
	"arg10"		""			// Weapon Clip		Positive Integers	-1
	"arg11"		""			// Health Formula	Health Formula		
	"arg12"		"1"			// Boss Death Kills	Bool Integers		1
	"plugin_name"	"ffbat_defaults"
```

## Explosive Dance
0. Ability slot
1. Sound effect played when used (not a global sound)
```sourcepawn
	"name"		"rage_explosive_dance"
	"arg0"		"0"	// Ability Slot	Slot Integers		0
	"arg1"		""	// Sound Effect	Filepath Strings	
	"plugin_name"	"ffbat_defaults"
```

## Instant Teleport
0. Ability slot
1. Self-stun duration
2. Can to teleport to the same team
3. Stun flags
```sourcepawn
TF_STUNFLAG:
Slowdown	0x0001
Bonk Stuck	0x0002
Limit Movement	0x0004
Cheer Sound	0x0008
No Sound/Effect	0x0020
Thirdperson	0x0040
Ghost Effect	0x0080
Sound		0x0100
TF_STUNFLAGS:
Loser State	0x0061
Ghost Scare	0x00c0
Small Bonk	0x0041
Normal Bonk	0x0002
Big Bonk	0x000a
```
4. Slowdown effect (not applicable to all stuns)
5. Play stun sound effect to player (not applicable to all stuns)
6. Particle effect on boss
```sourcepawn
	"name"		"rage_instant_teleport"
	"arg0"		"0"		// Ability Slot		Slot Integers		0
	"arg1"		"2.0"		// Stun duration	Positive Float		2.0
	"arg2"		"0"		// Friendly teleport	Bool Integers		0
	"arg3"		"0x00c0"	// Stun Flags		Flags			TF_STUNFLAGS_GHOSTSCARE|TF_STUNFLAG_NOSOUNDOREFFECT
	"arg4"		"0.0"		// Slowdown		≤ 1.0 Floats		0.0
	"arg5"		"1"		// Sound to Player	Bool Integers		1
	"arg6"		""		// Particle Effect	Particle Strings	
	"plugin_name"	"ffbat_defaults"
```

## Matrix Attack
0. Ability slot
1. Duration of slow motion
2. How slow time should be (Do not set to zero)
3. Time between attacks
```sourcepawn
	"name"		"rage_matrix_attack"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"1.0"	// Duration	Positive Float	1.0
	"arg2"		"0.1"	// Timescale	Positive Float	0.1
	"arg3"		"0.2"	// Attack Delay	Positive Float	0.2
	"plugin_name"	"ffbat_defaults"
```

## New Weapon
0. Ability slot
1. Weapon classname
2. Weapon index
3. Weapon attributes
4. Weapon slot (To remove any weapons already there)
5. Weapon ammo
6. Set as active weapon
7. Weapon clip
```sourcepawn
	"name"		"rage_new_weapon"
	"arg0"		"0"	// Ability Slot		Slot Integers		0
	"arg1"		""	// Weapon Classname	Classname Strings	
	"arg2"		"0"	// Weapon Index		Weapon Index Integers	0
	"arg3"		""	// Weapon Attributes	Attribute Strings	
	"arg4"		"0"	// Weapon Slot		Weapon Slot Integers	0
	"arg5"		"0"	// Weapon Ammo		Positive Integers	0
	"arg6"		"0"	// Set Active Weapon	Bool Integers		0
	"arg7"		"0"	// Weapon Clip		Positive Integers	0
	"plugin_name"	"ffbat_defaults"
```

## Overlay
0. Ability slot
1. Filepath of overlay (Already includes `materials/`)
2. Duration of overlay
```sourcepawn
	"name"		"rage_overlay"
	"arg0"		"0"	// Ability Slot	Slot Integers			0
	"arg1"		""	// Overlay	Partial Filepath Strings	
	"arg2"		"6.0"	// Duration	Positive Float			6.0
	"plugin_name"	"ffbat_defaults"
```

## Stun
0. Ability slot
1. Initial duration of stun
2. Distance of stun
3. Stun flags
```sourcepawn
TF_STUNFLAG:
Slowdown	0x0001
Bonk Stuck	0x0002
Limit Movement	0x0004
Cheer Sound	0x0008
No Sound/Effect	0x0020
Thirdperson	0x0040
Ghost Effect	0x0080
Sound		0x0100
TF_STUNFLAGS:
Loser State	0x0061
Ghost Scare	0x00c0
Small Bonk	0x0041
Normal Bonk	0x0002
Big Bonk	0x000a
```
4. Slowdown effect (not applicable to all stuns)
5. Play stun sound effect to bosses (not applicable to all stuns)
6. Particle effect on victim
7. Allow stuns to work on Übercharges `0: None` `1: Quickfix` `2: Über` `3: Both`
8. Can players of the same team be stunned
9. Remove parachutes on victims
10. Delay before stunning (includes finding players in range)
11. Maximum duration of stun
12. Additional duration per player stunned (after 1st player)
13. Duration for stunning only one player
```sourcepawn
	"name"		"rage_stun"
	"arg0"		"0"		// Ability Slot		Slot Integers		0
	"arg1"		"5.0"		// Initial Duration	Positive Floats		5.0
	"arg2"		"-1.0"		// Distance		Positive Floats		ragedist
	"arg3"		"0x00c0"	// Stun Flags		Flags			TF_STUNFLAGS_GHOSTSCARE|TF_STUNFLAG_NOSOUNDOREFFECT
	"arg4"		"0.0"		// Slowdown		≤ 1.0 Floats		0.0
	"arg5"		"1"		// Sound to Boss	Bool Integers		1
	"arg6"		"yikes_fx"	// Particle Effect	Particle Strings	yikes_fx
	"arg7"		"0"		// Attack Übers		Flag Integers		0
	"arg8"		"-1"		// Friendly Fire	Bool Integers		mp_friendlyfire
	"arg9"		""		// Remove Parachute	Bool Integers		ff2_base_jumper_stun
	"arg10"		"0.0"		// Delay		Positive Floats		0.0
	"arg11"		"-1.0"		// Max Duration		Positive Floats		arg1
	"arg12"		"0.0"		// Add Duration		Any Floats		0.0
	"arg13"		"-1.0"		// Solo Rage Duration	Positive Floats		arg1
	"plugin_name"	"ffbat_defaults"
```

## Sentry Stun
0. Ability slot
1. Duration of stun
2. Distance of stun
3. Building Health Multiplier
4. Building Ammo Multiplier
5. Building Rocket Multiplier
6. Particle effect on building
7. Affected buildings
```c#
0 - NONE
1 - Sentry
2 - Dispenser
3 - Teleporter
4 - Sentry + Dispenser
5 - Sentry + Teleporter
6 - Dispenser + Teleporter
7 - ALL
```
8. Friendly Fire
```sourcepawn
	"name"		"rage_stunsg"
	"arg0"		"0"		// Ability Slot		Slot Integers		0
	"arg1"		"5.0"		// Duration		Positive Floats		5.0
	"arg2"		"-1.0"		// Distance		Positive Floats		ragedist
	"arg3"		"1.0"		// Building Health	Positive Floats		1.0
	"arg4"		"1.0"		// Building Ammo	Positive Floats		1.0
	"arg5"		"1.0"		// Building Rockets	Positive Floats 	1.0
	"arg6"		"yikes_fx"	// Particle Effect	Particle Strings	yikes_fx
	"arg7"		"1"		// Affected Buildings	Integer Flags		1
	"arg8"		"-1"		// Friendly Fire	Bool Integers		mp_friendlyfire
	"plugin_name"	"ffbat_defaults"
```

## Trade Spam
0. Ability slot
1. Overlay duration
```sourcepawn
	"name"		"rage_tradespam"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"5.0"	// Duration	Positive Float	5.0
	"plugin_name"	"ffbat_defaults"
```

## Über
0. Ability slot
1. Minimum duration of Übercharge
```sourcepawn
	"name"		"rage_uber"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"5.0"	// Duration	Positive Floats	5.0
	"plugin_name"	"ffbat_defaults"
```

# Specials
Usually activated by arg0 being a positive number or not using arg0 at all. Generally activated by an event or trigger

## Christian Brutal Sniper Multi-Melee
1. Weapon attributes
```sourcepawn
	"name"		"special_cbs_multimelee"
	"arg1"		"68 ; 2 ; 2 ; 3.1 ; 275 ; 1 ; 214 ; 34"	// Weapon Attributes	Attribute Strings	68 ; 2 ; 2 ; 3.1 ; 275 ; 1 ; 214 ; 34
	"plugin_name"	"ffbat_defaults"
```

## Demo Charge
0. Ability slot
1. Charge duration
2. Charge cooldown
3. Charge delay
4. RAGE cost
5. Minimum RAGE to use arg4
6. Maximum RAGE to use arg4
```sourcepawn
	"name"		"special_democharge"
	"arg0"		"3"	// Ability Slot	Slot Integers	0
	"arg1"		"0.25"	// Duration	Positive Floats	0.25
	"arg2"		"0.0"	// Cooldown	Positive Floats	0.0
	"arg3"		"0.0"	// Delay	Positive Floats	0.0
	"arg4"		"0.4"	// Cost		Positive Floats	0.4
	"arg5"		"10.0"	// Minimum Rage	Positive Floats	10.0
	"arg6"		"90.0"	// Maximum Rage	Positive Floats	90.0
	"buttonmode"	"2"
	"plugin_name"	"ffbat_defaults"
```

## Dissolve
```sourcepawn
	"name"		"special_dissolve"
	"plugin_name"	"ffbat_defaults"
```

## Drop Prop
1. Prop model
2. Prop lifetime duration, 0 is infinite
3. Remove the player's ragdoll
```sourcepawn
	"name"		"special_dropprop"
	"arg1"		""	// Prop Model		Full Filepath Strings	
	"arg2"		"0"	// Duration		Positive Float		0
	"arg3"		"0"	// Remove Ragdoll	Bool Integers		0
	"plugin_name"	"ffbat_defaults"
```

## Model Projectile Replace
1. Projectile [classname](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_Entities#Dynamically_spawned_entities "List of Team Fortress 2 Entities - Valve Developer Community")
2. Projectile model replacement
```sourcepawn
	"name"		"model_projectile_replace"
	"arg1"		""	// Projectile Classname		Classname Strings	
	"arg2"		""	// Projectile Model		Full Filepath Strings	
	"plugin_name"	"ffbat_defaults"
```

## No Animations
1. Enable model rotating
```sourcepawn
	"name"		"special_noanims"
	"arg1"		"0"	// Model Rotating	Bool Integers	0
	"plugin_name"	"ffbat_defaults"
```

## Spawn Many Objects On Death/Kill
1. Object [classname](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_Entities#Dynamically_spawned_entities "List of Team Fortress 2 Entities - Valve Developer Community")
2. Object model
3. Model skin
4. Amount of object
5. Distance above the victim to spawn
```sourcepawn
	"name"		"spawn_many_objects_on_death"
	"arg1"		""	// Object Classname	Classname Strings	
	"arg2"		""	// Object Model		Full Filepath Strings	
	"arg3"		"0"	// Model Skin		Positive Integers	0
	"arg4"		"14"	// Object Count		Positive Integers	14
	"arg5"		"30.0"	// Object Distance	Positive Float		30.0
	"plugin_name"	"ffbat_defaults"

	"name"		"spawn_many_objects_on_kill"
	"arg1"		""	// Object Classname	Classname Strings	
	"arg2"		""	// Object Model		Full Filepath Strings	
	"arg3"		"0"	// Model Skin		Positive Integers	0
	"arg4"		"14"	// Object Count		Positive Integers	14
	"arg5"		"30.0"	// Object Distance	Positive Float		30.0
	"plugin_name"	"ffbat_defaults"
```