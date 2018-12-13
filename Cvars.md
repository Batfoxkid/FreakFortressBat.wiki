This edit adjusts cvars every now and then so updating might be a pain. [This](https://forums.alliedmods.net/showthread.php?t=188756) plugin may help. But I'll make sure to note a cvar addition or change in releases. Note that everything will be in cfg/sourcemod/FreakFortress2.cfg so make sure you save a backup when you update the plugin so the new version can generate any new cvars.

## Removed Cvars:
### Caber Detonations | ff2_caber_detonations 1
This has been removed due to the change in how the Ullapool Caber works, a one-shot high-damage explosion.

## Adjusted Cvars:
### Short Circuit Stun | ff2_circuit_stun 0
Short Circuit Stun is off by default due to the overwhelming power of it. Instead the Short Circuit has a slow effect via attributes.

### Eureka Effect | ff2_enable_eureka 0
The Eureka Effect cvar has been adjusted to when it's disabled, a Eureka Effect without the reload teleport attribute is spawned and when it's either on or off, custom weapons will override it. Note that ff2_hardcodewep being off will cause ff2_enable_eureka to always be on.

### Updater | ff2_updater 1
Updater being on or off won't affect anything due to not having webserver to host the update.

## Added Cvars:
### Triple Damage | ff2_triplewep 0
**No this is not the +210% damage bonus,** this enables/disables extra damage dealt to players when initial damage is lower than 160. This is shown in Bats, Knifes, other ranged weapons, and setting a damage penalty too low. This is disabled by default so if you want these effects, enable it.

### Sniper Rifle Damage | ff2_sniper_dmg 2.5
This shows how much damage is multiplied towards the Sniper Rifle while not being mini-crit or crit boosted.

### Sniper Rifle Mini-Crit Damage | ff2_sniper_dmg_mini 2.1
Basically the same thing but when the Sniper Rifle is being mini-crit boosted.

### Huntsman Damage | ff2_bow_dmg 1.25
Again, basically the same thing but with the Huntsman. And the Huntsman is always crit-boosted anyways.

### Sniper Wall Climb Delay | ff2_sniper_climb_delay 1.56
How much time before the Sniper can swing his melee again. Setting this to zero will disable wall climbing completely.

### Sniper Wall Climb Damage | ff2_sniper_climb_dmg 15
How much damage is taken/required to wall climb. This is affected by Bushwaka and _probably_ the Tribalman's Shiv bleed.

### Hard-code Custom Weapons | ff2_hardcodewep 1
By default hard-coded weapons will be applied first, followed by everything in [weapons.cfg](https://github.com/Batfoxkid/FreakFortressBat/blob/master/addons/sourcemod/data/freak_fortress_2/weapons.cfg). Disable this if you only want whats defined in weapons.cfg

### Boss Self-Knockback | ff2_selfknockback 0
This allows bosses to be able to rocket jump, grenade jump, or receive any kind of knockback done by their own weapons. However if this is enabled, the bosses can take falling damage. This edit automatically applies "Wearer never takes falling damage" to boss weapons. So make sure your bosses have at least one weapon with the attribute if you have a weapon replacing ability.

### Damage to Killstreak | ff2_dmg_kstreak 195
This applies how much damage is needed to increase a player's killstreak. However this isn't accurate so recommended keeping at a low number.

### Strange Weapon | ff2_strangewep 1
Enable or disable weapons having a strange score, however boss weapons with a defined rank will ignore this cvar.

### Quality Weapon | ff2_qualitywep 5
The default weapon quality the boss has. Again this is ignored for bosses with a defined quality in their weapon.

### Toggle Message Delay | ff2_boss_toggle_delay 45
The time in seconds to ask new players about setting being the boss on or off.