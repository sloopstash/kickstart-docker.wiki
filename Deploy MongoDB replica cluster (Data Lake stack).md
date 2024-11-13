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


## Bootstrap Data Lake stack (MongoDB replica cluster) environment
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/mongo-db/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s3 up -d
```

### MongoDB
#### Verify MongoDB replica cluster
```bash
# Access Bash shell of existing OCI container running MongoDB node 1.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-s3-mongo-db-1-1 /bin/bash

# Access MongoDB shell.
$ mongosh --port 7000

# Check status of MongoDB replica cluster.
>> rs.status();
>> exit

# Exit shell.
$ exit
```


## Manage Data Lake stack (MongoDB replica cluster) environments
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/mongo-db/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s3 down

# Restart OCI containers using Docker compose.
$ sudo docker compose -f compose/data-lake/mongo-db/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s3 restart
```

