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
- [SloopStash Dockerhub](https://hub.docker.com/u/sloopstash)