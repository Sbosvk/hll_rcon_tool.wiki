🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Additional Setup / [Migrate CRCON to another VPS](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---8_Migrate-CRCON-to-another-VPS)
***

# Migrate CRCON to another VPS

Here's the procedure to migrate your CRCON instance to another server.

> [!WARNING]
> Proceed at your own risk : this may lead to data loss if not done correctly.

## On your "old" VPS

### 1. Login to SSH

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---1_How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation#installing-crcon).  
Adapt the commands given below if necessary.

### 2. Stop CRCON

Stop the CRCON instance to ensure there is no data getting in/out the Postgres database.
```shell
cd /root/hll_rcon_tool
docker compose down
```

### 3. Create an archive of CRCON folder

```shell
tar -czvf crcon.tar.gz /root/hll_rcon_tool
```

> [!WARNING]
> You can choose to send the whole `hll_rcon_tool` uncompressed folder to a new computer.  
> You may face file permissions issues **if the files are stored on a Windows computer** while transiting.  
> Some of them will loose the "execution" bit, leading to a non-working CRCON.  
> To fix it, you'll have to execute `chmod` commands ont the "new" VPS on transferred files :
> ```shell
> chmod +x /root/hll_rcon_tool/entrypoint.sh
> chmod +x /root/hll_rcon_tool/manage.py
> chmod +x /root/hll_rcon_tool/rcongui/entrypoint.sh
> chmod +x /root/hll_rcon_tool/rconweb/manage.py
> ```

### 4. Transfer archive via SCP

Transfer the `crcon.tar.gz` file using SCP to the new server.

Replace `user` and `new_server_ip` with your "new" VPS root credentials.

```shell
scp crcon.tar.gz user@new_server_ip:/root
```
You'll get a password prompt.  
Enter the "root" user's password (it won't display for security reasons), then press the [Enter] key.

(Optional) delete the archive
```shell
rm crcon.tar.gz
```

## On your "new" VPS

### 5. Login to SSH

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---1_How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation#installing-crcon).  
Adapt the commands given below if necessary.

### 6. Check software requirements

You must have Docker and the Docker `compose` plugin installed.

Follow the [Software requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---2_Requirements#software-requirements) instructions on the installation manual.

### 7. Extract archive

Enter the `/root` folder and extract the archive
```shell
cd /root
tar -xvf crcon.tar.gz
```

(Optional) delete the extracted archive
```shell
rm crcon.tar.gz
```

### 8. Start CRCON

Enter the `hll_rcon_tool` folder and launch CRCON.
```shell
cd hll_rcon_tool
docker compose up -d
```

### 9. Change the `server_url` parameter in CRCON's settings

Enter your new VPS IP in CRCON's settings, as described in the [installation](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation#5-csrf-setup) guide.

### 10 (optional). Change urls in Scorebot config

Enter your new VPS IP in [Scorebot's settings](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---6_Scorebot) :
- `base_api_url`
- `base_scoreboard_url`

### 11. Restart CRCON

```shell
docker compose down
docker compose up -d
```