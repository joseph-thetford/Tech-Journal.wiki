# OSPF
Open Shortest Path First
## Creating OSPF Table
Do this on every router:
1. Create OSPF instance: `router ospf [instance number]`
2. Tell it to advertise on area 0: `network [network address] [wildcard mask} area 0`
    1. Do this for every network that the router is connected to directly.

If you misconfigure an OSPF instance, the following command will remove it so you can start over:
`no router ospf [instancce number]`
## OSPF Authentication
Do this on every router:
1. `enable`
2. `config t`
3. `interface GigabitEthernet 0/0` for the interface connected to the desired network
    1. `interface range GigabitEthernet 0/x-y` for multiple interfaces
4. `ip ospf message-digest-key 1 md5 [password]`
5. `exit`
6. `router ospf 1`
7. `Area 0 authentication message-digest`