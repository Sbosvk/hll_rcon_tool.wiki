🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Additional Setup / [Update or downgrade](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---3_Update-or-downgrade)
***

> [!CAUTION]
> Sometimes, update and downgrade instructions vary from standard.  
> Join the CRCON Discord and follow the [announcements](https://discord.com/channels/685692524442026020/693632529025990676) channel.  
>  
> If you are updating from an legacy (older) version, you should review the announcements in order and make any non-standard changes in order.

## 0. Enter an SSH session on your VPS

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---1_How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation#installing-crcon).  
Adapt the commands given below if necessary.

## 1. Update

### Normal (most) updates

Here we'll use `git`. If you don't want to use it, you can download the [latest release in .zip format](https://github.com/MarechJ/hll_rcon_tool/releases/latest) and install CRCON manually, but this is NOT recommended.

1. Pull the changes from github
    ```shell
    cd /root/hll_rcon_tool
    git fetch --tags
    ```
2. Check out a tagged release  
  You'll find the current version numbers to use in the `git checkout` command on the Releases [Tags](https://github.com/MarechJ/hll_rcon_tool/tags) page  
    ```shell
    git checkout v11.1.0
    ```
> [!NOTE]
> If you get `git` error messages, you have to resolve issues to be allowed to upgrade.  
> (Unless you have manually modifified files, this should never happen).  
> See this [Common issues question](Troubleshooting-&-Help-‐-Need-help-%3F-‐-Common-issues-and-their-solutions#-i-cant-update-crcon--i-get-an-error-when-i-enter-the-git-checkout-command).
3. Pull Docker images
    ```shell
    docker compose pull
    ```
4. Restart
    ```shell
    docker compose up -d --remove-orphans
    ```

## 2. Downgrade to a previous version

1. Check the available versions numbers :  
    - on Docker hub : <https://hub.docker.com/r/cericmathey/hll_rcon_tool/tags>  
    - on Github's Releases Tags page <https://github.com/MarechJ/hll_rcon_tool/tags>
2. Edit your `.env` file and change `TAGGED_VERSION` parameter value from `latest` to a specific tagged release  
  (it **must** match the release tag you've find either on Docker hub or Github):
    ```Dotenv
    TAGGED_VERSION=v11.1.0
    ```  
3. Pull Docker images
    ```shell
    docker compose pull
    ```  
4. Restart
    ```shell
    docker compose up -d --remove-orphans
    ```  