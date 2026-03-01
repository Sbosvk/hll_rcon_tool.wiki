🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Seeder VIP Reward](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---1_Seeder-VIP-Reward)
***

![image](https://github.com/user-attachments/assets/da21fd8c-e6a5-4376-85f2-b6b7c7e83d77)

This allows to reward the people who play during server's seed time with VIP.

## Parameters (CODE view)

## "enabled"
Enables or disables the whole automod.

Default (disabled) : 
```json
  "enabled": false,
```
To enable :
```json
  "enabled": true,
```

## "dry_run"
If this is set to `true`, it turns the code into a "simulation" mode and only reports to the Discord log webhook.

Default (enabled) : 
```json
  "dry_run": true,
```
To disable :
```json
  "dry_run": false,
```

## Language
Entering a language identifier will allow to have the dates and times displayed in your locale format.  
- Any one of these language codes should work :  
  `ar_AE`, `ar_BH`, `ar_DZ`, `ar_EG`, `ar_IQ`, `ar_JO`, `ar_KW`, `ar_LB`, `ar_LY`, `ar_MA`, `ar_OM`, `ar_QA`, `ar_SA`, `ar_SD`, `ar_SY`, `ar_TN`, `ar_YE`, `bn_BD`, `ca_ES`, `da_DK`, `de_DE`, `el_GR`, `es_ES`, `eu_ES`, `fa_IR`, `fi_FI`, `fr_FR`, `he_IL`, `hu_HU`, `id_ID`, `in_ID`, `it_IT`, `iw_IL`, `ja_JP`, `ko_KR`, `nb_NO`, `nl_NL`, `pl_PL`, `pt_BR`, `pt_PT`, `ru_RU`, `sk_SK`, `sl_SI`, `sv_SE`, `tlh_QS`, `tr_TR`, `uk_UA`, `vi_VN`, `zh_CN`, `zh_HK`  
- ⚠️ Note there is no `us_US`, nor `en_US` or `en_EN` :  
  you should define a `null` value if you want to select english (and derivatives) language.

Default : `null` (english)
```json
  "language": null,
```

ie : French (France)
```json
  "language": "fr_FR",
```

## Hooks
Discord webhook URL(s) where audit logs should be sent.

> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

Default : `[]` (no hook)
```json
  "hooks": [],
```
With a webhook :
```json
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ],
```

## Players Announce Thresholds
Having these number of players on the server will trigger a message in Discord.
![image](https://github.com/user-attachments/assets/e60d7f8e-8221-4582-960f-5cb38d8025d9)

You can disable them using a blank list `[]`
```json
  "player_announce_thresholds": [
    10,
    20,
    30
  ],
```

## Poll Time Seeding
How frequently to check (in seconds) when the server is below the seeding cut off.  
Default : `60`
```json
  "poll_time_seeding": 60,
```

## Poll Time Seeded
How frequently to check (in seconds) when the server is above the seeding cut off.  
Default : `300`
```json
  "poll_time_seeded": 300,
```

## Nice Time Delta
Uses human style dates/times when enabled (*"in X days, hours"*, etc style messages).  
Can either be `false` (disabled) or `true` (enabled).  
Default : `true`
```json
  "nice_time_delta": true,
```

## Nice Expiration Date
Uses human style dates/times when enabled (*"in X days, hours"*, etc style messages).  
Can either be `false` (disabled) or `true` (enabled).  
Default : `true`
```json
  "nice_expiration_date": true,
```

## Requirements

### "buffer"
How long, after the server has seeded, to check.  
This prevents message/VIP spamming if you hover near your seed limit.  
Note : all lines add up. So setting `"minutes": 10` and `"hours": 1` means "70 minutes".  
```json
  "buffer": {
    "seconds": 0,
    "minutes": 10,
    "hours": 0
  },
```

### "min_allies", "min_axis", "max_allies" and "max_axis"
The minimum/maximum players numbers that triggers a seed time.
```json
    "min_allies": 0,
    "min_axis": 0,
    "max_allies": 20,
    "max_axis": 20,
```

### Online When Seeded
`true` : only the players connected when the seeding time ends will get a VIP. Those who've been there before and left won't.  
`false` : gives a VIP to any player that has been playing long enough (as set below) while the server was seeding.
```json
    "online_when_seeded": true,
```

### Minimum Play Time
The minimum amount of time a player has to be connected during seeding to be rewarded.  
Note : all lines add up. So setting `"minutes": 10` and `"hours": 1` means "70 minutes".  
```json
  "minimum_play_time": {
    "seconds": 0,
    "minutes": 10,
    "hours": 0
  },
```

## Player Messages

### "seeding_in_progress_message"
```json
    "seeding_in_progress_message": "Server has reached {player_count} players",
```

### "seeding_complete_message"
```json
    "seeding_complete_message": "Server is live !",
```

### "player_count_message"
```json
    "player_count_message": "{num_allied_players} - {num_axis_players}",
```

### "reward_player_message"
The message sent to connected players when they are granted a VIP.
```json
    "reward_player_message": "Thank you for helping us seed !\nYou've been granted {vip_reward} of VIP."
```

### "reward_player_message_no_vip"
The message sent to a connected player when they did not earn a VIP.
```json
    "reward_player_message_no_vip": "Thank you for helping us seed !\nThe server is now live and the regular rules apply."
```

## Reward

### "forward"
Whether to send the VIP command to the other connected game servers hosted in the same CRCON.
```json
    "forward": false,
```

### "player_name_format_not_current_vip"
The description when adding VIP to a player who does not have VIP.
```json
    "player_name_format_not_current_vip": "{player_name} - CRCON Seed VIP",
```

### "cumulative"
`true` : VIP reward will be added to the existing VIP time if any.  
`false` : ⚠️ If the player already has a VIP, it will be overwritten !
```json
    "cumulative": true,
```

### "timeframe"
The VIP time that will be given to the seeder.  
Note : all lines add up. So setting `"minutes": 10` and `"hours": 1` means "70 minutes". 
```json
    "timeframe": {
      "minutes": 0,
      "hours": 0,
      "days": 1,
      "weeks": 0
    }
```