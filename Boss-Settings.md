The edit applies more settings to bosses like FF2's triple damage or hidden boss for certain players.

## Triple Damage:
You can choose to enable or disable triple damage when initial damage is lower than 160, which was FF2's "Hidden" feature for Bats, Knifes, and other weapons. A simple `"triple" "#"` with # being 1 or 0 toggling on or off. However this is not needed all the time because default is whatever ff2_tripledmg is set to, but this is recommend when making a public boss to set triple on due to official FF2 always having this on without an option to turn off.

## Random Crits:
You can choose to enable or disable bosses being able to random crit. `"crits"` will define if this will happen, otherwise, it's whatever ff2_crits is. This is generally recommend for knifes has they can't random crit and if `"crits"` is disabled, backstabs aren't crit boosted making in some cases Dead Ringer spies, damage resisting weapons, or damage vs players attribute allowing to players survive a backstab.

## Self-Knockback:
You can choose to enable or disable bosses being able to rocket jump or take any form of knockback by their own weapons. `"knockback"` is the setting with ff2_selfknockback being default. It's recommended that you make sure that weapon replacing abilities maintain at-least one weapon with `Wearer never takes falling damage` attribute, otherwise the boss will take fall damage. If your not using this, then making sure the attribute is on is not a huge case.  **Note: Bosses taking fall damage problem _might_ be solved, still recommend doing the above.**

## Blocked Bosses:
This is similar to `"blocked"` but for players with a role. Useful for donator, admin, or other benefits. `"donator"`, `"admin"`, `"owner"`, and `"hidden"`. The first three is for the boss to appear in boss selection menu, this also sets that they can be selected by random, except `"hidden"` which is only by random. To set the permissions required to select a certain boss. ff2_donator_boss, ff2_admin_boss, and ff2_owner_boss must be in [admin_overrides.cfg](https://wiki.alliedmods.net/Overriding_Command_Access_(SourceMod)) like so:
```
Overrides
{
	"ff2_donator_boss"	"a"	// Reservation flag allows selecting donator-ranked bosses
	"ff2_admin_boss"	"b"	// Generic flag allows selecting admin-ranked bosses
	"ff2_owner_boss"	"z"	// Root flag allows selecting owner-ranked bosses
}
```

## No First Round:
`"nofirst"` setting helps some bosses who may have problems or may not work as intended during the first round of FF2. This prevents the boss being selected or by random during arena rounds.

## Fork-Only Boss:
`"version"` setting allows `"99"` to be played. This is for bosses who only operate correctly under this fork and using `"version"` setting because official FF2 uses it already to defer between FF2 1.10.X and 2.0.