# New OS Lab
## New Topics
* 
* 
* [[NMCLI]]
## CentOS 8 Initial Setup
Create named sudo user:
* sudo adduser [username]
* sudo passwd [username]
* sudo useradd -G wheel [username] # (different from CentOS 7)

Disable root SSH access:
* sudo vi /etc/ssh/sshd_config
* Change PermitRootLogin from yes to no and uncomment it
* systemctl restart sshd

## Using NMCLI:
* Edit network interface IP address:
    * nmcli connection edit [interace name]
    * set (ipv4.addresses) [desired IP address]
        * (ipv4.gateway, ipv4.dns)
    * save persistent
    * quit
* systemctl restart NetworkManager
    * (You may have to reboot for the settings to take effect)
* nmcli device show #shows configuration settings

## Joining CentOS to domain
Install required packages:
* sudo yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y

Configure resolv
    * sudo vi /etc/resolv.conf
`search joe.local
nameserver 10.0.5.5`

Join Domain:
* realm join --user=joe.thetford-adm joe.local
* Enter password

## Adding a remote SSH host in Cockpit:
* System must be available for ssh
* Must download cockpit dashboard on the main system running cockpit (centos8-joe)
* must download cockpit on remote system
* on the cockpit dashboard click the + button
* Enter the remote system's IP or hostname
* (Optional) choose a color
* Enter valid login credentials for the remote host