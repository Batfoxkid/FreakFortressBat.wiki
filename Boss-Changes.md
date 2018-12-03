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