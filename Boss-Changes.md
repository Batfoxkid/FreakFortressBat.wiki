# Boss Changes:
## Bosses are mostly the same just a few important and cosmetic notes about extra stuff:

### Random Critical Hits:
The edit automatically applies "No random critical hits" to boss weapons that don't have defined attributes. This means the ability to give some bosses the ability to random crit. However this won't apply if ff2_crits is 0, which is default because many public bosses not having crit disabled or any modifiers.

### Triple Damage:
The edit gets rid of the extra damage dealt to players when the initial damage was below 160. This means weapons like Bat or Knife is not tripled so damage may be a bit short. Public bosses probably already have settings to counter the triple damage already so you may have to edit their damage modifiers. Fastest solution is applying "2 ; 1.5" to the boss's weapon if they carry a bat, knife, etc.

### No Fall Damage:
The edit automatically applies "Wearer never takes falling damage." However this is not an important feature you need to worry about as the edit doesn't remove the bosses not taking damage from falling so using melee replacers, this is not an important attribute to add.

### Strange Rank:
The edit applies a random strange rank to the boss's weapon. This feature is in beta and may not 100% right. You can set the strange ran by "rank" in the boss's weapon. The different rank names are shown [here](https://wiki.teamfortress.com/wiki/Strange#Ranks). However non-attacking weapons aren't supported yet.

### Weapon Level/Quality
The edit allows being able to edit the weapon's quality and level, a very minor feature. "level" overrides the boss's strange rank if "rank" is left undefined. "quality" is very simple, the qualities are shown here:
![](https://i.imgur.com/53erbdK.png)

### Blocked Bosses
Official already blocks bosses with "blocked." This edit was blocks using "donator" and "admin." This is for boss selector plugins to be able to allow a choosing a boss but with the required admin flags/permissions.

### Sniper Damage
Instead of hard-coding the Sniper Rifle damage, I let it be adjustable through cvars. Which means being able to customize how much damage you want and other plugins, [such as this](https://github.com/bcserv/mapconfigs). This also applies for Huntsman damage as-well.

### Roll-the-Dice
This edit does leave out support for RTD, especially newer versions. It is recommended that you set your rtd plugin (if you have one) to only roll for RED team.

### Custom Weapons
Weapons are indeed still hard-coded but hopefully will update to have weapons done by config, similar to [Shadow93's edit](https://github.com/shadow93/FreakFortressBBG). A list of custom weapons will soon be listed here but on Steam [here](https://steamcommunity.com/groups/GamersFreakFortress/discussions/0/1742220359692769421/) is where you can get them currently.