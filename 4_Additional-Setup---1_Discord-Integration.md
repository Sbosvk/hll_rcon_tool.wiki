🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Additional Setup / [Discord Integration]()
***

## Menu

- [General useguides for webhooks](#general-useguides-for-webhooks)
  - [Security and privacy](#security-and-privacy)
  - [Rate limits](#rate-limits)
- [Create a webhook](#create-a-webhook)
- [Find user/role IDs](#find-userrole-ids)
- [How to enter user/role IDs in the CODE view](#how-to-enter-userrole-ids-in-the-code-view)

## General useguides for Discord webhooks

### Security and privacy

Webhooks are unique links having all permissions on a Discord channel.

> [!CAUTION]
> Never share a complete webhook on a public forum or with a person you do not fully trust,  
> as, having it, anybody can post anything in your Discord channel.  
> If you want to transmit settings containing a webhook, you should redact it before doing so.

### Rate limits

Discord enforces some rules about the number or data volume the webhooks can use.  

Having all the CRCON webhook features enabled on a crowded game server will trigger Discord's rate limitation process.  
- Using CRCON <v11.4.0, your webhooks will stop functioning without any prior alert or notification.  
- Using CRCON >=v11.4.0, the messages sent to webhooks will be delayed or dropped.

The only way to confirm you're actually limited by Discord is to look into `log_even_loop_1.log`,  
where you'll see this error message repeated for each webhook sending command :
```
429 Too Many Requests (error code: 0): You are being blocked from accessing our API temporarily
due to exceeding our rate limits frequently.
Please read our docs at https://discord.com/developers/docs/topics/rate-limits
to prevent this moving forward.
```

If you've been rate limited (or if you do not want to be), you should disable some webhooks.  
Some are more useful than others, and some are way more spammy than others, too.

<table>
  <tbody>
    <tr>
      <th>Here are the ones you want to keep</th>
      <th>These ones are secondary</th>
      <th>These are only useful for debugging purposes</th>
    </tr>
      <td valign="top" nowrap>
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---1_Audit">Audit</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---2_Admin-Ping">Admin ping</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---3_Watchlist">Watchlist</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---1_Seeder-VIP-Reward">Seeder VIP Reward</a>
      </td>
      <td valign="top" nowrap>
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---4_Camera">Camera</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---5_Chat">Chat</a> (spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---6_Kill-TK">Kill/TK</a> (spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---7_Log-Line">Log Line</a> (can be spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---7_Scoreboard">Scoreboard</a> (read <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---7_Scoreboard#increase-refresh-delay-optional">this</a>)
      </td>
      <td valign="top" nowrap>
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---1_Level">Level</a> (spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---2_No-Leader">No Leader</a> (spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---3_Seeding">Seeding</a> (spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---4_No-Solo-Tank">No Solo Tank</a> (spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---6_TK-Ban-On-Connect">TK Ban On Connect</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---7_Automods---7_Name-kicks">Name Kicks</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---9_Expired-VIP">Expired VIP</a>
      </td>
    </tr>
  </tbody>
</table>

## Create a webhook

https://github.com/user-attachments/assets/99aec62f-48e7-48fb-b85a-695ffdc17c33

## Find user/role IDs

1. Enable Developer Mode in Discord User Settings.
2. Right-click on username and copy the ID.
3. Click on username, then right-click on any role and copy the ID.

https://github.com/user-attachments/assets/bb285bb0-2780-4177-bc7e-0c217d058c39

## How to enter user/role IDs in the CODE view

Some CRCON webhook features allow to ping Discord users and/or roles while sending the message.  
This is really useful if, for example, you want your admins to get a Discord notification when a player enters a trigger word (ie "@admin") in games's chat.

The syntax to enter them in CRCON's settings pages is a bit tricky.

Here's an example for the [Admin Ping Webhook](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---6_Webhooks---2_Admin-Ping) that could apply elsewhere.

Have a close look at the characters around the IDs :
- the users IDs are embraced by these `<@ ... >`  
- the roles IDs are embraced by these `<@& ... >`  
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/1115332123456354152/g-AS123456XLpy8Yr22HdkEMLwwwgip6A0GnbudDmPuXq2gdJHYgiwX1qATOxO9c37QW",
      "user_mentions": [
        "<@178752621234569456>",
        "<@178712345690123456>"
      ],
      "role_mentions": [
        "<@&1115312345699013918>",
        "<@&1115312345612345618>"
      ]
    }
  ],
  "trigger_words": [
    "@admin",
    "!admin"
  ]
}
```