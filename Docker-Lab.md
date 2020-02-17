# Docker Lab

***

## Ubuntu Configure Network Settings
50-cloud-init Network Configuration
* vi /etc/netplan/50-cloud-init.yaml and configure the following
    * dhcp4: false
    * addresses: [10.0.5.12]
    * gateway4: 10.0.5.2
    * nameservers:
        * addresses: [10.0.5.5,8.8.8.8]
    * version: 2
* sudo netplan apply

Change Hostname
* hostnamectl set-hostname docker01-joe

## Disable SSH Root Login
Add and configure new user
* adduser joe
* passwd joe
* usermod -a -G sudo username
* vi /etc/ssh/sshd_config and set the following:
    * PermitRootLogin no
* service ssh restart

## Create A and PTR records for docker01-joe
You know how to do this. If you forgot, go to [[DNS]]

## Install Docker
* sudo apt update
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
* sudo apt update
* apt-cache policy docker-ce
* sudo apt install docker-ce
* sudo systemctl status docker # to see if it's running

## Execute Docker Commands Without Sudo
* sudo usermod -aG docker ${USER}
* su - ${USER}
* id -nG # to confirm
* sudo usermod -aG docker [username] # add other user to docker group

## Using the Docker Command
* docker [option] [command] [arguments] (Example: docker run hello-world)

## Docker-Compose
Install Docker-Compose
* apt install docker-compose

## Pull Simple Python Web App Image
* docker run -d -P training/webapp python app.py
* docker ps # to check that the container was created and see what port(s?) need opening

## Docker Networking
Allow the appropriate firewall port
* ufw allow 32768
Stop testapp
* docker stop [string at the bottom of docker ps results]

## WordPress with Docker
* mkdir my_wordpress/
* cd my_wordpress/
vi docker-compose.yml # and enter the following:
![docker-compose.yml for wordpress](https://user-images.githubusercontent.com/54678845/74688141-8c62e800-51a4-11ea-874d-9c566188fbc3.png)

* docker-compose up -d
* In browser navigate to http://docker01-joe
* Go through initial WordPress configuration