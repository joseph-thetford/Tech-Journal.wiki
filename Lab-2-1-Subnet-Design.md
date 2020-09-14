## Cisco Router Commands
Enter privileged mode: `enable`
* Will display a **#** at the input field when enabled

Enter Configure Mode: #`config`
* Will display **(config)** at the input field when enabled

Configure an interface: (config)`interface FastEthernet 0/x`
* Will display **(config-if)** at the input field when enabled

Configure a range of interfaces: (config)`interface range FastEthernet 0/x-y`
* Will display **(config-if-range)** at the input field when enabled

Defines vlan for selected port(s): (config-if/-range)`switcchport access vlan x`

Turn on routing for multilayer switches: (config)`ip routing`

Enter VLAN configuration:`interface vlan 100`
* Will display **(config-if)** when entered

Set IP address to vlan 100 on routing switch: (config-if)`ip address 10.25.100.1 255.255.255.0`

Create VLAN:
1. #`vlan database`
2. (vlan)#`vlan 42 name theAnswer`