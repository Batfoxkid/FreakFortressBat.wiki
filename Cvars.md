This edit adjusts cvars every now and then so updating might be a pain. [This](https://forums.alliedmods.net/showthread.php?t=188756 "[ANY] Cvar Configs Updater (1.4) [05-May-2018]") plugin may help. But I'll make sure to note a cvar addition or change in releases. Note that everything will be in cfg/sourcemod/FreakFortress2.cfg so make sure you save a backup when you update the plugin so the new version can generate any new cvars. Cvars are in ABC order, use Find (Ctrl + F) to search cvars.

## Removed Cvars:
### Caber Detonations | `ff2_caber_detonations 5`
This has been removed due to the change in how the Ullapool Caber works, a one-shot high-damage explosion.]

### First Round | `ff2_first_round -1`
This also has been removed due to it being deprecated for quite some time now.

## Adjusted Cvars:
### Short Circuit Stun | `ff2_circuit_stun 0`
Short Circuit Stun is off by default due to the overwhelming power of it. Instead the Short Circuit has a slow effect via attributes.

### Eureka Effect | `ff2_enable_eureka 0`
The Eureka Effect cvar has been adjusted to when it's disabled, a Eureka Effect without the reload teleport attribute is spawned. Weapon config will override the cvar.

### Last Player Glow | `ff2_last_player_glow 1`
Allowed to select how many players left before outlining everyone rather then last player or not.

### Old Jump | `ff2_oldjump 1`
Enabled by default due to how the popular [Dynamic Defaults](https://forums.alliedmods.net/showthread.php?t=258090 "[FF2] [Abilities] Dynamic Defaults v1.3.2 (many new adds!)") runs.

### Control Point Alive & Countdown Players | `ff2_point_alive 5` `ff2_countdown_players 1`
Maximum value allowed is 34 players. (32 being max players allowed in TF2 plus console/TVs)

### Control Point Type | `ff2_point_type 0`
Allowed to select both ff2_point_time and ff2_point_alive.

## Added Cvars:
### Advanced Music | `ff2_advanced_music 1`
Enable or disable advanced music menu and commands.

### Boss Companion | `ff2_boss_companion 1`
If anyone is allowed to toggle disabling or enabling being a companion boss. If this is turned off, the next player will be forced to play as a companion if the person in front plays a Duo boss (exception is if boss toggle is off for the player).

### Boss Description | `ff2_boss_desc 0`
To show the boss's description before choosing the boss in the Boss Preference menu.

### Boss Keep Selection | `ff2_boss_keep 0`
```sourcepawn
Cvar | Outcome
-1   | Block the player from picking the same boss on their previous boss round
 0   | Keep the player's selection until after their boss round
 1   | Keep the player's selection, even after their boss round
```

### Boss Logging | `ff2_boss_log 0`
Log boss win/loses to logs/freak_fortress_2/bosses/ when player count is more or equal to ff2_boss_log. 0 will disable logging.                                                                                                    
Log Format:                                                                                                    
`Time` on `Map` - `Player` <[`AuthId_Steam2`](https://sm.alliedmods.net/new-api/clients/AuthIdType "AuthIdType · clients · SourceMod Scripting API Reference")> has `won/loss`

### Boss Selection | `ff2_boss_select 1`
If anyone is allowed to use the boss menu. If this is turned off, players with or without permission can't access.

### Boss Toogle | `ff2_boss_toggle 1`
If anyone is allowed to toggle disabling or enabling being the boss. If this is turned off, players will be forced to play. (Except reseting queue points still accessible.)

### Boss Toggle Message | `ff2_boss_toggle_delay 45`
The time in seconds to ask new players about setting being the boss on or off from the start of the round.

### Huntsman Damage | `ff2_bow_dmg 1.25`
Again, basically the same thing but with the Huntsman. And the Huntsman is normally crit-boosted anyways.

### Huntsman Damage | `ff2_bow_dmg_mini 0.0`
Sets the mini-crit damage of the Huntsman. If this value is non-zero, the Huntsman will only be mini-crit boosted unless ff2_bow_dmg_non is also non-zero.

### Huntsman Damage | `ff2_bow_dmg_non 0.0`
Sets the non-critical damage of the Huntsman. If this value is non-zero, it'll will strip the Huntsman of normally being crit-boosted.

### Minimum Companions | `ff2_companion_min 4`
Minimum number of players on the server before allowing companions to be selected.

### Random Companion | `ff2_companion_random 0`
Select a random player to be a companion instead the next person.

### Restore Companion Points | `ff2_companion_restore 0`
Enable or disable companions keeping their queue points, even after a round.

### Countdown OVERTIME! | `ff2_countdown_overtime 0`
Sets if the round will go to OVERTIME! if a player is currently capturing the control point. This is also affected by the cvar tf_overtime_nag for repeating OVERTIME! announcements.

### Debug Messages | `ff2_debug_msg 0`
Flags for sending messages to players, specific role, server, and/or a log when ff2_debug is enabled. Messages are limited to 8 lines every 100ms, any more lines aren't played until the 100ms is over, helps is some cases like start music making an announcement to every player that has music playing. Available targets to be sent include:
```sourcepawn
Cvar | Outcome
 1   | Non-admin players
 2   | Admin players (eg. ff2_debuger override)
 4   | The server
 8   | logs/freak_fortress_2/ff2_debug.log
```
You can customize flags, for example having ff2_debug_msg set to 11 means it'll send to all players and to the log file.

### Damage to Airstrike Head | `ff2_dmg_airstrike 250`
This applies how much damage is needed to increase a player's head count for the Airstrike.

### Damage to Killstreak | `ff2_dmg_kstreak 250`
This applies how much damage is needed to increase a player's killstreak.

### Hard-code Custom Weapons | `ff2_hardcodewep 1`
By default weapons in [weapons.cfg](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/data/freak_fortress_2/weapons.cfg "FreakFortressBat/weapons.cfg at master") will be applied first, then by hard-coded weapons to weapons left undefined.
```sourcepawn
Cvar | Outcome
 0   | Only use weapons.cfg
 1   | weapons.cfg then hard-coded weapons
 2   | Only use hard-coded weapons
```

### Healing HUD | `ff2_hud_heal 0`
Show healing done towards teammates (not overheal) in the damage counter HUD. This will not appear until the player has healed a single point. This also includes whoever your currently spectating.

### Low Player Count Stabs | `ff2_low_stab 0`
Increase the damage of backstabs, market gardens, and ullapool caber explosions when there's low amount of players on the server.

### Server Name Change | `ff2_name_change 0`
Change the server name to include the current boss's name, similar to how the [Who's The Current Boss!](https://forums.alliedmods.net/showthread.php?t=283767 "[FF2] [Plugin] Who's The Current Boss!") works.

### Control Point Time | `ff2_point_time 45`
The initial time before the control point is unlocked.

### Points Bonus Queue | `ff2_points_bonus 10`
Max number of queue points players can earn at the end of the round.

### Points Required Damage | `ff2_points_damage 0`
Require this amount of damage to earn any amount of queue points at the end of the round.

### Points Interval | `ff2_points_interval 600`
Every this amount of damage dealt to the boss (or by other means effecting the damage counter) gives a point (or queue point) to the player at the end of the round.

### Points Minimum Queue | `ff2_points_queue 10`
Minimum number of queue points players can earn at the end of the round.

### Quality Weapon | `ff2_qualitywep 5`
The default weapon quality the boss has. Again this is ignored for bosses with a defined quality in their weapon.

### RPS Divide | `ff2_rps_divide 0`
Disable or enable dividing ff2_rps_limit with the current boss's health when he first lost a RPS. Player winner is credited for the damage. Note this will not take effect when the boss's health is too low and ff2_rps_divide is too high.

### RPS Points | `ff2_rps_points 0`
How much queue points for teammates or minions to win/lose of the outcome of a RPS. This won't take affect if cvar is set to zero or one of the players does not have the queue points to bet.

### RPS Limit | `ff2_rps_limit 0`
How many times a boss can lose before being slayed outright. Player winner is credited for the remaining boss health on slain.

### Boss Self-Knockback | `ff2_selfknockback 0`
This allows bosses to be able to rocket jump, grenade jump, or receive any kind of knockback done by their own weapons. The boss can't be hurt by itself unless the damage will kill the boss.

### Shield Type | `ff2_shield_type 1`
Sets how the Razorback and Demo-shields will react upon being hit.
```sourcepawn
Cvar | Method On Hit
 0   | Nothing                                                          
 1   | Destroys the shield and take no damage from the boss                                                              
 2   | Destroys the shield and take no damage from the boss or minions if the player could not survive it normally.                                                              
 3   | Gives resistances on ranged attacks with a HP gauge before breaking (50% max resistance, 1000 HP), melee hits from the boss or minions destroys this outright, gives no damage, and one second speed boost.                                                              
 4   | Gives resistances on all attacks with a HP gauge before breaking (25% max resistance, 500 HP), will break outright if the player can't survive a hit normally, gives no damage on it breaking destroyed.
```

### Sniper Wall Climb Delay | `ff2_sniper_climb_delay 1.56`
How much time before the Sniper can swing his melee again. Setting this to zero will disable wall climbing completely.

### Sniper Wall Climb Damage | `ff2_sniper_climb_dmg 15`
How much damage is taken/required to wall climb. This is affected by Bushwaka's damage vulnerability and the Tribalman's Shiv bleed.

### Sniper Rifle Damage | `ff2_sniper_dmg 2.5`
This shows how much damage is multiplied towards the Sniper Rifle while not being mini-crit or crit boosted.

### Sniper Rifle Mini-Crit Damage | `ff2_sniper_dmg_mini 2.1`
Basically the same thing but when the Sniper Rifle is being mini-crit boosted.

### Song Info | `ff2_song_info 0`
```sourcepawn
Cvar | Outcome when a song is played
-1   | Never show current playing song, even if the boss has listed name and artist.                  
 0   | Only show if the boss has listed name and artist.                                               
 1   | Always show, if the boss has missing name and artist, show `Unknown Song - Unknown Artist`
```

### Game Description | `ff2_steam_tools 1`
Enable or disable showing the `Freak Fortress 2 (Unofficial 1.X.X)` using Steam Tools if available.

### Strange Weapon | `ff2_strangewep 1`
Enable or disable weapons having a strange score, however boss weapons with a defined rank will ignore this cvar.

### Game Texts | `ff2_text_game 0`
Sets to use game_text_tf entities as a replacement to center text HUDs, setting to 2 will also include the timer and intro message.

### Ghost Texts | `ff2_text_ghost 0`
Sets to show the ghost icon instead of the killstreak icon instead. "ghost" setting on bosses will determine this too.

### Message Texts | `ff2_text_msg 0`
Sets to use annotations or game_text_tf entities as a replacement to hint texts. 1 for annotations, 2 for game_text_tf entities.

### Name Texts | `ff2_text_names 0`
Sets to show the attacker's and victim's name in message texts. Will show player name if it is a player and the boss name if the player is the boss.

### Theme | `ff2_theme 0`
Allowing specific bosses with `"theme"` using a flag type system. For example:
```sourcepawn
Cvar | Boss Setting
 0   |  0
 1   |  0, 1
 2   |  0, 2
 3   |  0, 1, 2
 4   |  0, 3
 5   |  0, 1, 3
 6   |  0, 2, 3
 7   |  0, 1, 2, 3
 8   |  0, 4
```

### Triple Damage | `ff2_triplewep 1`
**No, this is not the +210% damage bonus,** this enables/disables extra damage dealt to players when initial damage is lower than 160. This is shown in Bats, Knifes, other ranged weapons, and setting a damage penalty too low. This is enabled by default due to many public bosses already adjusting to this, `"triple"` to set per-boss.