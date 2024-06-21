## Prerequisites for Docker

 This wiki is developed for people to guide on how to use [kickstart-docker](https://github.com/sloopstash/kickstart-docker) repository. All code, configuration and technical things required to work with this repository has been available as open source at [SloopStash](https://github.com/sloopstash) github account.

> [!IMPORTANT]
> * To kickstart your journey on docker, please follow the instructions mentioned in [kickstart-linux](https://github.com/sloopstash/kickstart-linux/wiki) wiki page to install and configure the required tools.  
> * Then build and manage Linux virtual machines using Vagrant by following the instructions at [Manage-Linux-virtual-machines](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines).

## Install Docker

- [Ubuntu Linux 18.04 desktop machine](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-docker-on-linux-ubuntu-18-04-desktop-machine)


## Modify Docker daemon configuration
```ruby
# Modify Docker daemon configuration.
$ sudo nano /etc/docker/daemon.json
{
  "hosts": [
    "tcp://0.0.0.0:2375",
    "unix:///var/run/docker.sock"
  ],
  "containerd": "/run/containerd/containerd.sock",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  }
}
```
## Apply configuration changes to Docker
```ruby
# Override Docker service configuration in Systemd.
$ sudo mkdir /etc/systemd/system/docker.service.d
$ sudo nano /etc/systemd/system/docker.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd

# Reload Systemd service.
$ sudo systemctl daemon-reload

# Apply configuration changes to Docker service by restarting it.
$ sudo systemctl restart docker.service
```
## Download Docker starter-kit

```ruby

# Download Docker starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-docker.git /opt/kickstart-docker

# Change ownership of Docker starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-docker
```
## Container (OCI) image
- [SloopStash Docker Hub](https://hub.docker.com/u/sloopstash)

### Use Docker image from SloopStash Docker Hub
```bash
# Configure environment variables
# Allowed values for $WORKLOAD and $VERSION variable.

| $IMAGE_NAME        | $VERSION |
|--------------------|----------|
| centos-linux-7     | v1.1.1   |
| ubuntu-linux-18-04 | v1.1.1   |
| ubuntu-linux-22-04 | v1.1.1   |
| hadoop             | v2.10.1  |
| kafka              | v3.2.1   |
| nginx              | v1.14.0  |
| python             | v2.7     |
| redis              | v4.0.9   |
| amazon-linux-2     | v1.1.1   |
| rocky-linux-8      | v1.1.1   |
| rocky-linux-9      | v1.1.1   |
| alma-linux-8       | v1.1.1   |
| alma-linux-9       | v1.1.1   |

# Store environment variables.
$ export IMAGE_NAME=amazon-linux-2
$ export $VERSION=1.14.0

# Pull Docker image from registry (https://hub.docker.com).
$ sudo docker image pull sloopstash/$IMAGE_NAME:$VERSION --platform linux/amd64
```

### Automate build of Docker images using Dockerfile at kickstart-docker repository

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

# Store environment variables.
$ export OS_NAME=amazon-linux-2
$ export WORKLOAD=nginx
$ export $VERSION=1.14.0

# Build Docker image for using Dockerfile.
$ sudo docker image build -t sloopstash/$WORKLOAD:v4.0.9 -f image/$WORKLOAD/$VERSION/OS_NAME.dockerfile image/$WORKLOAD/$VERSION/context

```