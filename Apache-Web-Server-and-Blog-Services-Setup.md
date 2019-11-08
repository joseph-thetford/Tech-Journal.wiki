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
* systemctl enable httpd
* systemctl start httpd
* systemctl status httpd
### Secure SSH
* 