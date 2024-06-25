## Modify Host

#### Windows 10/11  
 
```bash
# Add entries in C:\Windows\System32\drivers\etc\hosts file to resolve hostnames for IP addresses.
$ notepad C:\Windows\System32\drivers\etc\hosts
192.168.101.5          app.ctm.sloopstash.dv  app-static.ctm.sloopstash.dv
192.168.101.5          app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5          app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
```

#### Mac

```bash    
# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
192.168.101.5          app.ctm.sloopstash.dv  app-static.ctm.sloopstash.dv
192.168.101.5          app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5          app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
```

#### Ubuntu Linux

```bash
# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
192.168.101.5          app.ctm.sloopstash.dv  app-static.ctm.sloopstash.dv
192.168.101.5          app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5          app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
```

> [!IMPORTANT]
> >Execute below instructions in [Linux VM machine](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines) with [Docker](https://github.com/sloopstash/kickstart-docker/wiki).

## Bootstrap Environment

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision Redis, App, and Nginx Docker containers using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/DEV.env -p sloopstash-dev-ctm up -d
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAA.env -p sloopstash-qaa-ctm up -d
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAB.env -p sloopstash-qab-ctm up -d
```
## Manage Environment

```bash
# Access Bash shell of existing Docker container
$ sudo docker container ls
$ sudo docker container exec -ti sloopstash-dev-ctm-mongo-db-1 /bin/bash
$ ps -ef
$ exit

# If everything is fine, you can access the Nginx service of each environment by using the URLs, 
http://app.ctm.sloopstash.dv:9001/dashboard,
http://app.ctm.sloopstash.qaa:9002/dashboard, 
http://app.ctm.sloopstash.qab:9003/dashboard.

# Stop containers using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/DEV.env -p sloopstash-dev-ctm down
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAA.env -p sloopstash-qaa-ctm down
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAB.env -p sloopstash-qab-ctm down

# Delete volumes and network.
$ sudo docker volume prune -a
```

