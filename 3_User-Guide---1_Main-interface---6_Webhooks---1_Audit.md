🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Webhooks / [Audit](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---1_Audit)
***

![image](https://github.com/user-attachments/assets/0951c2f6-0d02-46eb-8185-64b7aad3020e)

A list of Discord webhooks URLs to send audit messages to.

> [!NOTE]
> If you don't know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

It's recommended to set this, so that kicks, bans, map changes, etc. will be shown in Discord.

You can set as many URLs as you want, but these are updated sequentially, not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

### Example (CODE view)
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ]
}
```