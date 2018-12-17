```
"character"
{
	"name"			"Saxton Hale"
	"class"			"3"
	"model"			"models/player/saxton_hale/saxton_hale.mdl"
	"ragedist"		"800"
	"triple"		"1" // Triple damage if initial damage is below 160
	"admin"			"1" // Admin only boss 
	"sound_block_vo"	"1"

	"description_en"	"Saxton Hale:\nThe Special Guest from VS Saxton Hale Mode!\nSuper Jump: alt-fire, look up and stand up.\nWeigh-down: in midair, look down and crouch.\nRage (stun): call for medic when the Rage Meter is full."
	"description_ru"	"Сакстон Хейл:\nОсобый Гость из VS Saxton Hale Mode!\nСупер Прыжок: альт.огонь, посмотри наверх и встань.\nСупер-падение: в воздухе смотри вниз и присядь.\nЯрость (оглушение): сделай насмешку, когда Счетчик Ярости полон."

	"weapon1"
	{
		"name"		"tf_weapon_shovel"
		"index"		"5"
		"attributes"	"28 ; 0.2" // +210% damage bonus, +2 capture rate, no fall damage, -80% crit chance
		"rank"		"20" // "Hale's Own" Strange Rank
		"quality"	"5" // Unusual Quality Color
		//"level"		"101" // Not used here because using "rank" instead
	}

	"ability1"
	{
		"name"	"charge_weightdown"
		"arg0"	"3"
		"plugin_name"	"default_abilities"
	}
	"ability2"
	{
		"name"	"charge_bravejump"
		"arg0"	"1"
		"arg1"	"1.5"
		"arg2"	"5"
		"plugin_name"	"default_abilities"
	}
	"ability3"
	{
		"name"	"rage_stun"
		"arg1"	"5.0"
		"plugin_name"	"default_abilities"
	}
	"ability4"
	{
		"name"	"rage_stunsg"
		"arg1"	"7.0"
		"plugin_name"	"default_abilities"
	}

	"sound_begin"
	{
		"1"	"saxton_hale/saxton_hale_responce_start1.wav"
		"2"	"saxton_hale/saxton_hale_responce_start2.wav"
		"3"	"saxton_hale/saxton_hale_responce_start3.wav"
		"4"	"saxton_hale/saxton_hale_responce_start4.wav"
		"5"	"saxton_hale/saxton_hale_responce_start5.wav"
		"6"	"saxton_hale/saxton_hale_132_start_1.wav"
		"7"	"saxton_hale/saxton_hale_132_start_2.wav"
		"8"	"saxton_hale/saxton_hale_132_start_3.wav"
		"9"	"saxton_hale/saxton_hale_132_start_4.wav"
		"10"	"saxton_hale/saxton_hale_132_start_5.wav"
	}
	"sound_kspree"
	{
		"1"	"saxton_hale/saxton_hale_responce_spree1.wav"
		"2"	"saxton_hale/saxton_hale_responce_spree1.wav"
		"3"	"saxton_hale/saxton_hale_responce_spree2.wav"
		"4"	"saxton_hale/saxton_hale_responce_spree3.wav"
		"5"	"saxton_hale/saxton_hale_responce_spree4.wav"
		"6"	"saxton_hale/saxton_hale_responce_spree5.wav"
		"7"	"saxton_hale/saxton_hale_responce_3.wav"
		"8"	"saxton_hale/saxton_hale_132_kspree_1.wav"
		"9"	"saxton_hale/saxton_hale_132_kspree_2.wav"
	}
	"sound_win"
	{
		"1"	"saxton_hale/saxton_hale_responce_win1.wav"
		"2"	"saxton_hale/saxton_hale_responce_win2.wav"
	}
	"sound_fail"
	{
		"1"	"saxton_hale/saxton_hale_responce_lose1.wav"
		"2"	"saxton_hale/saxton_hale_responce_lose2.wav"
	}
	"sound_death"
	{
		"1"	"saxton_hale/saxton_hale_responce_fail1.wav"
		"2"	"saxton_hale/saxton_hale_responce_fail2.wav"
		"3"	"saxton_hale/saxton_hale_responce_fail3.wav"
	}
	"sound_ability"
	{
		"1"	"saxton_hale/saxton_hale_responce_rage1.wav"
		"2"	"saxton_hale/saxton_hale_responce_rage2.wav"
		"3"	"saxton_hale/saxton_hale_responce_rage3.wav"
		"4"	"saxton_hale/saxton_hale_responce_rage4.wav"
		"5"	"saxton_hale/saxton_hale_132_jump_1.wav"
		"slot5"	"1"
		"6"	"saxton_hale/saxton_hale_132_jump_2.wav"
		"slot6"	"1"
		"7"	"saxton_hale/saxton_hale_responce_jump1.wav"
		"slot7"	"1"
		"8"	"saxton_hale/saxton_hale_responce_jump2.wav"
		"slot8"	"1"
	}
	"sound_full_rage"
	{
	}
	"sound_nextlife"
	{
	}
	"sound_last_life"
	{
	}
	"sound_lastman"
	{
		"1"	"saxton_hale/saxton_hale_132_last.wav"
		"2"	"saxton_hale/saxton_hale_responce_2.wav"
		"3"	"saxton_hale/saxton_hale_responce_lastman1.wav"
		"4"	"saxton_hale/saxton_hale_responce_lastman2.wav"
		"5"	"saxton_hale/saxton_hale_responce_lastman3.wav"
		"6"	"saxton_hale/saxton_hale_responce_lastman4.wav"
		"7"	"saxton_hale/saxton_hale_responce_lastman5.wav"
	}
	"sound_kill_scout"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_scout.wav"
	}
	"sound_kill_pyro"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_w_and_m1.wav"
	}
	"sound_kill_demoman"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_demo.wav"
	}
	"sound_kill_heavy"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_heavy.wav"
	}
	"sound_kill_engineer"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_engie_1.wav"
		"2"	"saxton_hale/saxton_hale_132_kill_engie_2.wav"
		"3"	"saxton_hale/saxton_hale_responce_kill_eggineer1.wav"
		"4"	"saxton_hale/saxton_hale_responce_kill_eggineer2.wav"
	}
	"sound_kill_medic"
	{
		"1"	"saxton_hale/saxton_hale_responce_kill_medic.wav"
	}
	"sound_kill_sniper"
	{
		"1"	"saxton_hale/saxton_hale_responce_kill_sniper1.wav"
		"2"	"saxton_hale/saxton_hale_responce_kill_sniper2.wav"
	}
	"sound_kill_spy"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_spie.wav"
		"2"	"saxton_hale/saxton_hale_responce_kill_spy1.wav"
		"3"	"saxton_hale/saxton_hale_responce_kill_spy2.wav"
	}
	"sound_kill_buildable"
	{
		"1"	"saxton_hale/saxton_hale_132_kill_toy.wav"
	}
	"sound_stabbed"
	{
		"1"	"saxton_hale/saxton_hale_132_stub_1.wav"
		"2"	"saxton_hale/saxton_hale_132_stub_2.wav"
		"3"	"saxton_hale/saxton_hale_132_stub_3.wav"
		"4"	"saxton_hale/saxton_hale_132_stub_4.wav"
	}
	"sound_marketed" // When market gardened
	{
		"1"	"saxton_hale/saxton_hale_responce_market1.wav"
		"2"	"saxton_hale/saxton_hale_responce_market2.wav"
	}
	"sound_cabered" // When hit by a caber explosion
	{
		"1"	"saxton_hale/saxton_hale_responce_caber1.wav"
		"2"	"saxton_hale/saxton_hale_responce_caber2.wav"
		"3"	"saxton_hale/saxton_hale_responce_caber3.wav"
	}
	"sound_telefraged" // When someone teleports into the boss
	{
		"1"	"saxton_hale/saxton_hale_responce_telefrag.wav"
	}
	"sound_ignited" // When someone ignites the boss
	{
		"1"	"saxton_hale/saxton_hale_responce_ignite1.wav"
		"2"	"saxton_hale/saxton_hale_responce_ignite2.wav"
		"3"	"saxton_hale/saxton_hale_responce_ignite3.wav"
		"4"	"saxton_hale/saxton_hale_responce_ignite4.wav"
	}

	"mod_download"
	{
		"1"	"models/player/saxton_hale/saxton_hale"
	}
	"mat_download"
	{
		"1"	"materials/models/player/saxton_hale/eye"
		"2"	"materials/models/player/saxton_hale/hale_body"
		"3"	"materials/models/player/saxton_hale/hale_egg"
		"4"	"materials/models/player/saxton_hale/hale_head"
		"5"	"materials/models/player/saxton_hale/hale_misc"
	}
	"download"
	{
		"1"	"materials/models/player/saxton_hale/eyeball_l.vmt"
		"2"	"materials/models/player/saxton_hale/eyeball_r.vmt"
		"3"	"materials/models/player/saxton_hale/hale_body_normal.vtf"
		"4"	"materials/models/player/saxton_hale/hale_misc_normal.vtf"
		"5"	"sound/saxton_hale/saxton_hale_responce_start1.wav"
		"6"	"sound/saxton_hale/saxton_hale_responce_start2.wav"
		"7"	"sound/saxton_hale/saxton_hale_responce_start3.wav"
		"8"	"sound/saxton_hale/saxton_hale_responce_start4.wav"
		"9"	"sound/saxton_hale/saxton_hale_responce_start5.wav"
		"10"	"sound/saxton_hale/saxton_hale_132_start_1.wav"
		"11"	"sound/saxton_hale/saxton_hale_132_start_2.wav"
		"12"	"sound/saxton_hale/saxton_hale_132_start_3.wav"
		"13"	"sound/saxton_hale/saxton_hale_132_start_4.wav"
		"14"	"sound/saxton_hale/saxton_hale_132_start_5.wav"
		"15"	"sound/saxton_hale/saxton_hale_responce_spree1.wav"
		"16"	"sound/saxton_hale/saxton_hale_responce_spree2.wav"
		"17"	"sound/saxton_hale/saxton_hale_responce_spree3.wav"
		"18"	"sound/saxton_hale/saxton_hale_responce_spree4.wav"
		"19"	"sound/saxton_hale/saxton_hale_responce_spree5.wav"
		"20"	"sound/saxton_hale/saxton_hale_responce_3.wav"
		"21"	"sound/saxton_hale/saxton_hale_132_kspree_1.wav"
		"22"	"sound/saxton_hale/saxton_hale_132_kspree_2.wav"
		"23"	"sound/saxton_hale/saxton_hale_responce_win1.wav"
		"24"	"sound/saxton_hale/saxton_hale_responce_win2.wav"
		"25"	"sound/saxton_hale/saxton_hale_responce_lose1.wav"
		"26"	"sound/saxton_hale/saxton_hale_responce_lose2.wav"
		"27"	"sound/saxton_hale/saxton_hale_responce_fail1.wav"
		"28"	"sound/saxton_hale/saxton_hale_responce_fail2.wav"
		"29"	"sound/saxton_hale/saxton_hale_responce_fail3.wav"
		"30"	"sound/saxton_hale/saxton_hale_responce_rage1.wav"
		"31"	"sound/saxton_hale/saxton_hale_responce_rage2.wav"
		"32"	"sound/saxton_hale/saxton_hale_responce_rage3.wav"
		"33"	"sound/saxton_hale/saxton_hale_responce_rage4.wav"
		"34"	"sound/saxton_hale/saxton_hale_132_jump_1.wav"
		"35"	"sound/saxton_hale/saxton_hale_132_jump_2.wav"
		"36"	"sound/saxton_hale/saxton_hale_responce_jump1.wav"
		"37"	"sound/saxton_hale/saxton_hale_responce_jump2.wav"
		"38"	"sound/saxton_hale/saxton_hale_132_last.wav"
		"39"	"sound/saxton_hale/saxton_hale_responce_2.wav"
		"40"	"sound/saxton_hale/saxton_hale_responce_lastman1.wav"
		"41"	"sound/saxton_hale/saxton_hale_responce_lastman2.wav"
		"42"	"sound/saxton_hale/saxton_hale_responce_lastman3.wav"
		"43"	"sound/saxton_hale/saxton_hale_responce_lastman4.wav"
		"44"	"sound/saxton_hale/saxton_hale_responce_lastman5.wav"
		"45"	"sound/saxton_hale/saxton_hale_132_kill_scout.wav"
		"46"	"sound/saxton_hale/saxton_hale_132_kill_w_and_m1.wav"
		"47"	"sound/saxton_hale/saxton_hale_132_kill_demo.wav"
		"48"	"sound/saxton_hale/saxton_hale_132_kill_heavy.wav"
		"49"	"sound/saxton_hale/saxton_hale_132_kill_engie_1.wav"
		"50"	"sound/saxton_hale/saxton_hale_132_kill_engie_2.wav"
		"51"	"sound/saxton_hale/saxton_hale_responce_kill_eggineer1.wav"
		"52"	"sound/saxton_hale/saxton_hale_responce_kill_eggineer2.wav"
		"53"	"sound/saxton_hale/saxton_hale_responce_kill_medic.wav"
		"54"	"sound/saxton_hale/saxton_hale_responce_kill_sniper1.wav"
		"55"	"sound/saxton_hale/saxton_hale_responce_kill_sniper2.wav"
		"56"	"sound/saxton_hale/saxton_hale_132_kill_spie.wav"
		"57"	"sound/saxton_hale/saxton_hale_responce_kill_spy1.wav"
		"58"	"sound/saxton_hale/saxton_hale_responce_kill_spy2.wav"
		"59"	"sound/saxton_hale/saxton_hale_132_kill_toy.wav"
		"60"	"sound/saxton_hale/saxton_hale_132_stub_1.wav"
		"61"	"sound/saxton_hale/saxton_hale_132_stub_2.wav"
		"62"	"sound/saxton_hale/saxton_hale_132_stub_3.wav"
		"63"	"sound/saxton_hale/saxton_hale_132_stub_4.wav"
		"65"	"sound/saxton_hale/saxton_hale_responce_market1.wav"
		"66"	"sound/saxton_hale/saxton_hale_responce_market2.wav"
		"67"	"sound/saxton_hale/saxton_hale_responce_caber1.wav"
		"68"	"sound/saxton_hale/saxton_hale_responce_caber2.wav"
		"69"	"sound/saxton_hale/saxton_hale_responce_caber3.wav"
		"70"	"sound/saxton_hale/saxton_hale_responce_telefrag.wav"
		"71"	"sound/saxton_hale/saxton_hale_responce_ignite1.wav"
		"72"	"sound/saxton_hale/saxton_hale_responce_ignite2.wav"
		"73"	"sound/saxton_hale/saxton_hale_responce_ignite3.wav"
		"74"	"sound/saxton_hale/saxton_hale_responce_ignite4.wav"
	}
}
```