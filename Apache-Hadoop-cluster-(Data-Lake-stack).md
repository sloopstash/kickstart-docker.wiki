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

# Provision Docker/OCI containers for Hadoop nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/hadoop/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c1 up -d
```

### Apache Hadoop
```bash
# Access Bash shell of existing Docker/OCI container running Hadoop name node.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-c1-hadoop-name-1-1 /bin/bash

# List Hadoop data nodes.
$ hdfs dfsadmin -report
```


## Manage environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop Docker/OCI containers of Hadoop nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/hadoop/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c1 down

# Restart Docker/OCI containers of Hadoop nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/hadoop/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c1 restart
```

