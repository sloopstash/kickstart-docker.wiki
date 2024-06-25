
> [!IMPORTANT]
> >Execute below instructions in [Linux VM machine](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines) with [Docker](https://github.com/sloopstash/kickstart-docker/wiki).

## Bootstrap Environment

```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision Apache Kafka Docker containers using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/DEV.env -p sloopstash-dev-data-lake up -d
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/QAA.env -p sloopstash-qaa-data-lake up -d
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/QAB.env -p sloopstash-qab-data-lake up -d
```

## Manage Environment

```bash
# Check existing Docker containers
$ sudo docker container ls

# Access Bash shell of existing Controller Docker container and follow similar steps in other environments controller-1 container. 
$ sudo docker container exec -ti sloopstash-dev-data-lake-kafka-controller-1-1 /bin/bash
$ cd /usr/local/lib/kafka
$ ./bin/kafka-metadata-shell.sh --snapshot /opt/kafka/data/__cluster_metadata-0/00000000000000000000.log
$ ls
$ cat brokers/4/registration
$ cat brokers/5/registration
$ cat brokers/6/registration
$ cat metadataQuorum/leader
$ exit

# Access Bash shell of existing Broker Docker container and also follow similar steps in other environments broker-1 container. 
$ sudo docker container exec -ti sloopstash-dev-data-lake-kafka-broker-1-1 /bin/bash
$ cd /usr/local/lib/kafka
$ ./bin/kafka-topics.sh --create --topic activity-tracking --if-not-exists --partitions 3 --replication-factor 2 --bootstrap-server 0.0.0.0:9092
$ ./bin/kafka-console-producer.sh --topic activity-tracking --bootstrap-server 0.0.0.0:9092
$ ./bin/kafka-console-consumer.sh --topic activity-tracking --from-beginning --bootstrap-server 0.0.0.0:9092
$ exit

# Stop containers using Docker compose.
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/DEV.env -p sloopstash-dev-data-lake down
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/QAA.env -p sloopstash-qaa-data-lake down
$ sudo docker compose -f compose/data-lake/kafka/main.yml --env-file compose/QAB.env -p sloopstash-qab-data-lake down

# Delete volumes and network.
$ sudo docker volume prune -a
```

