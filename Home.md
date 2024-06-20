## Prerequisites for Docker

 This wiki is developed for people to guide on how to use [kickstart-docker](https://github.com/sloopstash/kickstart-docker) repository. All code, configuration and technical things required to work with this repository has been available as open source at [SloopStash](https://github.com/sloopstash) github account.

> [!IMPORTANT]
> * To kickstart your journey on docker, please follow the instructions mentioned in [kickstart-linux](https://github.com/sloopstash/kickstart-linux/wiki) wiki page to install and configure the required tools.  
> * Then build and manage Linux virtual machines using Vagrant by following the instructions at [Manage-Linux-virtual-machines](https://github.com/sloopstash/kickstart-linux/wiki/Manage-Linux-virtual-machines)  .

## Download Docker starter-kit

```ruby

# Download Docker starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-docker.git /opt/kickstart-docker

# Change ownership of Docker starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-docker
```