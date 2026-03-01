🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Getting Started / [Requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---2_Requirements)
***

## Menu
- [Minimum skills](#minimum-skills)
- [Install it on a VPS, not on your home PC](#install-it-on-a-vps-not-on-your-home-pc)
- [Hardware](#hardware-requirements)  
- [Software](#software-requirements)  
  - (optional) [git](#1-git)  
  - [Docker Engine](#2-docker-engine)  
  - [Compose plugin for Docker](#3-compose-plugin-for-docker)
  - (optional) [Any text editor that supports syntax highlighting](#4-any-text-editor-that-supports-syntax-highlighting)

***

## Minimum skills

*"I don't know anything about VPS, Linux, console commands, coding and such..."*

Relax :
- You'll only need *very limited* shell skills. Every step is explained in detail, with examples.
- A ***lot*** of usual CRCON related questions have already found an answer on the CRCON's Discord.
- Most usual Linux commands/error messages can be Googled.

## Install it on a VPS, not on your home PC

CRCON is designed to run permanently (24/7) as a website, being accessible on the Internet for your players (to access public stats) and game server admins (to manage the games).

Why is it designed this way :

- Your users only need a web browser to access CRCON ;
- You don't have to give access to the game server's provider services or RCON password  
(you should never give these, as any admin action taken outside CRCON won't be logged) ;
- It provides a centralized database for game server data (logs, etc.) ;
- It allows to keep a record/log of all admin actions.

So, we strongly suggest you **rent a (cheap) VPS to host your CRCON** !

If you still decide to install it on a home computer, keep in mind you'll have to :  
- run your computer 24/7  
*Think about noisy fans, hardware maintenance and electricity bills.  
Sum it up : renting a low-end VPS will be cheaper* ;
- open your home internet access and let people connect to your computer.  
*This requires real network management knowledge and could lead to security risks.*

## Hardware requirements

| Game servers<br />to manage | VPS<br />CPU (threads) | VPS<br />RAM (GB) | VPS<br />Storage (GB) |
| --- | --- | --- | --- |
| 1 | min : 2<br />**reco : 4** | min : 6<br />**reco : 6** | min : 50 |
| 2 | min : 4<br />**reco : 6** | min : 8<br />**reco : 10** | min : 90 |
| 3 | min : 6<br />**reco : 8** | min : 12<br />**reco : 14** | min : 130 |
| 4 | min : 8<br />**reco : 10** | min : 16<br />**reco : 18** | min : 170 |
| 5 | min : 10<br />**reco : 12** | min : 20<br />**reco : 22** | min : 210 |
| +1 | +2 | +4 | +40 |

These values are a bit on the high side : "Better safe than sorry" ;)

### Regarding CPU :  

CRCON mainly uses Python, that is known for not being multithreaded.  
To circumvent this, we use several Python instances to parallelize some processes.  
Some features (searches in logs, automoderation tools) are pretty CPU hungry and can degrade user experience, or even delay some commands results, if there's not enough CPU power to feed them.

### Regarding RAM :  

A CRCON that manages only one game server *can* run on a VPS having only 4GB RAM, but you'll have to disable some features (automods, livestats, etc) to avoid experiencing slowdowns.  
As VPS plans rarely are upgradable, you'll be forced to [migrate](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---8_Migrate-CRCON-to-another-VPS) to another (beefier) one if you intend to use all the features, manage another game server or add third-party custom CRCON plugins.

### Regarding storage :  

The CRCON database of a game server where 95+ players connect for 10 hours per day may grow up to 20 GB in a year.  
There is [a way to shrink it](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---3_Reduce-database-size), but it implies losing some data (server logs).  
So :
- Aim for some comfy (150+ GB) storage, as this isn't the most costly option in VPS plans.  
- If you have the choice between "HDD" and "SSD" drives, prefer "SSD" (or even better : NVMe).  
  Slower HDDs drives should now only be used for *very* large storage needs (thousands of GBs).

> [!TIP]  
> - Some VPS providers rent plans that suit a one-game-server needs for ~$8-15/month.  
> - If you're unfamiliar with Linux, pick a VPS plan using a popular distribution, like [Debian](https://www.debian.org/) (prefered) or [Ubuntu server](https://ubuntu.com/server).  
> - Some VPS providers offer free installation of linux distributions in which Docker is already activated.  

## Software requirements

You can install CRCON on any operating system/architecture that is able to run [Docker engine](https://docs.docker.com/engine/) and Docker [Compose](https://docs.docker.com/compose/) plugin.  

Unless you have a really good reason not to do so, **you should use Linux**.  
This will ensure better tech support when you'll search for help on Google,  
as Docker and CRCON userbases are very scarce on Windows.  
If you *really* need to run it on Windows and have no other option, try using [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).

> [!NOTE]
> We provide pre-built Docker images for `linux/amd64` and `linux/arm64`.  
If you use a different operating system or architecture, you will need to [build your own images](https://github.com/MarechJ/hll_rcon_tool/wiki/6_Developer-Guides---3_Building-your-own-Docker-images).

Let's verify you've got what CRCON needs.

### 0. Login to your VPS server via SSH

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---1_How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

### 1. git

(optional but highly recommended)  
Website : <https://git-scm.com/>

> [!WARNING]  
> If you don't use `git` :  
> - You'll have to download the [latest release in .zip format](https://github.com/MarechJ/hll_rcon_tool/releases/latest) and install CRCON manually.  
> - You won't be able to update CRCON as easily as with `git`.

Check if `git` is installed :  

```shell
git version
```  

You should get a reply like `git version 2.34.1`
  
If not : install `git` :  

```shell
apt install git-all
```

### 2. Docker Engine

(Community edition) : <https://docs.docker.com/engine/install/>  

> [!WARNING]
> You can also try to use [Docker Desktop](https://www.docker.com/products/docker-desktop/), but you may encounter issues with nested virtualization, depending on your computer/server/VPS.

Check if `Docker engine` is installed :  

```shell
docker version
```  

You should get a (multiline) reply like `Client: Docker Engine - Community - Version 26.1.0...`
  
If not : install `Docker` following the instructions on :  
[https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)

### 3. Compose plugin for Docker

Source : <https://docs.docker.com/compose/>  
  
> [!CAUTION]
> This is not the same as the standalone tool named `docker-compose`.  
> `docker-compose` has been deprecated in july 2023.  
> Errors **WILL** occur if you try to use it.
  
Check if Docker `Compose` plugin is installed :  

```shell
docker compose version
```  

You should get a reply like `Docker Compose version v2.26.1`
  
If not : install the Docker `Compose` plugin :  

```shell
apt install docker-compose-plugin
```

### 4. Any text editor that supports syntax highlighting

(optional but highly recommended)

The instructions given in the [Installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation) use `nano`, which is a tiny "text only" editor that can be difficult to work with.

You (really) should try [Visual Studio Code](https://code.visualstudio.com/) :  
- it's free.  
- available on Windows, macOS and Linux.
- allows you to [remotely edit files over SSH](https://code.visualstudio.com/docs/remote/ssh) which is very handy when editing files on your VPS.  
- has a [built in SSH terminal](https://code.visualstudio.com/docs/terminal/getting-started), in which you can enter any command to be executed on the VPS.