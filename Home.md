> [!TIP] 
>> If you have a host machine other than Linux operating system, then you execute below instructions in [Linux VM machine](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines).

## Install Docker

- [Linux (Debian)](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-docker-on-linux-ubuntu-18-04-desktop-machine)
- [Linux (RPM)](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-install-docker-on-linux-centos-7-server-machine)


## Download Docker starter-kit

```bash
# Download Docker starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-docker.git /opt/kickstart-docker

# Change ownership of Docker starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-docker
```


## Install Docker compose

```bash
# Install Docker compose package from repository.
$ sudo apt install docker-compose-plugin

# Check Docker compose version.
$ sudo docker compose version
```