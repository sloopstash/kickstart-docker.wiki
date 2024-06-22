## Manage crm stack

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Download sample CRM app from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-flask.git /opt/sloopstash-crm-app

# Change ownership of sample CRM app directory.
$ sudo chown -R $USER:$USER /opt/sloopstash-crm-app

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