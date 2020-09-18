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