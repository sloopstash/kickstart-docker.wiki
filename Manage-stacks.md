## Manage crm stack

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
192.168.101.5          app.crm.sloopstash.dv app-static.crm.sloopstash.dv
192.168.101.5          app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.5          app.crm.sloopstash.qab app-static.crm.sloopstash.qab

# Provision Redis, App, and Nginx Docker containers using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/DEV.env -p sloopstash-dev-crm up -d
$ sudo docker compose -f compose/crm.yml --env-file compose/QAA.env -p sloopstash-qaa-crm up -d
$ sudo docker compose -f compose/crm.yml --env-file compose/QAB.env -p sloopstash-qab-crm up -d

# If everything is fine, you can access the Nginx service of each environment by using the URLs, 
http://app.crm.sloopstash.dv:8001/dashboard,
http://app.crm.sloopstash.qaa:8002/dashboard, 
http://app.crm.sloopstash.qab:8003/dashboard.

# Stop containers using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/DEV.env -p sloopstash-dev-crm down
$ sudo docker compose -f compose/crm.yml --env-file compose/QAA.env -p sloopstash-qaa-crm down
$ sudo docker compose -f compose/crm.yml --env-file compose/QAB.env -p sloopstash-qab-crm down
```

## Manage ctm stack

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
192.168.101.5          app.ctm.sloopstash.dv  app-static.ctm.sloopstash.dv
192.168.101.5          app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5          app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab

# Provision Redis, App, and Nginx Docker containers using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/DEV.env -p sloopstash-dev-ctm up -d
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAA.env -p sloopstash-qaa-ctm up -d
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAB.env -p sloopstash-qab-ctm up -d

# If everything is fine, you can access the Nginx service of each environment by using the URLs, 
http://app.ctm.sloopstash.dv:8001/dashboard,
http://app.ctm.sloopstash.qaa:8002/dashboard, 
http://app.ctm.sloopstash.qab:8003/dashboard.

# Stop containers using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/DEV.env -p sloopstash-dev-ctm down
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAA.env -p sloopstash-qaa-ctm down
$ sudo docker compose -f compose/ctm.yml --env-file compose/QAB.env -p sloopstash-qab-ctm down
```