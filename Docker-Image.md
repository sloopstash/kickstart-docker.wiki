> [!IMPORTANT]
Execute below instructions in [Linux VM machine](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines) with [Docker](https://github.com/sloopstash/kickstart-docker/wiki).

## Docker Hub
>Check docker images in [SloopStash Docker Hub](https://hub.docker.com/u/sloopstash).
 
#### OS Image
```bash
# Configure environment variables  
# Allowed values for $OS_NAME and $VERSION variable.

| $OS_NAME           | $VERSION |
|--------------------|----------|
| centos-linux-7     | v1.1.1   |
| ubuntu-linux-18-04 | v1.1.1   |
| ubuntu-linux-22-04 | v1.1.1   |
| amazon-linux-2     | v1.1.1   |
| rocky-linux-8      | v1.1.1   |
| rocky-linux-9      | v1.1.1   |
| alma-linux-8       | v1.1.1   |
| alma-linux-9       | v1.1.1   |

# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Store environment variables.
$ export OS_NAME=amazon-linux-2
$ export VERSION=v1.1.1  

# Pull Docker image from registry (https://hub.docker.com).
$ sudo docker image pull sloopstash/$OS_NAME:$VERSION --platform linux/amd64

# Start interactive container using sloopstash Docker image.
$ sudo docker container run -t -i --rm sloopstash/$OS_NAME:$VERSION /bin/bash
```

#### Workload Image
```bash
# Configure environment variables  
# Allowed values for $WORKLOAD and $VERSION variable.

| $WORKLOAD | $VERSION |
|-----------|----------|
| hadoop    | v2.10.1  |
| kafka     | v3.2.1   |
| nginx     | v1.14.0  |
| python    | v2.7     |
| redis     | v4.0.9   |

# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Store environment variables.
$ export WORKLOAD=nginx 
$ export VERSION=v1.14.0  

# Pull Docker image from registry (https://hub.docker.com).
$ sudo docker image pull sloopstash/$WORKLOAD:$VERSION --platform linux/amd64

# Start interactive container using sloopstash Docker image.
$ sudo docker container run -t -i --rm sloopstash/$WORKLOAD:$VERSION /bin/bash

```

## Automate build of Docker images

```bash
# Configure environment variables  
# Allowed values for $OS_NAME variable.
* amazon-linux-2

# Allowed values for $WORKLOAD and $VERSION variable.

| $WORKLOAD     | $VERSION | $VERSION |
|---------------|----------|----------|
| ansible       | 9.1.0    |          |
| base          | 1.1.1    |          |
| chef          | 18.3.0   |          |
| elasticsearch | 8.10.3   |          |
| hadoop        | 2.10.1   |          |
| kafka         | 3.2.1    |          |
| mongo-db      | 4.4.4    | 7.0.2    |
| nginx         | 1.14.0   | 1.24.0   |
| node-js       | 14.16.0  | 17.7.1   |
| php           | 8.3.3    |          |
| python        | 2.7      | 3.12.0   |
| redis         | 4.0.9    | 7.2.1    |

# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Store environment variables.
$ export OS_NAME=amazon-linux-2
$ export WORKLOAD=nginx
$ export VERSION=1.14.0

# Build Docker image for using Dockerfile.
$ sudo docker image build -t sloopstash/$WORKLOAD:$VERSION -f image/$WORKLOAD/$VERSION/$OS_NAME.dockerfile image/$WORKLOAD/$VERSION/context

# Start interactive container using sloopstash Docker image.
$ sudo docker container run -t -i --rm sloopstash/$WORKLOAD:$VERSION /bin/bash
```