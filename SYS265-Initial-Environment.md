# Setting up the Environment for the Start of SYS-265
## FW01 (PFSense box)
* Set the two network adapters (In this scenario 1 to WAN and 2 to my personal LAN)
* Set WAN interface IP to 10.0.17.46/24
* Set LAN interface IP to 10.0.5.2/24
    * No to VLANs, revert to HTTP, and IPv6 on both interfaces
* Set WAN upstream gateway to 10.0.17.2
Sidenote: This box lost connection in its WAN interface. A quick reboot resolved this.
## WKS01 (Windows 10 box)
* Set network adapter to personal LAN
* Configure the following network settings:
    * IP: 10.0.5.100
    * Netmask: 255.255.255.0
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.2 (change this to 10.0.5.5 once ad01 is set up)
* Set Hostname to "wks01-joe"
* Go to 10.0.5.2 on browser configure the following settings:
    * hostname: fw01-joe
    * domain: joe.local
    * Primary DNS Server: 8.8.8.8
    * Uncheck block RFC1918 Private Networks

Sidenote: The PFSense Web GUI  kept resetting to its state prior to using the Wizard. It eventually stopped after multiple reconfigurations. Still not sure why/how it happened.
## AD01 (Windows Server Core)
* Set Network adapter to personal LAN
* sconfig the following:
    * IP: 10.0.5.5
    * Netmask: 255.255.255.0
    * Gateway 10.0.5.2
    * Preferred DNS 10.0.5.2
    * Computer Name: ad01-joe
    * Manual Windows Update
Make sure to rename AD01 BEFORE installing AD
### Install Active Directory
* Restart
* Invoke Powershell

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

`Install-ADDSForest -DomainName joe.local`

After this you can join WKS01 to the joe.local domain
* Remember to change WKS01's DNS server to 10.0.5.5
## MGMT01 (Windows Server)
* Set network adapter to personal LAN
* Configure the following:
    * IP: 10.0.5.10
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.5
    * Hostname: mgmt01-joe
    * join to joe.local
* Reboot
* Install the following:
    * Remote Server Administration
        * Role Administration Tools
            * AD DS and AD LDS Tools
            * DHCP Server Tools
            * DNS Server Tools
            * File Services Tools
* Add ad01 to list of managed servers
* Create domain users joe.thetford and joe.thetford-adm
    * Add joe.thetford-adm to the Domain Admins group.
* Create A reverse lookup zone for the 10.0.5 network
* Create an A record for fw01-joe
    * This will automatically create a PTR record for fw01-joe
* Manually add PTR records for ad01-joe and mgmt01-joe