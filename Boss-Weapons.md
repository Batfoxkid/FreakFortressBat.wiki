The edit does apply new and different changes but mostly the same. A few edits for detail but nothing game breaking, but it is recommended that you do (advising you don't already have a cluster of different bosses).

## Triple Damage:
Weapons automatically triple in damage when their initial damage is below 160 in public FF2, this mostly effects bats, knifes, and ranged weapons. There are settings to adjust this however globally by ff2_triplewep cvar, per-boss by `"triple"` setting, or per-weapon by damage modifiers.

The tripling damage effects afterburn, bleed, and many forms of damage done by the boss. Normal damage modifiers don't effects these however but `Damage vs players` and `Afterburn damage bonus` do. If you are planning to make a public boss, it is recommended that you have `"triple" "1"` on and adjust using damage modifiers, if not, tell about requiring this fork for removing the extra damage bonus or put `"version" "99"` to force the boss only used in this fork.

## Random Critical Hits:
This edit allows some bosses to random crit with `"crits"` setting. ff2_crits determines the default bool. This is useful to apply certain bosses or weapons the ability to random crit. This is also recommended to turn on for knifes, as having crits off won't apply backstab critical damage. You can adjust how often a critical hit is pulled by attribute.

Setting the crit chance is by attribute "No random critical hits" or the hidden one (which is recommended if your going to use any other value than 0). For example "28 ; 0.5" means 50% **less** than the normal crit rate already while "28 ; 1.5" means 50% **more** than the normal crit rate while "28 ; 0" or "15 ; 0" means it doesn't have random crits at all.

## Fall Damage:
This edit applies "Wearer never takes falling damage" to the boss's weapons, no matter if there is defined attributes already. This solves an issue with fall damage if ff2_selfknockback or `"knockback"` is on. However due to recent updates, this may be fixed but it's still recommend to maintain at-least one `"Wearer never takes falling damage"` attribute on a boss weapon.

## Strange Ranks, Qualities, and Levels:
You can apply a strange rank, a different weapon quality, and/or level. Strange rank is done by setting the strange kills on the weapon, leading to the weapon's name change.

To set the rank have `"rank"` in the boss's weapon, similar to `"index"` and `"show"`, set the number in rank to a number 0 to 21 like the ranks [here](https://wiki.teamfortress.com/wiki/Strange#Ranks "Strange-Ranks") with 21 being a random rank (which is default).

Level is self-explanatory and simple, have `"level"` between 0 and 101. If you know that Strange rank with override the level, your right, but if `"rank"` is left undefined and `"level"` is defined, strange rank will not occur leaving to whatever level you set it to.

Quality mostly changes the color of the weapon name as shown in the picture below. Have `"quality"` in the weapon and set the number corresponding to the picture below. Unusual is default as the edit does not change the default like most other due to the nature of new weapon rages having unusual quality the only option.

![](https://i.imgur.com/53erbdK.png "Team Fortress 2 Weapon Qualities")
## Colors, Alpha, and Model:
This edit allows weapons to be colored, have a transparency, and a world model for each world view. `"red"`, `"blue"`, `"green"`, `"alpha"` sets them on a 0-255 format. `"worldmodel"`, `"pyrovision"`, `"halloweenvision"`, and `"romevision"` sets the model (use models/... in the filepath). **Note that if one is missing, it won't default to** `"worldmodel"` **and it does not precache itself! Use** `"mod_precache"`

## Override:
This edit allows weapons to not use the default attributes given, like the `+210% damage bonus` and such. `"override"` being on does remove the strange rank unless `"rank"` is defined. This is useful to make nicer looking attributes on weapons, rather than having the damage bonus and damage penalty at the same time.