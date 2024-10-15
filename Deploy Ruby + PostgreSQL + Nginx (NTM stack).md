## Modify hosts
### Windows
```bash
# Modify hosts configuration.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.6  app.ntm.sloopstash.dv app-static.ntm.sloopstash.dv
192.168.101.6  app.ntm.sloopstash.qaa app-static.ntm.sloopstash.qaa
192.168.101.6  app.ntm.sloopstash.qab app-static.ntm.sloopstash.qab
```

### Mac and Linux
```bash
# Modify hosts configuration.
$ sudo nano /etc/hosts
```

```text
192.168.101.6  app.ntm.sloopstash.dv  app-static.ntm.sloopstash.dv
192.168.101.6  app.ntm.sloopstash.qaa app-static.ntm.sloopstash.qaa
192.168.101.6  app.ntm.sloopstash.qab app-static.ntm.sloopstash.qab
```


## Configure environment variables
### Supported environment variables
```ini
# Allowed values for $ENVIRONMENT variable.
* dev
* qaa
* qab
```

### Set environment variables
```bash
# Store environment variables.
$ export ENVIRONMENT=dev
```


## Bootstrap NTM stack environment
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision OCI containers using Docker compose.
$ sudo docker compose -f compose/ntm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ntm up -d
```

- DEV environment: http://app.ntm.sloopstash.dv:8001/dashboard
- QAA environment: http://app.ntm.sloopstash.qaa:8002/dashboard
- QAB environment: http://app.ntm.sloopstash.qab:8003/dashboard


## Manage NTM stack environments
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop OCI containers using Docker compose.
$ sudo docker compose -f compose/ntm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ntm down

# Restart OCI containers using Docker compose.
$ sudo docker compose -f compose/ntm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ntm restart
```

