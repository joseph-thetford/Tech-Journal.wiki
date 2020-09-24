# Segmentation

## Setting up Workstation
* Connect to SEC-350-LAN Network

Create joe-adm as a local administrator:
1. Administrative tools (Windows search)
2. Computer Management
3. Local Users and Groups

Network Configuration:
* IP address 172.16.150.50
* Netmask 255.255.255.0
* Gateway: 172.16.150.2
* DNS: 172.16.150.2

Rename to wks01-joe:
1. Settings
2. System
3. About
4. Rename this system

Allow system to be discoverable:
1. Go to Windows Advanced Firewall
2. Find and enable "File and Printer Sharing (Echo Request - ICMPv4-in)

## Configure fw01 for LAN

Create new NAT source rule 15:
(On FW01)
1. `Configure`
2. `set nat source rule 15 description "[description]"` (Good format:"NAT FROM LAN to WAN""
3. `set nat source rule 15 outbound-interface eth0`
4. `set nat source rule 15 source address 172.16.150.0/24`
5. `set nat source rule 15 translation address masquerade`
6. `commit` and `save`

Create new DNS forwarding:
1. `set service dns forwarding listen-address 172.16.150.2`
2. `set service dns forwarding allow-from 172.16.150.0/24`
3. `commit` and `save

You should now be able to ping google.com from wks01.

## Setting up Management Firewall (fw-mgmt)
* Connect to SEC350-LAN and SEC350-MGMT networks in vsphere

Configure hostname: `set system host-name fw-mgmt-joe`

Configure interfaces to proper IP addresses:
* delete interface ethernet [name] address dhcp (if applicable)
* set interface ethernet [name] address [IP address]/[CIDR]
* set interface  ethernet [name] description [Description]

`show interfaces` should now reflect the following:
![image](https://user-images.githubusercontent.com/54678845/94202080-fd7d2300-fe8a-11ea-985d-c81c9b666c55.png)

Set Gateway next hop and DNS server:
* `set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`
* `set system name-server 172.16.150.2`
* `commit` and `save`

## Moving log01 to MGMT server
* (In vsphere UI) connect log01 to SEC350-MGMT network

Reconfigure log01 network settings (via nmtui):
* IP Address: 172.16.200.10
* Gateway: 172.16.200.2
* DNS: 172.16.200.2

You should now be able to ping google.com from log01

## Configure fw01 static route to LAN from WAN
(On fw01): `set protocols static route 172.16.200.0/28 next-hope 172.16.150.3`

## Reconfigure web01 and fw01 to send logs to log01
(On fw01): `set system syslog host 172.16.200.10 facility authpriv level info` then `commit` and `save`
(On web01): modify /etc/rsyslog.d/sec350.conf to reflect the following:

    `user.notice @ 172.16.200.10`

    `authpriv.* @172.16.200.110`

Restart rsyslog: `systemctl restart rsyslog`

You should now receive logs on log01 /var/log/remote-syslog directory from fw01 and web01

## Set up mgmt01

Configure the following (see wks01 instructions if stuck):
* Hostname mgmt01-joe
* Local account: joe-adm (add to admin group)
* IP address: 172.16.200.11
* Netmask: 255.255.255.0
* Gateway/DNS: 172.16.200.2

You should now be able to ping google.com and curl to web01 from this host

## Standardizing on Timezone

Change Timezone (CentOS 7): `sudo timedatectl set-timezone [Timezone]` (In this scenario UTC)

Restart rsyslog for changes to take effect: `systemctl restart rsyslog`

You should now see synchronized time on Splunk.