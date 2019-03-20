```
Plugin:		ff2_1st_set_abilities
Name:		Freak Fortress 2: Abilities of 1st set
Author:		RainBolt Dash
Description:	FF2: Abilities used by Seeldier, Seeman, Demopan, CBS, and Ninja Spy
Version:	1.11.0
```
***
# Rages

## CBS Bow Rage
0. Ability slot
1. Weapon attributes
```
	"name"		"rage_cbs_bowrage"
	"arg0"		"0"				// Ability Slot		Slot Integers		0
	"arg1"		"6 ; 0.5 ; 37 ; 0.0 ; 280 ; 19"	// Weapon Attributes	Attribute Strings	6 ; 0.5 ; 37 ; 0.0 ; 280 ; 19
	"plugin_name"	"ff2_1st_set_abilities"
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
```
	"name"		"rage_cloneattack"
	"arg0"		"0"			// Ability Slot		Slot Integers		0
	"arg1"		"1"			// Custom Model		Bool Integers		1
	"arg2"		"1"			// Weapon Mode		Bool Integers		1
	"arg3"		""			// Player Model		Filepath Strings	model
	"arg4"		""			// Player Class		Classtype Integers	class
	"arg5"		"0.0"			// Spawn Ratio		Positive Floats		0.0
	"arg6"		"tf_weapon_bottle"	// Weapon Classname	Classname Strings	tf_weapon_bottle
	"arg7"		"191"			// Weapon Index		Weapon Index Integers	191
	"arg8"		"68 ; -1"		// Weapon Attributes	Attribute Strings	68 ; -1
	"arg9"		""			// Weapon Ammo		Positive Integers	-1
	"arg10"		""			// Weapon Clip		Positive Integers	-1
	"arg11"		""			// Health Formula	Health Formula		
	"plugin_name"	"ff2_1st_set_abilities"
```

## Explosive Dance
0. Ability slot
1. Sound effect played when used
```
	"name"		"rage_explosive_dance"
	"arg0"		"0"	// Ability Slot	Slot Integers		0
	"arg1"		""	// Sound Effect	Filepath Strings	
	"plugin_name"	"ff2_1st_set_abilities"
```

## Matrix Attack
0. Ability slot
1. Duration of slow motion
2. How slow time should be (Do not set to zero)
3. Time between attacks
```
	"name"		"rage_matrix_attack"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"1.0"	// Duration	Positive Float	1.0
	"arg2"		"0.1"	// Timescale	Positive Float	0.1
	"arg3"		"0.2"	// Attack Delay	Positive Float	0.2
	"plugin_name"	"ff2_1st_set_abilities"
```

## Trade Spam
0. Ability slot
1. Overlay duration
```
	"name"		"rage_tradespam"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"5.0"	// Duration	Positive Float	5.0
	"plugin_name"	"ff2_1st_set_abilities"
```

# Specials

## Demo Charge
0. Ability slot (Needs to be 3)
```
	"name"		"special_democharge"
	"arg0"		"3"	// Ability Slot	Slot Integers		0
	"buttonmode"	"2"
	"plugin_name"	"ff2_1st_set_abilities"
```

## CBS Multi-Melee
0. Ability slot
1. Weapon attributes
```
	"name"		"special_cbs_multimelee"
	"arg0"		"4"				// Ability Slot		Slot Integers		4	
	"arg1"		"68 ; 2 ; 2 ; 3.1 ; 275 ; 1"	// Weapon Attributes	Attribute Strings	68 ; 2 ; 2 ; 3.1 ; 275 ; 1
	"plugin_name"	"ff2_1st_set_abilities"
```