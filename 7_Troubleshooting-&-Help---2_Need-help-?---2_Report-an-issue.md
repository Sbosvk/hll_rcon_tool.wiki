🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Troubleshooting & Help / Need help ? / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Troubleshooting-&-Help-‐-Need-help-%3F-‐-Report-an-issue)
***

### Please respect peoples time and energy and at least attempt to solve your problem by searching this Wiki / CRCON's Discord / Google first

- Did you have a look at [Common issues and their solutions](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---2_Need-help-%3F---1_Common-issues-and-their-solutions) ?
- Did you search for this issue in CRCON's Discord (its link is on the [Home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) page) ?
- Did you search for this issue in Google ?

***

If you didn't find any relevant information, ask for help on the [tech-support channel](https://discord.com/channels/685692524442026020/685695097349734469).

> [!IMPORTANT]  
> ### Please refrain from contacting people in private messages  
> - This person may not be available  
> - Getting an answer to your question on a public channel may help other users in the future

***

### Try to explain what is the issue, giving details about the way to reproduce it.

Have these informations handy :

> [!TIP]  
> You can use a [third-party tool](https://github.com/ElGuillermo/HLL_CRCON_diagnose) to automatically gather all these technical infos.

- Your machine specs (CPU, RAM, storage)
- Your operating system (Windows, Linux, etc) details
- CRCON install method (either `git clone` or zip)
- `/root/hll_rcon_tool/.env` file  
  ⚠️ this one contains private data, such as passwords :  
  only share it with a person you fully trust, or delete the passwords before sharing.
- `/root/hll_rcon_tool/compose.yaml` file
- `docker ps` command output
- `cd /root/hll_rcon_tool && git status` command output
- Docker logs :  
  ⚠️ Some of these logs contain private data, such as passwords :  
  only share their content with a person you fully trust, or delete the passwords before sharing.
  - either all containers logs :  
    `cd /root/hll_rcon_tool && docker compose logs -n 200` command output  
  - either a single container log :  
    `cd /root/hll_rcon_tool && docker compose logs backend_1 --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs frontend_1 --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs maintenance --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs postgres --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs redis --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs supervisor_1 --tail 200`  
    `cd /root/hll_rcon_tool && docker compose logs webhook_service --tail 200`  
- Any relevant CRCON log files (in `/root/hll_rcon_tool/logs`)

> [!NOTE]  
> You can share files contents and logs using a paste bin such as https://privatebin.net/