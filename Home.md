# Boss Changes:

### Triple Damage:
Adds the option to get rid of the extra damage dealt to players when the initial damage is below 160. This means weapons like the Bat or Knife is not tripled so damage may be a bit short. Public bosses probably already have settings to counter the triple damage, so you may to add `"triple" "1"` to their boss settings. However you can choose leave ff2_triplewep on if you want to keep it.

### Random Critical Hits:
Adds a `"crits"` setting for bosses if they can random crit. This allows the ability to give some bosses random crits. ff2_crits control what's the default setting if bosses don't have a defined `"crits"` setting.

### Self-Knockback:
Adds the option to allow bosses to take knockback from their own weapons like the Rocket Launcher. To enable, set ff2_selfknockback to 1 or `"knockback" "1"` on a boss. The boss can not hurt itself through this, however it can kill himself if the damage is higher than it's current health.

### Strange Rank:
The edit applies a random strange rank to the boss's weapon. This feature is may not work 100% right and always give Hale's Own rank. You can set the strange rank by `"rank"` in the boss's weapon. The different rank names are shown [here](https://wiki.teamfortress.com/wiki/Strange#Ranks "Strange"). However non-damaging weapons aren't supported yet.

### Weapon Level/Quality:
Allows being able to modify the boss's weapon quality and level, a very minor feature. `"level"` overrides the boss's strange rank if `"rank"` is left undefined. `"quality"` is also simple, the qualities are shown in TF2's files.

### Blocked Bosses:
Official FF2 already blocks bosses with `"blocked"`. This edit also blocks bosses using `"donator"`, `"admin"`, and `"owner"`. This is for boss selector plugins to be able to allow choosing a boss but with the required admin flags/permissions.

### Increased Number of Abilities:
Maximum number of abilities is increased from 14 to 62. Just note that more boss abilities can slightly increase the lag on the server. (Limit can be changed in-code.)

### Fork-Only Bosses:
Allows bosses when their `"version"` is set to 99. This is used for bosses who only operate correctly under this fork. Official FF2 versions will block bosses with this, so only use it for bosses who are dependent on what the fork has. You can also specify a specific fork version through `"fversion"`, `"fversion_minor"`, and `"fversion_stable"`.

### No First-Round Bosses:
Allows blocking bosses from being played during the first round of FF2. This helps when some bosses may have bugs when their played in the first round. `"nofirst"` blocks bosses from being selected by random or the boss selection menu during arena rounds.

### Ragedamage Options:
Adds two settings to `"ragedamage"`, infinite rage by having `"ragedamage "0"` and disabled rage and HUD by having `"ragedamage "-1"`

### Boss Speed Options:
Adds two more settings to `"maxspeed"`, frozen in place by having `"maxspeed "0"` and not having FF2 manage the speed by `"maxspeed" "-1"`

### Rage Minimum, Maximum, and Mode:
Allows bosses to have a different way of using their rage by adjusting the minimum amount required to rage, maximum amount of rage to have, and how the rage is used.

### Control Point and Countdown Timer Settings:
Allows bosses to adjust the control point and countdown timer settings, similar to cvars. (Of course this will not be companion compatible due to the nature of this.) `"pointtype"`, `"pointdelay"`, `"pointalive"`, `"pointtime"`, `"countdownhealth"`, `"countdownalive"`, `"countdowntime"`, `"countdownovertime"` respectively.

### Cosmetic Boss Weapon Options:
Adds many settings for boss weapons, including the color, alpha, and world model. `"red"`, `"blue"`, `"green"`, `"alpha"`, `"worldmodel".

### Override Base Attributes:
Includes an option to `"override"` the base attributes that FF2 gives, such as the damage bonus and capture rate. `"override"` will also remove the strange rank unless `"rank"` is defined. 

### Cosmetics:
Adds the option to keep the cosmetic loadout of the player's last played class with `"cosmetic"`. Also an option to give a cosmetic to a boss (requires [equipwearable.txt](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/gamedata/equipwearable.txt "FreakFortressBat/equipwearable.txt at master • Batfoxkid/FreakFortressBat")) with the same options as giving weapons.

### Map Exclude:
Adds the option to disallow specific bosses on certain maps, they will be disabled to play.

### Specific Goomba & Capping:
Adds the option to disallow/allow certain types of players (eg. Bosses, Players, Companions/Minions) from using Goomba or capturing the control point.

### Music Change Events:
Allows any sound played by the boss to change the current theme instead, this also includes the song name and artist.

# Core Changes:

### Data Filepath:
This edit moves files such as characters.cfg, doors.cfg, and maps.cfg from configs/freak_fortress_2/ to data/freak_fortress_2/. **This is required for the edit to work!**

### Sniper Damage:
Instead of hard-coding the Sniper Rifle damage, I let it be adjustable through ConVars. Which means being able to customize how much damage you want and other plugins, [such as this](https://github.com/bcserv/mapconfigs "bcserv/mapconfigs: Sourcemod plugin that allows you to have per map config files. Support for map prefix configs (example: dm_.cfg)"). This also applies for Huntsman damage as-well but a separate ConVar.

### Developer and Debug, Commands and Outputs:
Adds admin commands for loading/reload charsets (boss packs), custom weapons, certain sub-plugins, and FF2 itself (not recommended), all without changing the map. Also includes rage testing commands such has infinite rage or setting the charge. This edit also adds debug ConVars for checking specific events that FF2 does.

### Custom Weapons:
Weapons are indeed still hard-coded but also done by config too, similar to [SHADoW's edit](https://github.com/shadow93/FreakFortressBBG "shadow93/FreakFortressBBG: Fork formally used by Big Bang Gamers prior to its closing in November 2016.") but the option to use hard-coded weapons along-side config weapons.

### Killstreak:
Gives players a killstreak based on damage done which is also a feature from SHADoW's edit and a superior to [this plugin](https://forums.alliedmods.net/showthread.php?t=263264 "[BOTH] Streaker (Increase killstreak count)").

### Increased Number of Bosses:
The maximum number of bosses in a character set increased from 64 to 128. (This can be changed in-code.)

### Ullapool Caber:
Changes to how the Ullapool Caber works, instead of multiple denotations, one single high-damage explosion is done (similar to Market Gardener or Backstab). Multiple denotations can still be re-enabled and automatically nerfs the damage.

### Wall Climb:
This edit does put the [wall climb plugin](https://forums.alliedmods.net/showthread.php?p=2281610 "[TF2] Player Climb (v1.5, 6-6-2015)") into it's code. However it can be adjusted, via ConVars, or disabled entirely.

### Boss Preferences Menu:
Adds built-in boss selection and toggle menu, along with a companion toggle aswell. The GUI is similar to those of [Eggman's Boss Selector](https://forums.alliedmods.net/showthread.php?t=197273 "[FF2] [Plugin] Boss Selection"), [jasonfrog's Boss Toggler](https://forums.alliedmods.net/showthread.php?t=210797 "[FF2] [Plugin] Boss Toggle v1.0.1 (2013/04/13)"), and [SHADoW NiNE TR3S's Boss Preferences](https://forums.alliedmods.net/showthread.php?t=273191 "[FF2] [Plugin] Boss Preferences"). There are many options and cvars designed for this menu including keeping a boss selection until disconnect, seeing boss description before confirming selection, etc.

### Reworked Music System:
Reworks the Music system allowing the song name and artist to be shown in chat or in the menu. The menu also includes options to skip, toggle, and view list of songs. This can be disabled by ff2_advanced_music ConVar and/or ff2_song_name.

### Improved Voice System:
Adds more voicelines to be disabled if ff2_voice is toggled off for the player. This also removes the menu and toggle on or off instead if ff2_advanced_music ConVar is enabled.

### Custom HUD:
Adds the ability to change center text HUDs into game_text_tf entities has HUD replacements, ff2_text_game ConVar controls this. ff2_text_msg controls what's normally hint texts into annotations or game_text_tf entities as well. ff2_text_name determines to show the player's or boss's name in messages and `"icon"` boss setting determines to show a custom icon instead of default killstreak icon.

### Shield Block Settings:
Allowed to choose the method of how Razorbacks and Demo-shields react when being hit. ff2_shield_type determines this.
```sourcepawn
0 - Does nothing.
1 - Destroys the shield and take no damage from the boss.
2 - Destroys the shield and take no damage from the boss or minions if the player could not survive it normally.
3 - Gives resistances on ranged attacks with a HP gauge before breaking, melee hits from the boss or minions destroys this outright, gives no damage, and one second speed boost.
4 - Gives resistances on all attacks with a HP gauge before breaking, will break outright if the player can't survive a hit normally, gives no damage on it breaking destroyed.
```
ff2_shield_health and ff2_shield_resistance determine the max health and resistance if setting is 3 or 4.

### OVERTIME!:
Adds the option to extend the round into OVERTIME! when the countdown timer ends and a player or the boss is currently capturing the control point.

### Rock, Paper, Scissors:
Adds options for be able to bet queue points against teammates and minions, be able to slay the boss after a certain amount of loses, and to divide the boss's health by a certain amount.

### StatTrak:
Adds in the StatTrak which records player's boss wins, loses, kills, deaths, and boss slains and MVPs. There is also various ConVars to prevent farming or cheating the system to give out good statistics. Also includes options to make player's stats private or only visible by an admin.

### Healing HUD:
Adds the option to show healing done towards teammates (excluding overheal) in the same place of player's damage done. This also counts for spectating another player.

### Custom Error Log:
Moved error messages caused by configs or bosses to `logs/freak_fortress_2/ff2_errors.log` to simplify SourceMod's error log.

### Merged Subplugin:
Merged all the default subplugins into one. Also adds extra options for bosses such as scale-by-player stun rages or modified CBS bow.

### Solo Rage Shaming:
Toggle whether to insult bosses for solo raging (through new stun) a player. Gives a similar Pokémon styled message, resulting in either being "Super Effective" or "Not Very Effective".

### Teleport to Spawn:
Adds the ability to teleport the boss to spawn when they touch or fall into a hazard. Formatting is similar to [maps.cfg](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/data/freak_fortress_2/maps.cfg "FreakFortressBat/maps.cfg at master · Batfoxkid/FreakFortressBat") and [doors.cfg](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/data/freak_fortress_2/doors.cfg "FreakFortressBat/doors.cfg at master · Batfoxkid/FreakFortressBat")

### Teammate Statistics:
Allows to view teammate's damage (or other stats) as if spectating them. ConVar can limit the range of viewing teammate stats.

### Boss vs Boss Mode:
A new alternative gamemode where the teams are evened and both teams have a boss(es). There is many settings to this such as the chance of the mode appearing, how many bosses, mercs fight mercs, etc. There is many compatibly problems with this mode because of subplugins using BossTeam natives or just hardcoding BLU team as the boss team. This also introduces some settings to help boss compatibility with this mode such as forcing the boss's team to maintain a working subplugin.

### Spy Disguises:
When a Spy disguises as a boss, his model will be the same as the boss towards the boss team while keeping the normal disguised model towards the merc team. The Spy will also copy the same voicelines via `catch_phrase`, `sound_block_vo`, etc. This uses romevision and standard vision so it may effect other plugins that uses different visions.

### HUD Toggle:
Players are able to toggle certain HUD elements that are shown by FF2. This includes the damage/StatTrak counter, Shield HP/Ubercharge/Sapper/Dead Ringer extras, Backstabs/Goomba/Garden/Caber messages, countdown timer, and boss health.

### Class Info:
Weapon information for players now show up per-weapon to what their current loadout is, it can be adjusted via [freak_fortress_2_weaps.phrases.txt](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/translations/freak_fortress_2_weaps.phrases.txt "FreakFortressBat/freak_fortress_2_weaps.phrases.txt at master • Batfoxkid/FreakFortressBat")

### SteamWorks:
Added support for [SteamWorks](https://github.com/KyleSanderson/SteamWorks "KyleSanderson/SteamWorks: Exposing SteamWorks functions to SourcePawn.") for changing the server's game description, this is preferred over SteamTools.