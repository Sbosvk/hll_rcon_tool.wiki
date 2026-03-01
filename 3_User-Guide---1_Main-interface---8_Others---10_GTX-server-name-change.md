🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [GTX server name change](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---10_GTX-server-name-change)
***

![image](https://github.com/user-attachments/assets/a1667ff7-f4d0-4604-86a6-179a5ced505d)

If you're using [GTX](https://gtxgaming.co.uk) as your game server provider (GSP), you can change your server name within CRCON.

The new server's name will only be seen after the next map start.

You have to set some informations in two distinct places.

## Configuration file (.env)

You have to give your SFTP username and password, as provided by GTX on the "Services" control panel.
```
GTX_SERVER_NAME_CHANGE_USERNAME=
GTX_SERVER_NAME_CHANGE_PASSWORD=
```

Once done, restart the CRCON Docker containers :  
```shell
cd /root/hll_rcon_tool
docker compose down
docker compose up -d --remove-orphans
```

## GTX Server Name Change (CODE view)

You have to give your game server IP and the SFTP port, as provided by GTX on the "Services" control panel.
```json
{
  "ip": "123.123.123.123",
  "port": 8822
}
```