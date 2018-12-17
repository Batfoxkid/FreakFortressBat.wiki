The edit does apply new and different changes but mostly the same. A few edits for detail but nothing game breaking, but it is recommended that you do (advising you don't already have a cluster of different bosses).


## Triple Damage:
### You can ignore this if you have set ff2_triplewep to 1.
Weapons don't automatically triple in damage when their initial damage is below 160 if ff2_triplewep is 0, this mostly effects bats, knifes, and ranged weapons. This is a simple adjustment for melee weapons while ranged weapons may vary. However bosses with "triple" can set this option on or off, regardless of what the cvar is.

Fast solutions are adding a damage bonus onto the attributes (this is applied along FF2's +210% damage bonus). Recommend values are +10%, +25%, +50%, etc. However you feel the damage output should be.

Ranged weapons, including afterburn, bleed, etc., also needs adjustments. Damage bonus would be fastest solution but afterburn and bleed damage is unaffected by damage bonus attribute. To adjust these, attribute damage vs players affects these aswell as initial damage, afterburn damage bonus/penalty would be best when only adjusting afterburn and nothing else.

## Random Critical Hits:
### You can also ignore this if you choice to leave ff2_crits to 0.
This edit applies "No random critical hits" to any boss weapon that has attributes undefined. This was first added for Gamers Freak Fortress because of leaving ff2_crits on for bosses who intentionally random crit. This feature is overridden when the boss has defined attributes or weapons not by main FF2.

Setting the general crit rate is by attribute "No random critical hits" or the hidden one (which is recommended if your going to use any other value than 0). For example "28 ; 0.5" means 50% **less** than the normal crit rate already while "28 ; 1.5" means 50% **more** than the normal crit rate while "28 ; 0" or "15 ; 0" means it doesn't have random crits at all.

## Fall Damage:
### You can, again, ignore this if ff2_selfknockback is left 0.
This edit applies "Wearer never takes falling damage" to the boss's weapon, no matter if there is defined attributes already. This solves the issue with fall damage if ff2_selfknockback is on. Make sure to apply the attribute to atleast one weapon that'll stay with the boss.

## Strange Ranks, Qualities, and Levels:
### This is a cosmetic feature
You can apply a strange rank, a different weapon quality, and/or level. Strange rank is done by setting the strange kills on the weapon, leading to the weapon's name change.

To set the rank have "rank" in the boss's weapon, similar to "index" and "show", set the number in rank to a number 0 to 21 like the ranks [here](https://wiki.teamfortress.com/wiki/Strange#Ranks) with 21 being a random rank (which is default).

Level is self-explanatory and simple, have "level" between 0 and 101. If you know that Strange rank with override the level, your right, but if "rank" is left undefined and "level" is defined, strange rank will not occur leaving to whatever level you set it to.

Quality mostly changes the color of the weapon name as shown in the picture below. Have "quality" in the weapon and set the number corresponding to the picture below. Unusual is default as the edit does not change the default like most other due to the nature of new weapon rages having unusual quality the only option.

![](https://i.imgur.com/53erbdK.png)