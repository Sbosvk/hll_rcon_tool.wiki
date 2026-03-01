🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Expired VIP](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---9_Expired-VIP)
***

![image](https://github.com/user-attachments/assets/b9625982-aa84-4b6a-bf85-54c0a2646856)

This feature removes VIP from players when their expiration date is less than the present time.  
Regardless of whether or not you add an expiration date to a player, for VIP to be removed, this feature must be turned on and the service running.

## Parameters (CODE view)

### Enabled
Either `true`or `false`  
```json
  "enabled": true,
```

## Interval Minutes
The number of minutes between checking for expired VIPs to prune.  
```json
  "interval_minutes": 60,
```

## "discord_webhook_url"
Discord webhook URL where audit logs should be sent.  

> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

Default : `null`
```json
  "discord_webhook_url": null,
```
With a webhook :
```json
  "discord_webhook_url": "https://discord.com/api/webhooks/...",
```