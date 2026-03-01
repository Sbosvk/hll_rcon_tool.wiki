🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Scorebot](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---6_Scorebot)
***

> [!CAUTION]
> This feature has been replaced by [Scoreboard](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---7_Scoreboard) in CRCON v11.4.0

Scorebot was a CRCON's plugin that displays game stats in a dedicated Discord channel.

> [!NOTE]
> CRCON doesn't need Scorebot to work.

![image](https://github.com/user-attachments/assets/0c0c1cc2-4c89-4250-9f24-cb14d2a6a428)

## Configuration

If you want to enable it, there are 3 mandatory settings you have to configure :

### In VISUAL mode

![image](https://github.com/user-attachments/assets/377d03da-078f-4b30-bde5-aeeb549df3b6)

### In CODE mode

1. (optional) `author_name_text` :  
  The title displayed on the Discord embed.
    ```json
    "author_name_text": "Our server's current game stats",
    ```

2. `base_api_url` :  
  The URL you use to connect to CRCON's user (private) interface.  
  If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file),  
  it should look like this :  
    ```json  
    "base_api_url": "http://123.123.123.123:8010/",  
    ```  
> [!NOTE]
> If you're using a (sub)domain to access your CRCON,  
> ie : your private interface (https port 9010) is on `https://crcon.domain.ext/`, it should look like this :  
>   ```json  
>   "base_api_url": "https://crcon.domain.ext/",  
>   ```  

3. `base_scoreboard_url` :  
  Same as the previous one, but using the public port.  
  If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file),  
  it should look like this :  
    ```json
    "base_scoreboard_url": "http://123.123.123.123:7010/",
    ```  

> [!NOTE]  
> If you're using a (sub)domain to access your CRCON,  
> ie : your public interface (https port 7011) is on `https://crcon-stats.domain.ext/`, it should look like this :  
>   ```json
>   "base_scoreboard_url": "https://crcon-stats.domain.ext/",
>   ```  

4. `webhook_urls` :  
  One (or several) Discord webhook(s) that will display the game stats.  
  It should look like this :  
    ```json
      "webhook_urls": [
        "https://discord.com/api/webhooks/..."
      ]
    ```
> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

## Increase refresh delay (optional)

You also can increase the refresh delay of the bot,  
thus avoiding it to spam your Discord channel and trigger the [Discord rate limit](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#rate-limits) :

Increase the `refresh_time_secs` to something like `300` (5 minutes) :
```json
"refresh_time_secs": 300,
```

## Restart Scorebot service

The new parameters should be enabled as soon as Scorebot rereads its configuration.

That could take a minute or so. If you don't want to wait, just stop and restart Scorebot's service in Settings / [Services](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---5_Settings---2_Services).

![image](https://github.com/user-attachments/assets/88a8212a-201a-4de2-9ca5-9b41c8517367)
