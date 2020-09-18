# Introduction Routing and DMZ

## Configuring RW01 (Ubuntu 20.04)
### Physical Connections
rw01 should be connected to SEC250 LAN network

### Configure Network Settings
1. `cd /etc/netplan`
2. `sudo cp 01-network-manager-all.yaml 01-network-manager-all.yaml.bak` (Create backup file)
3. `sudo nano 01-network-manager-all.yaml`
4. Change the file to reflect the following:

![image](https://user-images.githubusercontent.com/54678845/92761619-df2e0800-f35f-11ea-8a23-a699b400cb48.png)

5. `sudo netplan apply`

You should now be able to connect to the internet.

## Configure FW1 (VyOS)
### Physical Connections
VM should have the following network adapter settings in vsphere

* Network adapter 1: SEC350-02-WAN
* Network adapter 2: SEC350-02-DMZ
* Network adapter 3: SEC350-02-LAN

### Configure VyOS Hostname
1. login with user/pass vyos/Ch@mpl@1n!20
2. `configure` will show [edit] after each command
3. `set system host-name fw1-joe`
4. `commit`
5. `save`

Commit and save after applying any changes

Host-name will not appear until exit to logout

### Assign Network Interfaces
(In configure mode)
1. `show interfaces` to show interface names and associated MAC addresses
    * `delete interfaces ethernet [name] address dhcp` will remove dhcp configuration on an interface
2. `set intyerfaces ethernet [name] address [ip address]
3. `set interface ethernet [name] description [Description]` to set a new description for the interface, use this to designate what network interfaces are connected to.
3. Always always always `commit` and `save` to apply changes

`show interfaces` should now reflect the following:
![image](https://user-images.githubusercontent.com/54678845/93629016-8987da00-f9b5-11ea-9704-a29c542a1a02.png)
### Gateway and DNS Configuration:
1. `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
2. `set system name-server 10.0.17.2`
3. `commit` and `save`

You should now be able to ping google.com

## Web01 Configuration
Make sue that web01 is on the DMZ network in vsphere

`nmtui` and set the following:
    * IPv4 Address: 172.16.50.3/29
    * Gateway: 172.16.50.2
    * DNS server: 8.8.8.8
    * Hostname: web01-joe

Create new sudo user:
1. useradd [name]
2. passwd [name]
3. usermod -aG wheel [name]

You should now be able to ping the firewall (172.16.50.2) but not google (8.8.8.8) or anything past the firewall

## Configure FW01 for NAT and DNS Forwarding
### NAT
(On FW01)
1. `Configure`
2. `set nat source rule 10 description "[description]"` (Good format:"NAT FROM DMZ to WAN""
3. `set nat source rule 10 outbound-interface eth0`
4. `set nat source rule 10 source address 172.16.50.0/29`
5. `set nat source rule 10 translation address masquerade`
6. `commit` and `save`

You should now be able to ping 8.8.8.8 from web01 but not google.com

### DNS
(On FW01)
1. `set service dns forwarding listen-address 172.16.50.2`
2. `set service dns forwarding allow-from 172.16.50.0/29`
3. `commit` and `save

You should now be able to ping google.com by its hostname from web01

## Configure log01
Make sure log01 is connected to the DMZ network (for now) on vsphere

1. `nmtui` to set the following:
    * IPv4 Address: 172.16.50.5 (subject to change)
    * Gateway: 172.16.50.2 (subject to change)
    * DNS: 8.8.8.8
    * Hostname: log01-joe
2. Create new sudo user (see above under web01 configuration)

You should be able to ping google.com from log01

## Configure httpd on web01
### Starting httpd
1. `yum install httpd -y` (if not already installed)
2. `systemctl start httpd`
3. `systemctl enable httpd`
### configuring web01 firewall
1. `firewall-cmd --add-port=80/tcp --permanent`
2. `firewall-cmd --add-port=443/tcp --permanent`
3. `systemctl restart firewalld`
## Create rw01-> fw01 Static Route
1. Open the editing window for netplan-ens160 and create the following route:
![image](https://user-images.githubusercontent.com/54678845/93634474-a70d7180-f9be-11ea-9b9c-bb3b7ee2d52a.png)
2. Test httpd by web browsing to 172.16.50.3

## Configure Rsyslog on log01
1. Configure firewall on log01:
    * `firewall-cmd --add-port=514/tcp --permanent`
    * `firewall-cmd --add-port=514/udp --permanent`
    * `systemctl restart firewalld`

2. modify /etc/rsyslog.conf to reflect the following uncomments: 

![image](https://user-images.githubusercontent.com/54678845/93635251-facc8a80-f9bf-11ea-9367-17b9f06cb0ff.png)

3. restart rsyslog: `systemctl restart rsyslog`

4. Check to see if rsyslog is listening on the right ports: `sudo netstat -tupan | grep 514`

5. On web01 create the file /etc/rsyslog.d/sec350.conf that reflects the following:

    `user.notice@172.16.50.5`

## Test rsyslog message to log01 from web01
1. (on web01): `logger -t test [test text]`
2. (on log01): `sudo tail /var/log/messages`