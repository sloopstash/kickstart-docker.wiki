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

# Provision Docker/OCI containers for Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c2 up -d
```

### Apache Kafka
```bash
# Access Bash shell of existing Docker/OCI container running Kafka controller node.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-c2-kafka-controller-1-1 /bin/bash

# Switch to Kafka source directory.
$ cd /usr/local/lib/kafka

# Access Kafka metadata shell.
$ ./bin/kafka-metadata-shell.sh --snapshot /opt/kafka/data/__cluster_metadata-0/00000000000000000000.log

# List Kafka broker nodes.
>> ls brokers
>> exit
```


## Manage environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop Docker/OCI containers of Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c2 down

# Restart Docker/OCI containers of Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-c2 restart
```

