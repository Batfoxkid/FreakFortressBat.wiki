This edit adjusted various commands for admins and players, self-explanatory.

## Removed Commands:
### Boss Voice Toggle | ff2_voice, ff2voice, hale_voice, halevoice | No Flags
Due to the fact many sub-plugins don't have adjustments to playing sounds with these toggles. This renders useless and may be bad to have on for bosses with, for exmaple, a full rage sound, giving away key events.

## Adjusted Commands:
### Reload Subplugins | ff2_reload_subplugins | Rcon Flag
Adds the option to only reload a certain subplugin. To do this, type the filename of the subplugin you want to reload (except the .ff2 part).

## Added Commands:
### Boss Menu | ff2_boss, ff2boss, hale_boss, haleboss, setboss | No Flags
Opens up a menu with options to select a random boss, toggle being a boss, toggle being a companion, or selecting a specific boss (that their allowed to play). To set this command as a specific admin permission requirement, place ff2_boss in [admin_overrides.cfg](https://wiki.alliedmods.net/Overriding_Command_Access_(SourceMod)). Bosses marked as "donator", "admin", or "owner" need permissions of ff2_donator_boss, ff2_admin_boss, or ff2_owner_boss, also use admin_overrides.cfg for this. Can also select a boss through the command and typing out the boss's name.

### Toggle Menu | ff2toggle | No Flags
Opens up a menu with options to turn on or off being in the boss queue.

### Toggle Menu | ff2companion | No Flags
Opens up a menu with options to turn on or off being in a companion.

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
_Sets_ the rage of a boss player.

### Add Rage | ff2_addrage, hale_addrage | Cheats Flag
_Adds_ the rage of a boss player.

### Set Infinite Rage | ff2_setinfiniterage, hale_setinfiniterage | Cheats Flag
Applies a boss player 100% rage always, even after a rage or any draining abilities.