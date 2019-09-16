# Active Directory Domain Services (ADDS)
Source: https://searchwindowsserver.techtarget.com/definition/Microsoft-Active-Directory-Domain-Services-AD-DS

## Introduction
ADDS provides a central directory to those authorized that can be used to access and configure settings for users and computers connected to a network. This is an extremely useful tool for systems administrators that have a large network to maintain. This is also convenient for users, who can logon to any computer on the network using the same credentials.
## Setup on Windows Server
* Make sure ad01 is connected to SYS255-B-LAN-josephthetford
* Initial boot up: select all defaults but product key and admin password
* Open Server Manager > Local and configure the following:
    * IP address: 10.0.5.5
    * Netmask: 255.255.255.0
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.2
    * Discoverable prompt: answer yes
* Set time to UTC-5:00
* name computer ad01-joe
* reboot
* Open Server Manager > Manage > Add Roles and Features
* Follow default configuration until a large list of settings
* Select Active Directory Domain Services
* Restart destination server
* Follow link to promote server to domain controller

* After this, set up [[DNS]]

### Create named domain user:
From Server Manager:
* Under AD DS, _RC_ ad01-joe > "Active Directory Users and Computers" > _RC_ User > select new > User
* Change wks01 network settings so that the preferred DNS server is ad01-joe's IP address.