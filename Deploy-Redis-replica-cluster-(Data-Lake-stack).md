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


## Bootstrap Redis Cluster environment
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/redis/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-redis-cluster up -d
```


### Redis
#### Verify Redis replica cluster
```bash
# Access the Bash shell of an existing Redis container (e.g., redis-node-1).
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-redis-cluster-redis-1-1 /bin/bash

# Access Redis CLI to interact with Redis.
$ redis-cli -p 3000

# Check the Redis cluster nodes.
> cluster nodes
> exit

# Exit the container shell.
$ exit
```


## Manage Data Lake stack (Redis replica cluster) environments
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/redis/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-redis-cluster down

# Restart OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/redis/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-redis-cluster restart
```
