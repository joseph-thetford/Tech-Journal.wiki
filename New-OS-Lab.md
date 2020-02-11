# New OS Lab
## CentOS 8 Initial Setup
Create named sudo user:
* sudo adduser [username]
* sudo passwd [username]
* sudo useradd -G wheel [username] # (different from CentOS 7)

Disable root SSH access:
* sudo vi /etc/ssh/sshd_config
* Change PermitRootLogin from yes to no and uncomment it
* systemctl restart sshd

Using NMCLI:
* edit network interface configuration:
    * nmcli connection edit [interace name]
    * set (ipv4.addresses) [desired IP address]
        * (ipv4.gateway, ipv4.dns)
    * save persistent
    * quit
* systemctl restart NetworkManager
    * (You may have to reboot for the settings to take effect)
* nmcli device show # shows configuration settings