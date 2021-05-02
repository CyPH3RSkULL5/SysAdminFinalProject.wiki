Docker - MediaWiki

Docker is an application that simplifies the process of managing application processes in containers. Containers let you run your applications in resource-isolated processes. They’re similar to virtual machines, but containers are more portable, more resource-friendly, and more dependent on the host operating system.

Docker is setup with the following configurations

## Networking
* DNS Hostname: docker-group4
* Domain: group4.local
* IP Address: 172.16.1.5
* Default Gateway: 172.16.1.2
* DNS Server: 172.16.1.12
* Alternate DNS Server: 172.16.1.13
## Setup
Go to the [Build Documentation](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation) for specific setup strategies relating to Ubuntu systems.

### Install Docker

1. First, update your existing list of packages:
`sudo apt update`
2. Next, install a few prerequisite packages which let apt use packages over HTTPS:
`sudo apt install apt-transport-https ca-certificates curl software-properties-common`
3. Then add the GPG key for the official Docker repository to your system:
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. Add the Docker repository to APT sources:
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. Next, update the package database with the Docker packages from the newly added repo:
`sudo apt update`
6. Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:
`apt-cache policy docker-ce`
7. Finally, install Docker:
`sudo apt install docker-ce`
8. Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:
`sudo systemctl status docker`
### Executing Docker Wihtout Sudo

By default, the docker command can only be run the root user or by a user in the docker group, which is automatically created during Docker’s installation process. If you attempt to run the docker command without prefixing it with sudo or without being in the docker group, you’ll get an output like this:

***

`Output`

`docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.`

`See 'docker run --help'.`

***

1. If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group:
`sudo usermod -aG docker ${USER}`
2. To apply the new group membership, log out of the server and back in, or type the following:
`su - ${USER}`
3. Confirm the user was added
`id -nG`
4. If you need to add a user to the docker group that you’re not logged in as, declare that username explicitly using:
`sudo usermod -aG docker username`

### Test Docker
Lets now do a quick test to make sure everything is installed and working correctly

`docker run hello-world`

<img width="448" alt="chrome_S2mPKZ9di6" src="https://user-images.githubusercontent.com/36571775/109908377-2abbd180-7c72-11eb-805f-bc0b7d68bd3e.png">

## Install Docker Compose



To get the docker version use command: `docker-compose --version`

## Docker Arch Linux Container

The following command will download the 1.27.4 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose:

`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Next, set the correct permissions so that the docker-compose command is executable:

sudo chmod +x /usr/local/bin/docker-compose

## Docker Web Application

1. docker run -d -P training/webapp python app.py

### Docker Networking

`docker-compose ps`

## Installing MediaWiki

Below command will download and create a new docker container called mediawiki and link local host system port 80 with container's exposed port 80.

`docker run -d --name=mediawiki -p 80:80 linuxconfig/mediawiki`

To create a new database eg. mediawiki2 enter:
`docker exec -it mediawiki mysqladmin -uadmin -ppass create mediawiki2`

Use the following linux command to update or reset MariaDB user password. The below command will set a new admin user password:
`docker exec -it mediawiki mysqladmin -uadmin -ppass password abc123`