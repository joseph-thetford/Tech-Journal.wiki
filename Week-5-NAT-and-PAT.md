# NAT and PAT

## Configure before setting up NAT
Remember to make configurations for all router interfaces necessary

## Routing
`ip route [Intended destination network and netmask] [Send to this IP address]`

Example: `ip route 50.0.0.0 255.0.0.0 20.0.0.2`

## NAT
Defining Static NAT inside and outside:
1. `interface [interface name]`
2. `ip nat [inside or outside]`
* inside should be facing the local network, outside will be facing other border routers.

Create a static NAT rule: `ip nat inside source static [Send to this IP address] [intended destination IP address]`

* This is entered on the router that shares a network with the NAT destination

Example: `ip nat inside source static 10.0.0.2 50.0.0.1`

Where:
* 10.0.0.2 is the address of a web server
* 50.0.0.1 is the address that an outside system uses to access the web server.

## PAT
Create address pool: `ip nat pool [pool name] [IP minimum value] [IP maximum value] netmask [netmask]`

Create access list: `access-list [list name] permit [network address] [wildcard mask]`
* Decides what IPs can use the pool
* wildcard masks state what IPs in a network can be used

Assign pool and access list to an interface: `nat inside source list [list name] pool [pool name] overload`