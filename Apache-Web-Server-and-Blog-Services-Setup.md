## Apache Web Server Setup
### Initial Setup
1. Set the following network configuration
    1. Vsphere Network: SYS255-LAN-josephthetford
    2. IP Address (nmtui): 10.0.5.4
2. Create named sudo user
    1. root password is Ch@mpl@1n!19
    2. useradd joe
    3. passwd joe
    4. usermod -aG wheel joe
3. Add web server to DNS
    1. Go to ad01 > Server Manager > DNS > _RC_ AD02 > DNS Manager
    2. In Forward Lookup manager under joe.local, add web01-joe
### Running Apache
1. sudo yum install httpd
2. sudo firewall-cmd --zone=public --permanent --add-port 80/tcp
3. sudo firewall-cmd --zone=public --permanent --add-port 443/tcp
4. systemctl start httpd
5. systemctl enable httpd
6. systemctl status httpd
7. rm welcome.conf from /var/www/html/
8. create index.html
### Secure SSH
1. vi /etc/ssh/sshd_config
2. change PermitRootLogin parameter to "no"
3. service sshd restart
## Install/Configure Blog
### Install MySQL (MariaDB)
Source: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7
1. yum install mariadb-server mariadb
2. systemctl start mariadb
3. mysql_secure_installation
4. Enter blank password and set new one
5. systemctl enable mariadb

6. yum install php php-mysql
7. systemctl restart httpd
### Create MySQL DB and User
1. mysql -u root -p
2. (login)
3. create database (blog name);
4. create user (username)@localhost identified by 'password';
5. grant all privileges on (blog name).* to (username)@localhost identified by 'password';
6. flush privileges
7. exit
### Install Wordpress
1. yum install php-gd
2. service httpd restart
3. cd ~
4. wget http://wordpress.org/latest.tar.gz
5. tar xzvf latest.tar.gz
6. rsync -avP ~/wordpress/ /var/www/html/
7. mkdir /var/www/html/wp-content/uploads
8. chown -R apache:apache /var/www/html/*
### Configure Wordpress
1. cd /var/www/html
2. cp wp-config-sample.php wp-config.php
3. nano wp-config.php
    * Change 2nd parameter in each method to those set prior (for the first 3)
## Upgrade PHP
1. rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
2. rpm -Uvh https://rpms.remirepo.net/enterprise/remi-release-7.rpm
3. nano /etc/yum.repos.d/remi.repo
4. enable remi and highest version of remi (5.6.40)
5. yum -y upgrade php*
### Navigate to 10.0.5.4/wp-login.php
* Configure, it's straightforward

### Set new default webpage (**work in progress**)
* vi /etc/httpd/httpd.conf
* DirectoryIndex (filename) (backup file name)

***

Sources: 
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7
https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7
https://www.zerostopbits.com/how-to-upgrade-php-5-4-to-php-7-3-on-centos-7-5-1804/