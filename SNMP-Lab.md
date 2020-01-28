# SNMP Lab
## Topics/Concepts
* [[TCPDump]]
* [[SNMP Basics]]
* [[Powershell Firewall]]

## Setup
### Configure SNMP on fw01
* Go to services > SNMP
* Check "Enable"
* **Remember the Community String that you enter!**
* All SNMP modules enabled
* Bind to LAN interface
* Restart with the loop icon at the top right of the page.
### Configure nmon01
* Set the following configurations:
    * IP: 10.0.5.11
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.5
    * Hostname: nmon01-joe
* Remember to add nmon01 to the DNS server
* Add a sudo user
    * useradd **username**
    * passwd **username**
    * usermod -aG wheel **username**
* Disable root SSH
    * vi /etc/ssh/sshd_config
    * Change #PermitRootLogin yes to PermitRootLogin no
    * systemctl restart sshd
* Install and Test SNMP Client on nmon01
    * sudo yum install net-snmp-utils`

    * snmpwalk -Os -c **Community String** -v2c fw01-joe system`

### Installing and Configuring SNMP On Web01
* sudo yum install net-snmp-utils net-snmp
* make backup copy of /etc/snmp/snmpd.conf and change the original to the following:

`com2sec myNetwork 10.0.5.0/24 **Read Community String**`

`group myROGroup v2c myNetwork`

`view all include .1 80`

`access myROGroup "" any noauth exact all none none`

* systemctl enable snmpd
* systemctl start snmpd
* systemctl status snmpd
* firewall-cmd --add-port=161/udp --permanent
* firewall-cmd --reload
* test web01 SNMPD from nmon01:
    * snmpwalk -Os -c **Community String** -v2c web01-joe

### Installing/Enabling SNMP on AD01 and MGMT01 via Server Manager
* Manage > Add Roles and Features
* Check SNMP Service in Features and install (do this for both ad01 and mgmt01)
* A firewall rule must be made to allow snmp traffic through on ad01
    * Powershell
    * Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
* SNMP Security Properties
    * Server List > _RC_ ad01 > Computer Management > Services and Applications > Services > _RC_ SNMP Service > Properties > Security
* Make a community with your **Community String** as the name with read only rights
* Select "Accept SNMP packets from these hosts"
* add nmon01-joe to these hosts
* OK out
* Restart SNMP service (under "stop the service" in the SNMP Service Computer Management Window)
* Test service:
    * snmpwalk -Os -c **Community String** -v2c ad01-joe system
* Extra: TCPDump capture of SNMP packets:
    * sudo tcpdump -i ens192 port 161 -c10 -AAA