##Apache setup
* Make sure vSphere network is set to SYS255-LAN-joseph.thetford
* Default root password for web server is Ch@mpl@1n!19
* Nmtui
    * IP = 10.0.5.4
* Create named sudo user
    * adduser [name]
    * passwd [name]
    * usermod -aG wheel [name]
* Disable remote root ssh access
    * vim /etc/ssh/sshd_config
    * Change PermitRootLogin to no
* systemctl restart sshd
* Allow ports 80 and 443 through web01's firewall
    * firewall-cmd --add-port 80/tcp --permanent
    * firewall-cmd --add-port 443/tcp --permanent
    * firewall-cmd --list-all #to double check
* systemctl enable httpd
* systemctl start httpd
* systemctl status httpd #to  check
### Wks02 should now be able to navigate to the web server via browser
* On web02
* vim /etc/httpd/conf.d/welcome.conf
    * edit out the rest of the lines
* vim /var/www/html/index.html
* Enter html code
* systemctl restart httpd
    * This can also be done with a .php file
## Linux Domain Join
* On Linux system
    * sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
    * realm join --user=joe.thetford-adm@joe.local joe.local
    * realm list
* This adds the Linux system to Active Directory users