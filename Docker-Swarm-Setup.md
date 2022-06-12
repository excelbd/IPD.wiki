**Reference:** [Docker Swarm Rocks](https://dockerswarm.rocks/) for Docker, Docker Swarm, Traefik & Portainer

**Note:**
* All the commands shall be executed as sudo user
* All the commands shall be executed on the root directory

## **Install Ubuntu Server with Docker Swarm Mode**

* `//Use root user `
* `sudo su`
* `apt update && apt upgrade -y`
* `apt install openssh-server`
* `ufw allow ssh`
* `systemctl status ssh`
* `init 6`

## **Starting the docker swarm installation**


* `// add your domain`
* `export USE_HOSTNAME=docker.example.com`
* `echo $USE_HOSTNAME > /etc/hostname`
* `hostname -F /etc/hostname`
* `apt update && apt upgrade -y`
* `apt install curl`
* `curl -fsSL get.docker.com -o get-docker.sh`
* `CHANNEL=stable sh get-docker.sh`
* `rm get-docker.sh`
* `docker swarm init`
* `docker ps`
* `//Post-installation steps for Linux: Manage Docker as a non-root user`
* `sudo groupadd docker`
* `sudo usermod -aG docker $USER`
* `//Log out and log back in so that your group membership is re-evaluated.`



[Next](https://github.com/excelbd/IPD/wiki/Traefik-Setup)