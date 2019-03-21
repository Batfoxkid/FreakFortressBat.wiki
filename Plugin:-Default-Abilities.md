```php
Plugin:		default_abilities
Name:		Freak Fortress 2: Default Abilities
Author:		RainBolt Dash
Description:	FF2: Common abilities used by all bosses
Version:	1.11.0
```
***
# Charges

## Brave Jump
0. Ability slot (Needs to be 1)
```sourcepawn
	"name"		"charge_bravejump"
	"arg0"		"1"	// Ability Slot		Slot Integers	0
	"arg1"		"1.5"	// Charge Time		Positive Floats	1.5
	"arg2"		"5.0"	// Cooldown		Positive Floats	5.0
	"arg3"		"1.0"	// Multiplier		Positive Floats	1.0
	"arg4"		""	// Vertical Jump	Bool Integers	ff2_old_jump
	"plugin_name"	"default_abilities"
```

## Teleport
0. Ability slot (Needs to be 1)
```sourcepawn
	"name"		"charge_teleport"
	"arg0"		"1"	// Ability Slot		Slot Integers		0
	"arg1"		"4.0"	// Charge Time		Positive Floats		1.5
	"arg2"		"45.0"	// Cooldown		Positive Floats		5.0
	"arg3"		""	// Particle Effect	Particle Strings	
	"plugin_name"	"default_abilities"
```

## Weightdown
0. Ability slot (Needs to be 3)
```sourcepawn
	"name"		"charge_weightdown"
	"arg0"		"3"	// Ability Slot	Slot Integers	0
	"plugin_name"	"default_abilities"
```

# Rages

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
	"plugin_name"	"default_abilities"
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
	"plugin_name"	"default_abilities"
```

## Über
0. Ability slot
1. Minimum duration of Übercharge
```sourcepawn
	"name"		"rage_uber"
	"arg0"		"0"	// Ability Slot	Slot Integers	0
	"arg1"		"5.0"	// Duration	Positive Floats	5.0
	"plugin_name"	"default_abilities"
```
