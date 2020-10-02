# Network Firewalls
## Setting zone policy
For each interface on a VyOS firewall, set the zone-policy: ` set zone-policy zone [WAN, DMZ, LAN] interface [ eth0, eth1, eth2]`
* This will block all traffic from traveling across this firewall.

## Set Firewall Default Actions
For each connection of two interfaces on the firewall (WAN-to-DMZ, LAN-to-WAN, etc.) enable default dropping and logging
1. `set firewall name WAN-to-DMZ default-action drop`
2. `set firewall name WAN-to-DMZ enable-default-log`

Don't forget to configure traffic in **both** directions
1. `set firewall name DMZ-to-WAN default-action drop`
2. `set firewall name DMNZ-to-WAN enable default log`

Apply the firewalls to the zones: 
* `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`
* `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN`

Always remember to `commit` and `save`

## Allow a service through a firewall:
1. `set firewall name WAN-to-DMZ rule 10 action accept`
2. `set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3`
3. `set firewall name WAN-to-DMZ rule 10 destination port 80`
4. `set firewall name WAN-to-DMZ rule 10 protocol tcp`
5. `set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"`
6. `commit` and `save`

## Allow authorized connections initiated from the WAN
1. `set firewall name DMZ-to-WAN rule 1 action accept`
2. `set firewall name DMZ-to-WAN rule 1 state established enable`
3. `commit` and `save`

Skip step two to allow all traffic through the firewall.

**Or**

`set firewall name DMZ-to-WAN rule 1 state established disable` if already enabled.

### More useful info

Show Firewall Rules: `show firewall name WAN-to-DMZ`

## Tunneling

### Port forwarding on fw1
1. `set nat destination rule 10 description "Port forwarding HTTP from WAN to Web01"`
2. `set nat destination rule 10 destination port 80`
3. `set nat destination rule 10 inbound-interface eth0`
4. `set nat destination rule 10 protocol tcp`
5. `set nat destination rule 10 translation address 172.16.50.3`

The WAN should now be able to access web01 via WAN firewall address (10.0.17.140)