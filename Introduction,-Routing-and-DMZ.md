# Introduction Routing and DMZ

## Configuring RW01 (Ubuntu 20.04)
### Physical Connections
VM should be connected to SEC250 LAN network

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
VM should have the following network adapter settings

* Network adapter 1: SEC350-02-WAN
* Network adapter 2: SEC350-02-DMZ
* Network adapter 3: SEC350-02-LAN

### Configure FW Hostname
1. login with user/pass vyos/Ch@mpl@1n!20
2. `configure`
3. `set system host-name fw1-joe`
4. `commit`
5. `save`

Commit and save after applying any changes

Host-name will not appear until exit to logout

### Assign Network Interfaces
1. `show interfaces` to do just that