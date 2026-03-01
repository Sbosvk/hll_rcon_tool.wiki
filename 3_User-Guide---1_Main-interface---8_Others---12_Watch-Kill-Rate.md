🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / Watch Kill Rate
***

![image](https://github.com/user-attachments/assets/b04b5358-0efc-4c01-b8e1-9552feafd60a)

This feature will help game admins to detect potential cheaters on the game server.

It will observe the kill-per-minute score of all the players and report in a Discord channel those who get "too much" kills.

## Configuration

If you want to enable it, there is only 1 mandatory setting you have to configure :

### In VISUAL mode

1. Webhooks :  
  One (or several) Discord webhook(s) to the channel where the suspected players will be reported.  
  ![image](https://github.com/user-attachments/assets/2bda6885-5868-41b7-857d-441f09e8c43b)

> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#create-a-webhook).

### In CODE mode

1. `webhooks` :  
  One (or several) Discord webhook(s) that will display the game stats.  
  It should look like this :  
    ```json
      "webhooks": [
        {
          "url": "https://discord.com/api/webhooks/...",
          "user_mentions": [],
          "role_mentions": []
        }
      ]
    ```  

You can define Discord users and/or roles to be pinged when a new message is posted on the channel :  
```json
  "webhooks": [
    {
      "url": "https://discord.com/api/webhooks/...",
      "user_mentions": [
        "<@1234...>"
      ],
      "role_mentions": [
        "<@&1234...>"
      ]
    }
  ]
```

The syntax to enter users/roles IDs is a bit tricky.  
Have a look at [this](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---1_Discord-Integration#how-to-enter-userrole-ids-in-the-code-view) to get an example.

