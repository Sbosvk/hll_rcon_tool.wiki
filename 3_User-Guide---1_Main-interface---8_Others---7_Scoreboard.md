🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Scoreboard](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---7_Scoreboard)
***

Scoreboard is a CRCON's plugin that displays game stats and infos in a dedicated Discord channel.

> [!NOTE]
> CRCON doesn't need Scoreboard to work.

## Menu
- [Configuration](#configuration)
  - [In VISUAL mode](#in-visual-mode)
  - [In CODE mode](#in-code-mode)
- [Additional configuration](#additional-configuration)
  - [Increase refresh delays (optional)](#increase-refresh-delays-optional)
  - [Emojis display issue](#emojis-display-issue)
- [Restart Scoreboard service](#restart-scoreboard-service)

![image](https://github.com/user-attachments/assets/49fcc6e9-3c8f-4e68-bac6-4152f0cb5ce9)

## Configuration

If you want to enable it, there is 2 mandatory settings you have to configure :

### In VISUAL mode

![image](https://github.com/user-attachments/assets/060eb88c-b04b-45cd-b690-ee06983e917a)

### In CODE mode

1. `public_scoreboard_url` :  
  The URL you use to connect to CRCON's stats (public) interface.  
  If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file),  
  it should look like this :  
    ```json  
    "public_scoreboard_url": "http://123.123.123.123:7010/",  
    ```  
    If you're using a (sub)domain to access your CRCON,  
    ie : your public interface is on `https://crcon-stats.domain.ext/`, you don't need to specify the port :  
    ```json
    "public_scoreboard_url": "https://crcon-stats.domain.ext/",
    ```  

2. `hooks` :  
  One (or several) Discord webhook(s) that will display the game stats.  
  It should look like this :  
    ```json
      "hooks": [
        {
          "url": "https://discord.com/api/webhooks/..."
        }
      ]
    ```
> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

## Additional configuration

### Increase refresh delays (optional)

You also can increase the refresh delays of the three parts displayed (game info, map rotation players stats),  
thus avoiding to spam your Discord channel and trigger the [Discord rate limit](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#rate-limits) :

Recommended : not less than `60` (one minute) :  
- `header_gamestate_time_between_refreshes`
    ```json
    "header_gamestate_time_between_refreshes": 120,
    ```
- `map_rotation_time_between_refreshes`
    ```json
    "map_rotation_time_between_refreshes": 120,
    ```
- `player_stats_time_between_refreshes`
    ```json
    "player_stats_time_between_refreshes": 120,
    ```

### Emojis display issue

If faction emojis appear as text (e.g., `:ico_US:`) instead of displaying correctly,  
check your Discord webhook role permissions.  
By default, webhooks use the `@everyone` role permission, so you must grant the `@everyone` role permission to "Use External Emoji" in the channel where Scoreboard is posting.

![image](https://github.com/user-attachments/assets/6340896e-06e0-47ec-bebd-5b90dd63b659)

## Restart Scoreboard service

The new parameters should be enabled as soon as Scoreboard rereads its configuration.

That could take as long as your shortest "time between refreshes".  
If you don't want to wait, just stop and restart Scoreboard's service in Settings / [Services](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---5_Settings---2_Services).

![image](https://github.com/user-attachments/assets/eeea4eb0-2a44-4dee-a7cd-862d8670b30c)
