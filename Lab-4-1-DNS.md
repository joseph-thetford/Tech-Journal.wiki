# Lab 4-1 DNS

## Create Network

One Border Multi-layer Switch: 3650-24PS
North Core Switch: 2960-24TT
* North Edge Switch

South Core Switch: 2960-24TT
* South Edge Switch
* Counseling Edge Switch

Data Center Core Switch: 2960-24TT
* DHCP Server
* DNS Server
* Web Server

## Configure Switches

Enable Routing on Border Switch: `ip routing`

Add VLANS:
1. `vlan database`
2. `vlan [VLAN number] name [VLAN name]`

All Switches must have truncated ports connecting to eachother.

North and South Edge switches must each have (6 Clinic, 4 Visitor and 6 Office) VLAN designated ports:
1. `interface range FastEthernet 0/x-y`
2. `switchport access VLAN [VLAN number}`

Designate VLAN Gateways on Border switch:
1. `interface vlan [number]`
2. `ip address [Gateway address] [subnet mask]`
3. if vlan 1: `no shutdown`

## DHCP
* Make sure it's on
* Static Host configuration to be on mgmt subnet (1)
* Enable IP helper for each vlan on Border switch:
    1. `interface vlan [number]`
    2. ip helper-address [DHCP server IP]
* refer to [[Lab 3 3 DHCP]] If you get stuck

DHCP should now work

## DNS
1. Enable DNS on appropriate server
2. Assign A records for all mgmt hosts in this format: [service].[station-number-word].com
* Including the DNS server
3. Update DHCP server to include DNS address.

You should now be able to resolve mgmt IP's from their domain names.