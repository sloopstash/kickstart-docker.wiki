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
> [!WARNING]
> Atleast 2 GB RAM is required in the Linux machine to avoid JVM memory pressure while running this 6-node Kafka cluster.

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision Docker/OCI containers for Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s2 up -d
```

### Apache Kafka
#### Verify Kafka cluster
```bash
# Access Bash shell of existing Docker/OCI container running Kafka controller node 1.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-s2-kafka-controller-1-1 /bin/bash

# Switch to Kafka source directory.
$ cd /usr/local/lib/kafka

# Access Kafka metadata shell.
$ ./bin/kafka-metadata-shell.sh --snapshot /opt/kafka/data/__cluster_metadata-0/00000000000000000000.log

# List Kafka broker nodes.
>> ls brokers
>> exit

# Exit shell.
$ exit
```

#### Create Kafka topic
```bash
# Access Bash shell of existing Docker/OCI container running Kafka broker node 1.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-s2-kafka-broker-1-1 /bin/bash

# Switch to Kafka source directory.
$ cd /usr/local/lib/kafka

# Create Kafka topic.
$ ./bin/kafka-topics.sh --create --topic sloopengine-product-update --if-not-exists --partitions 3 --replication-factor 2 --bootstrap-server 0.0.0.0:9092

# Exit shell.
$ exit
```

#### Write or publish message to Kafka topic
```bash
# Access Bash shell of existing Docker/OCI container running Kafka broker node 2.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-s2-kafka-broker-2-1 /bin/bash

# Switch to Kafka source directory.
$ cd /usr/local/lib/kafka

# Write or publish message to Kafka topic.
$ ./bin/kafka-console-producer.sh --topic sloopengine-product-update --bootstrap-server 0.0.0.0:9092
> SloopEngine IDE v2.1.4 has been released.
> SloopEngine IDE protects your source code from developers.

# Exit shell.
$ exit
```

#### Read or stream message from Kafka topic
```bash
# Access Bash shell of existing Docker/OCI container running Kafka broker node 3.
$ sudo docker container exec -ti sloopstash-${ENVIRONMENT}-data-lake-s2-kafka-broker-3-1 /bin/bash

# Switch to Kafka source directory.
$ cd /usr/local/lib/kafka

# Read or stream message from Kafka topic.
$ ./bin/kafka-console-consumer.sh --topic sloopengine-product-update --from-beginning --bootstrap-server 0.0.0.0:9092

# Exit shell.
$ exit
```


## Manage environment
> [!IMPORTANT]
> Execute the below commands inside a Linux machine.

### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop Docker/OCI containers of Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s2 down

# Restart Docker/OCI containers of Kafka nodes using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-data-lake-s2 restart
```

