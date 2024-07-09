## Modify hosts
> [!WARNING]
> Execute the below commands in your Windows, Mac, or Linux host machine.

### Windows
```bash
# Add entries in C:\Windows\System32\drivers\etc\hosts file to resolve hostnames for IP addresses.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.5  app.ctm.sloopstash.dv app-static.ctm.sloopstash.dv
192.168.101.5  app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5  app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
```

### Mac and Linux
```bash
# Add entries in /etc/hosts file to resolve hostnames for IP addresses.
$ sudo nano /etc/hosts
```

```text
192.168.101.5  app.ctm.sloopstash.dv  app-static.ctm.sloopstash.dv
192.168.101.5  app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.5  app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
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

# Provision Docker/OCI containers for CTM stack (NodeJS, MongoDB, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm up -d
```

- DEV environment: http://app.ctm.sloopstash.dv:8001/dashboard
- QAA environment: http://app.ctm.sloopstash.qaa:8002/dashboard
- QAB environment: http://app.ctm.sloopstash.qab:8003/dashboard


## Manage environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop Docker/OCI containers of CTM stack (NodeJS, MongoDB, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm down

# Restart Docker/OCI containers of CTM stack (NodeJS, MongoDB, and Nginx) workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm restart
```

