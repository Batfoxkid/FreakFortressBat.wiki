## Music Changes | sound_
Changes the current theme into something else, works with any `sound_` (excluding sound_bgm, sound_ability, sound_intromusic, sound_outromusic):
```
	"sound_lastman" // When one player is left alive
	{
		"1"		"freak_fortress_2/cavejohnson_gff/60secs.mp3"
		"1music"	"60.0"
		"1name"		"The Part Where He Kills You"
		"1artist"	"Portal 2 OST"
	}
```
## Market Garden | sound_marketed
Played whenever the boss gets market gardened:
```
	"sound_marketed" // When market gardened
	{
		"1"	"saxton_hale/saxton_hale_responce_market1.wav"
		"2"	"saxton_hale/saxton_hale_responce_market2.wav"
	}
```
## Ullapool Cabered | sound_cabered
Played whenever the boss gets hit by a Ullapool Caber (because of how the Ullapool Caber was changed):
```
	"sound_cabered" // When hit by a caber explosion
	{
		"1"	"saxton_hale/saxton_hale_responce_caber1.wav"
		"2"	"saxton_hale/saxton_hale_responce_caber2.wav"
		"3"	"saxton_hale/saxton_hale_responce_caber3.wav"
	}
```
## Telefraged | sound_telefraged
Played whenever the boss teleported into from someone using a Engineer's teleporter:
```
	"sound_telefraged" // When someone teleports into the boss
	{
		"1"	"saxton_hale/saxton_hale_responce_telefrag.wav"
	}
```
## Voiceline Replace | catch_replace
Replaces a class voiceline played by the player with a custom one:
```
	"catch_replace" // Replaces a voiceline
	{
		"1"	"freak_fortress_2/cavejohnson_gff/lemons.mp3"
		"vo1"	"vo/soldier_medic01.mp3"
		"2"	"freak_fortress_2/cavejohnson_gff/medic.mp3"
		"vo2"	"vo/soldier_medic02.mp3"
	}
```
## Intro Music | sound_intromusic
Played right away when the round setup starts:
```
	"sound_intromusic" // Played instantly in round setup
	{
		"1"	"freak_fortress_2/cavejohnson_gff/intromusic.mp3"
	}
```
## Outtro Music | sound_outtromusic 
Played when the round ends, no matter the outcome of the round:
```
	"sound_outtromusic" // Played when the round ends
	{
		"1"	"freak_fortress_2/cavejohnson_gff/outtromusic_default.mp3"
	}
```
## Specific Outtro Music | sound_outtromusic_win, sound_outtromusic_lose, sound_outtromusic_stalemate, 
Played when the round ends, has a specific outcome, If sound_outtromusic_stalemate is missing in a case of a stalemate, sound_outtromusic_lose is played. If sound_outtromusic_win or sound_outtromusic_lose is missing, sound_outtromusic will play:
```
	"sound_outtromusic_win" // Played when the boss wins
	{
		"1"	"freak_fortress_2/cavejohnson_gff/outtromusic_win.mp3"
	}
	"sound_outtromusic_lose" // Played when the boss loses
	{
		"1"	"freak_fortress_2/cavejohnson_gff/outtromusic_lose.mp3"
	}
	"sound_outtromusic_stalemate" // Played when the boss goes into a stalemate
	{
		"1"	"freak_fortress_2/cavejohnson_gff/outtromusic_draw.mp3"
	}
```