## File Server Setup
* Boot up file server
* Set admin user and password for the file server
* set IP, Subnet Mask, DNS Server, and Server Name using sconfig
    * IP = 10.0.5.8
    * Subnet Mask = 255.255.255.0
    * Gateway = 10.0.5.2
    * Hostname = fs02-joe
    * DNS = 10.0.5.6
* Reboot server
* Join Active Directory via sconfig > Domain/Workgroup
    * joe.local
    * authorize with joe.thetford-adm and associated password
* Reboot again
* login with adm (joe.thetford-adm) account
## Use Remote Server administration Tools (RSAT) to manage Active Directory
* Boot up ad02
* log in as named domain admin
* Open Server Manager > Add Roles and Features
* Features > Remote Admin Tools > Role Admin Tools > File Service Tools > File Server Resource Manager Tools
* Add fs01 to All servers
    * _RC_ All servers > Add Servers > fs01
## Create OU's
* Go to Server Manager > Active Directory Users and Computers and create the following
    * SYS-255
        * Computers
        * Users
        * Groups
* Create users Alice and Bob in users
* Create Sales-Users group in groups
* Add Alice to Sales-Group
## Use RSAT to add File Services to FS01 and create Group Share
* Go to All Servers
* __RC__ fs01-name > Add Roles and Features
* Server Roles > File and Storage Services > File and iSCSI Services > check File Server Resource Manager
* switch to fs01
* netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
* On ad02 Server Manager > Files and Storage Services > Servers > __RC__ fs01-name > File Server Resource Manager
## Create new Share on FS01 using Server Manager
* On server manager > File and Storage Services > Shares > __RC__ blank space > New share
* Choose SMB Quick Share
* Choose fs01 server, leave select by volume as is
* For permissions, add Sales-Users Group with full control
* Remove "Everyone has access to the share"
* Alice should be able to read/write, Bob should not
## Group Policy Mapping Network Drives
Source: https://community.spiceworks.com/how_to/79280-mapping-network-drives-folders-via-group-policy
* Make sure the target drive is accessible to those who should have it, make sure there's a share
* AD02 > Server Manager > Group Policy Management
* Create new group policy
* Apply Group(s, users or computers) that you wish to assign the policy
* __RC__ new Group Policy > Edit
* Go to User Configuration > Preferences > Windows Settings > Drive Maps
* __RC__ blank space > New > Mapped Drive
* Set location (ex: \\fs01-joe\Sales-Users)
* check reconnect
* Set Drive letter (S:)
* Label as something relevant (Sales Access)
* Check Show this Drive
* Hit OK
* Gpupdate / force and reboot all systems