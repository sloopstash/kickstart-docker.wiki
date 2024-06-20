
This wiki is developed for people to guide on how to use [kickstart-docker](https://github.com/sloopstash/kickstart-docker) repository. All code, configuration and technical things required to work with this repository has been available as open source under name [@sloopstash](https://github.com/sloopstash).

## 
New to the Sloopstash repository? Follow the instructions [here](https://github.com/sloopstash/kickstart-linux/wiki) to install and configure the tools required for creating and managing Linux virtual machines.
Please follow the instructions mentioned below to install and configure the tools required for creating and managing Linux virtual machines.

## Download Docker starter-kit
### Windows
```bash
# Download Linux starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ chown -R $USER:$USER /opt/kickstart-linux
```

### Mac
```bash
# Install Git.
$ brew install git

# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-linux
```

### Linux
```bash
# Install Git.
$ sudo apt install git

# Download Linux starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-linux.git /opt/kickstart-linux

# Change ownership of Linux starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-linux
```
