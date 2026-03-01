🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Webhooks / [Chat](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---5_Chat)
***

![image](https://github.com/user-attachments/assets/7dc0c9bd-e72b-41f1-a4d4-ba693a55f3dc)

A list of Discord webhook URLs and user/role IDs to send ALL ingame chat entries to.

⚠️ This webhook sends a *lot* of messages and may trigger [Discord's webhook rate limitation](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#rate-limits) if used with others spammy webhooks like kill/TK or automods.

> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass / Epic Games) users, as it requires keyboard inputs.

You can set as many URLs as you want, but these are updated sequentially not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

The syntax to enter users/roles IDs is a bit tricky.  
Have a look at [this](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#how-to-enter-userrole-ids-in-the-code-settings) to get an example.

### Example (CODE view)
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ],
  "allow_mentions": false
}
```