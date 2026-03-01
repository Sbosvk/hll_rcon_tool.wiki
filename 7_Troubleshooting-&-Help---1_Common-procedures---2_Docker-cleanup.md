🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / Troubleshooting & Help / Common procedures / [Docker cleanup](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---2_Docker-cleanup)
***

CRCON uses [Docker](https://docs.docker.com/get-started/docker-overview/) to bring its own complete working environment, so you don't have to worry about installing or maintaining anything it needs ([Python](https://www.python.org/), [PostgreSQL](https://www.postgresql.org/), [Redis](https://redis.io/), [Django](https://www.djangoproject.com/), [Nginx](http://nginx.org/), etc) to run it on your machine.

Distributing an application using Docker relies on "images" files.  
For each new release of CRCON, we ask you to "pull" (download) new versions of these on your machine.

You may also have [built](https://github.com/MarechJ/hll_rcon_tool/wiki/6_Developer-Guides---3_Building-your-own-Docker-images) some local Docker images if you're using [custom scripts](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---4_Community-Tools) or code in CRCON.

As time passes, Docker's data folder can get quite large, mostly being filled with obsoleted images, containers, or build cache you'll never use again.

Here's a procedure you can apply to clean Docker's data folders.  

> [!WARNING]
> This maintenance procedure will DELETE unused and unlinked Docker datafiles.  
> You can't really loose anything important, as this won't affect your CRCON database or config files.  
> Still, you'll be advised to always have a fresh [backup of a known-to-be-working CRCON install](https://github.com/MarechJ/hll_rcon_tool/wiki/4_Additional-Setup---5_Manual-backup).
>  
> If you're using Docker to run other things than CRCON,  
> make sure to have a known-to-be-working backup for each of them.

## 0. Enter an SSH session on your VPS

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---1_Common-procedures---1_How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/2_Getting-Started---2_Installation---3_Installation#installing-crcon).  
Adapt the commands given below if necessary.

## 1. Make sure CRCON is up and running

This isn't mandatory, but will prevent the deletion of any container, image, volume or network CRCON is actually using.  
If CRCON isn't up at the moment you're asking Docker to clean itself, you may loose files that will have to be recreated on the next CRCON start.

Check if CRCON Docker containers are up and running :
```shell
cd /root/hll_rcon_tool
docker compose ps
```
You should get something like this :
![image](https://github.com/user-attachments/assets/2b822674-85cb-4a96-8848-426020ffeb54)

If CRCON or one of its containers isn't up, try to restart :
```shell
docker compose up -d --remove-orphans
```

If CRCON or one of its containers still isn't up, look for help in [Common issues and their solutions](https://github.com/MarechJ/hll_rcon_tool/wiki/7_Troubleshooting-%26-Help---2_Need-help-%3F---1_Common-issues-and-their-solutions).

## 2. Ask Docker to clean its data folders

Reference : <https://docs.docker.com/reference/cli/docker/system/prune/>

```shell
docker system prune -a -f --volumes
```
It will display volumes, images, build cache, etc names as they're deleted.  

At the end, you'll get a report telling you how many storage space has been freed.  
If you're using CRCON since a long time, this can be counted in GBs !

> [!NOTE]
> If you're building your own CRCON images, the next building process will take some time, as all the cached building data has been deleted and have to be recreated.

