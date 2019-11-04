## Adjusted Commands:
### Reload Subplugins | ff2_reload_subplugins | Rcon Flag
Adds the option to only reload a certain subplugin. To do this, type the filename of the subplugin you want to reload (except the .ff2 part).

### Boss Music Toggle | ff2_music, ff2music, hale_music, halemusic | No Flags
Changes the menu to have toggle (instead of on and off), skip song, and track list. Classic menu is used if ff2_advanced_music is turned off.

### Boss Voice Toggle | ff2_voice, ff2voice, hale_voice, halevoice | No Flags
The menu only appears if ff2_advanced_music cvar is disabled, otherwise it will toggle on or off.

## Added Commands:
### Boss Menu | ff2_boss, ff2boss, hale_boss, haleboss, setboss | No Flags
Opens up a menu with options to select a random boss, toggle being a boss, toggle being a companion, or selecting a specific boss (that their allowed to play). To set this command as a specific admin permission requirement, place ff2_boss in [admin_overrides.cfg](https://wiki.alliedmods.net/Overriding_Command_Access_(SourceMod) "Overriding Command Access (SourceMod)"). Bosses marked as "donator", "admin", or "owner" need permissions of ff2_donator_boss, ff2_admin_boss, or ff2_owner_boss, also use admin_overrides.cfg for this. Can also select a boss through the command and typing out the boss's name. Only accessible if ff2_boss_select is enabled.

### Toggle Menu | ff2_toggle, ff2toggle, hale_toggle, haletoggle | No Flags
Opens up a menu with options to turn on or off being in the boss queue. Only usable is ff2_boss_toggle is enabled.

### Toggle Menu | ff2_companion, ff2companion, hale_companion, halecompanion | No Flags
Opens up a menu with options to turn on or off being in a companion. Only usable if ff2_boss_companion is enabled.

### HUD Menu | ff2_hud, ff2hud, hale_hud, halehud | No Flags
Opens up a menu with options to turn on or off specific parts of FF2's HUD or messages.

### Reload Charset | ff2_reloadcharset | Rcon Flag
Reloads the boss pack. Simple.

### Load Charset | ff2_loadcharset | Rcon Flag
Changes the boss pack without changing the map.

### Reload Weapons | ff2_reloadweapons | Rcon Flag
Reloads the weapons.cfg. Also simple.

### Reload Configs | ff2_reloadconfigs | Rcon Flag
Reloads the boss pack, doors.cfg, and weapons.cfg. You get the idea.

### Reload FF2 | ff2_reload | Root Flag
Reloads FF2 itself. However I recommend not using this as it can cause some weird effects for the duration of the map. Like custom weapons breaking, Sniper Rifle damage straight and no outline, glitched music, etc.

### Set Rage | ff2_setrage, hale_setrage | Cheats Flag
_Sets_ the rage of a boss player. Turns off StatTrak for the round when used.

### Add Rage | ff2_addrage, hale_addrage | Cheats Flag
_Adds_ the rage of a boss player. Turns off StatTrak for the round when used.

### Set Infinite Rage | ff2_setinfiniterage, hale_setinfiniterage | Cheats Flag
Sets the rage of a boss player to 100% every 100 ms. Turns off StatTrak for the round when turned on.

### Set Charge | ff2_setcharge, hale_setcharge | Cheats Flag
_Sets_ the charge of a boss's slot. Turns off StatTrak for the round when used.

### Add Charge | ff2_addcharge, hale_addcharge | Cheats Flag
_Adds_ the charge of a boss's slot. Turns off StatTrak for the round when used.

### Skip Song | ff2_skipsong, ff2skipsong, hale_skipsong, haleskipsong | No Flags
Plays a different boss theme. Only usable if ff2_advanced_music is enabled. Works the same as Shuffle Song if the boss only has one theme.

### Shuffle Song | ff2_shufflesong, ff2shufflesong, hale_shufflesong, haleshufflesong | No Flags
Replay the boss theme or another theme. Only usable if ff2_advanced_music is enabled.

### Track List | ff2_tracklist, ff2tracklist, hale_tracklist, haletracklist | No Flags
Opens a menu listing boss songs. Only usable if ff2_advanced_music and ff2_song_info is enabled.

### Make Boss | ff2_makeboss, hale_makeboss | Cheats Flag
Makes a target to become a boss. There's also args to set their team, what kind of a boss, and boss index. Turns off StatTrak for the round when used.