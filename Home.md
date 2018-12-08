# Boss Changes:
## Bosses are mostly the same just a few important and cosmetic notes about extra stuff:

### Triple Damage:
The edit gets rid of the extra damage dealt to players when the initial damage is below 160. This means weapons like the Bat or Knife is not tripled so damage may be a bit short. Public bosses probably already have settings to counter the triple damage, so you may have to edit their damage modifiers. Fastest solution is applying "2 ; 1.5" to the boss's weapon if they carry a Bat, Knife, etc.

### Random Critical Hits:
The edit automatically applies "No random critical hits" to boss weapons that don't have defined attributes. This means the ability to give some bosses the ability to random crit. However this won't apply if ff2_crits is 0, which is default because many public bosses not having crit disabled or any modifiers.

### No Fall Damage:
The edit automatically applies "Wearer never takes falling damage." However this is not an important feature you need to worry about as the edit doesn't allow bosses taking fall damage so when using melee replacing abilities, this is not an important attribute to add.

### Strange Rank:
The edit applies a random strange rank to the boss's weapon. This feature is in beta and may not work 100% right. You can set the strange rank by "rank" in the boss's weapon. The different rank names are shown [here](https://wiki.teamfortress.com/wiki/Strange#Ranks). However non-damaging weapons aren't supported yet.

### Weapon Level/Quality
The edit allows being able to modify the boss's weapon quality and level, a very minor feature. "level" overrides the boss's strange rank if "rank" is left undefined. "quality" is also simple, the qualities are shown in TF2's files.

### Blocked Bosses
Official FF2 already blocks bosses with "blocked." This edit also blocks bosses using "donator" and "admin." This is for boss selector plugins to be able to allow choosing a boss but with the required admin flags/permissions.

# Core Changes:
## Main code is also the same but a few edits and issues:

### Data Filepath
This edit moves files such as characters.cfg, doors.cfg, and maps.cfg from configs/freak_fortress_2/ to data/freak_fortress_2/. **This is required for the edit to work!**

### Sniper Damage
Instead of hard-coding the Sniper Rifle damage, I let it be adjustable through cvars. Which means being able to customize how much damage you want and other plugins, [such as this](https://github.com/bcserv/mapconfigs). This also applies for Huntsman damage as-well but a serperate cvar.

### Game Description
The edit also lacks support for swapping in/out of Freak Fortress in the Game Title with [SteamTools](https://builds.limetech.org/?p=steamtools) as it may always show "Freak Fortress..."

### Roll-the-Dice
This edit does leave out support for RTD, especially newer versions. It is recommended that you set your rtd plugin (if you have one) to only allow rolling for RED team. However you can enable this (for [this version](https://forums.alliedmods.net/showthread.php?p=666222) only) by removing the comments on various areas (Will make a serperate sp file soon for it)

### Custom Weapons
Weapons are indeed still hard-coded but also done by config too, similar to [Shadow93's edit](https://github.com/shadow93/FreakFortressBBG) but the option to use hard-coded weapons along-side config weapons. A list of hard-coded custom weapons will soon be listed here, but on this [Steam group](https://steamcommunity.com/groups/GamersFreakFortress/discussions/0/1742220359692769421/) is where you can get them currently.

### Killstreak
This edit gives players a killstreak based on damage done which is also a feature from Shadow93's edit and a superior to [this plugin](https://forums.alliedmods.net/showthread.php?t=263264).

### Updater
This edit does not have support for automatic updating due to me not setting up a webserver.