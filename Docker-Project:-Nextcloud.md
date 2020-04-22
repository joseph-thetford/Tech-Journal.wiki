# Docker Project: Nextcloud
Prerequisites:
* Complete [[Docker Lab]]
## Install and configure MySQL on Docker01
* sudo apt-get update
* sudo apt-get install mysql-server
* sudo mysql_secure_installation utility
* sudo ufw allow mysql
* sudo systemctl start mysql
* sudo systemctl enable mysql
* systemctl restart mysql
* mysql -u root -p

You should now be in the mysql shell
* UPDATE mysql.user SET Password = PASSWORD('SYS265') WHERE User = 'root';
* FLUSH PRIVILEGES;
* CREATE DATABASE nextcloud;
* INSERT INTO mysql.user (User,Host,authentication_string,ssl_cipher,x509_issuer,x509_subject) VALUES('user','localhost',PASSWORD('password'),'','','');
* FLUSH PRIVILEGES;
* GRANT ALL PRIVILEGES ON nextcloud.* to user@localhost

## Docker Configuration
* Make nextcloud Directory
    * mkdir nextcloud
* Create docker-compose.yaml within the directory
    * vi docker-compose.yaml
    * Set the following:

![docker-compose.yaml for nextcloud](https://user-images.githubusercontent.com/54678845/74691153-b1108d00-51af-11ea-9f16-7047a994c5c3.png)

## Access Nextcloud
* On Wks01 or Mgmt01 navigate to http://docker01:8080/
* Set a username and password in the NextCloud GUI

![Nextcloud GUI](https://user-images.githubusercontent.com/54678845/74691411-be7a4700-51b0-11ea-877f-4e3607378e94.png)
