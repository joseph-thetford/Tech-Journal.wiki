## Apache Web Server Setup
### Initial Setup
* Set the following network configuration
    * Vsphere Network: SYS255-LAN-josephthetford
    * IP Address (nmtui): 10.0.5.4
* Create named sudo user
    * root password is Ch@mpl@1n!19
    * useradd joe
    * passwd joe
    * usermod -aG wheel joe
* Add web server to DNS
    * Go to ad01 > Server Manager > DNS > _RC_ AD02 > DNS Manager
    * In Forward Lookup manager under joe.local, add web01-joe
### Running Apache
* sudo yum install httpd
* sudo firewall-cmd --zone=public --permanent --add-port 80/tcp
* sudo firewall-cmd --zone=public --permanent --add-port 443/tcp
* systemctl start httpd
* systemctl enable httpd
* systemctl status httpd
* remove welcome.conf from /var/www/html/
* create index.html
### Secure SSH
* vi /etc/ssh/sshd_config
* change PermitRootLogin parameter to "no"
* service sshd restart
## Install/Configure Blog
### Install MySQL (MariaDB)
Source: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7
* yum install mariadb-server mariadb
* systemctl start mariadb
* mysql_secure_installation
* Enter blank password and set new one
* systemctl enable mariadb

* yum install php php-mysql
* systemctl restart httpd
### Create MySQL DB and User
* mysql -u root -p
* (login)
* create database (blog name);
* create user (username)@localhost identified by 'password';
* grant all privileges on (blog name).* to (username)@localhost identified by 'password';
* flush privileges
* exit
### Install Wordpress
* yum install php-gd
* service httpd restart
* cd ~
* wget http://wordpress.org/latest.tar.gz
* tar xzvf latest.tar.gz
* rsync -avP ~/wordpress/ /var/www/html/
* mkdir /var/www/html/wp-content/uploads
* chown -R apache:apache /var/www/html/*
### Configure Wordpress
* cd /var/www/html
* cp wp-config-sample.php wp-config.php
* nano wp-config.php
    * Change 2nd parameter in each method to those set prior (for the first 3)
## Upgrade PHP
* rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
* rpm -Uvh https://rpms.remirepo.net/enterprise/remi-release-7.rpm
* nano /etc/yum.repos.d/remi.repo
* enable remi and highest version of remi (5.6.40)
* yum -y upgrade php*
### Navigate to 10.0.5.4/wp-login.php
* Configure, it's straightforward