The edit applies more settings to bosses like FF2's triple damage or hidden boss for certain players.

## Adjusted Settings:
### Ragedamage | "ragedamage" "1900"
Added an option to adjust `"ragedamage"` with a formula, similar to how `"health_formula"` works, or the option to apply infinite rage by setting it to 1 or disable the HUD and raging completely by setting it to -1.

### Max Health Speed | "maxspeed" "340"
Added an option to freeze the boss in place by setting it to 0 or -1 to disable FF2's speed management entirely.

## Added Settings:
### Triple Damage | "triple"
You can choose to enable or disable triple damage when initial damage is lower than 160, which was FF2's "Hidden" feature for Bats, Knifes, and other weapons. A simple `"triple" "#"` with # being 1 or 0 toggling on or off. However this is not needed all the time because default is whatever ff2_tripledmg is set to, but this is recommend when making a public boss to set triple on due to official FF2 always having this on without an option to turn off.

### Random Crits | "crits"
You can choose to enable or disable bosses being able to random crit. `"crits"` will define if this will happen, otherwise, it's whatever ff2_crits is. This is generally recommend for knifes has they can't random crit and if `"crits"` is disabled, backstabs aren't crit boosted making in some cases Dead Ringer spies, damage resisting weapons, or damage vs players attribute allowing to players survive a backstab.

### Self-Knockback | "knockback"
You can choose to enable or disable bosses being able to rocket jump or take any form of knockback by their own weapons. `"knockback"` is the setting with ff2_selfknockback being default. It's recommended that you make sure that weapon replacing abilities maintain at-least one weapon with `Wearer never takes falling damage` attribute, otherwise the boss will take fall damage. If your not using this, then making sure the attribute is on is not a huge case.  **Note: Bosses taking fall damage problem _might_ be solved, still recommend doing the above.**

### Blocked Bosses | "donator" "0" "admin" "0" "owner" "0" "hidden" "0"
This is similar to `"blocked"` but for players with a role. Useful for donator, admin, or other benefits. `"donator"`, `"admin"`, `"owner"`, and `"hidden"`. The first three is for the boss to appear in boss selection menu, this also sets that they can be selected by random, except `"hidden"` which is only by random. To set the permissions required to select a certain boss. ff2_donator_boss, ff2_admin_boss, and ff2_owner_boss must be in [admin_overrides.cfg](https://wiki.alliedmods.net/Overriding_Command_Access_(SourceMod) "Overriding Command Access (SourceMod)") like so:
```
Overrides
{
	"ff2_donator_boss"	"a"	// Reservation flag allows selecting donator-ranked bosses
	"ff2_admin_boss"	"b"	// Generic flag allows selecting admin-ranked bosses
	"ff2_owner_boss"	"z"	// Root flag allows selecting owner-ranked bosses
}
```

### No First Round | "nofirst" "0"
`"nofirst"` setting helps some bosses who may have problems or may not work as intended during the first round of FF2. This prevents the boss being selected or by random during arena rounds.

### Fork-Only Boss | "version" "1"
`"version"` setting allows `"99"` to be played. This is for bosses who only operate correctly under this fork and using `"version"` setting because official FF2 uses it already to defer between FF2 1.10.X and 2.0.

### Rage Minimum | "ragemin" "100"
`"ragemin"` sets the required amount of rage to activate the 'RAGE' ability.

### Rage Maximum | "ragemax" "100"
`"ragemax"` sets the maximum amount of rage that can be stored.

### Rage Mode | "ragemode" "0"
`"ragemode"` sets how the rage is used, setting to 0 resets rage to 0% on 'RAGE' activation. ~~Setting to 1 will subtract the current rage with the minimum amount required to 'RAGE'.~~ Setting to 2 prevents activating the 'RAGE' and setting to 3 never removes rage on use.

### Control Point Type, Delay, Alive, Time | "pointtype" "pointdelay" "pointalive" "pointtime"
Sets the control point settings similar to the cvars.

### Countdown Health, Alive, Time | "countdownhealth" "countdownalive" "countdowntime"
Sets the countdown timer settings also similar to the cvars.

### Ghost Icon | "ghost"
`"ghost"` sets if the boss has a ghost icon if game_text_tf entities is being used and the boss HP or intro is shown.