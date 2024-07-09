## Modify hosts
> [!WARNING]
> Execute the below commands in your Windows, Mac, or Linux host machine.

### Windows
```bash
# Add entries in C:\Windows\System32\drivers\etc\hosts file to resolve hostnames for IP addresses.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.5  app.crm.sloopstash.dv app-static.crm.sloopstash.dv
192.168.101.5  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.5  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```

### Mac and Linux
```bash
# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
```

```text
192.168.101.5  app.crm.sloopstash.dv  app-static.crm.sloopstash.dv
192.168.101.5  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.5  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```


## Configure environment variables
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

```bash
# Allowed values for $ENVIRONMENT variable.
* dev
* qaa
* qab

# Store environment variables.
$ export ENVIRONMENT=dev
```


## Bootstrap environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision Docker/OCI containers for CRM stack (Python, Redis, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm up -d
```

- DEV environment: http://app.crm.sloopstash.dv:8001/dashboard
- QAA environment: http://app.crm.sloopstash.qaa:8002/dashboard
- QAB environment: http://app.crm.sloopstash.qab:8003/dashboard


## Manage environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop Docker/OCI containers of CRM stack (Python, Redis, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm down

# Restart Docker/OCI containers of CRM stack (Python, Redis, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm restart
```

