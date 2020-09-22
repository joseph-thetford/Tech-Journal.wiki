## DHCP Server Initial Configuration
1. Connect to Gateway
2. Give DHCP server an IP address (1 above gateway works) and set gateway address

On Core Switch/Router:
1. `interface vlan [dhcp/mgmt vlan number]`
2. `ip address [same as gateway set for DHCP Server] [subnet mask]`
3. If vlan 1: `no shutdown`

Make sure gateway access port VLAN is the same as the DHCP connected to it.

Test: ping other IP's  on the network

## How to Create Pools
1. Enable DHCP on Server's "services" tab
2. Fill out the fields for:
    * Pool Name
    * Default Gateway
    * DNS Server (if applicable)
    * Start IP address
    * Subnet Mask
    * Maximum number of hosts: Will automatically change if the number of hosts is greatyer than the input subnet mask will allow.
3. Click "Add"

## Working with serverPool
1. Use serverPool as the Pool for the server's VLAN.
2. Set last octet in servverPool start address to 100

## Assigning ip helper addresses
This is so that DHCP can cross subnets

On Core Switch/Router:
1. `interface vlan [dhcp client vlan #]`
2. `ip helper-address [DHCP server IP]` (no subnet mask)
3. Repeat for each desired VLAN

## Show interfaces

(from enable) `show ip interface`