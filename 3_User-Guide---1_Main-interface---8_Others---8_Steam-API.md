🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Steam API](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---8_Steam-API)
***

![image](https://github.com/user-attachments/assets/4626d0d6-e490-4c9a-bdb8-1bd7b17c7ee4)

The steam API is used to retrieve Steam players profile infos : 
- country flags that will be displayed on [Live view](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_main-interface---2_Views---1_Live) and [player's datasheets](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---4_Records---1_Players).  
- VAC and game bans that will be used by [a feature that kicks or bans players](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---5_VAC-Game-bans).

> [!TIP]
> You can get your own key from: <https://steamcommunity.com/dev/apikey>

### It should look like this :

(in VISUAL view)
```
8E5DD6D5B65A123456799EE7A8EDBEDC
```
(in CODE view)
```json
{
  "api_key": "8E5DD6D5B65A123456799EE7A8EDBEDC"
}
```