## Dual web server set up
* Had to move web01 over to LAN (10.0.5.100)
* Set up web02 on LAN (10.0.5.101)
* No issues

## Dual HAProxy servers
* I was familiar with netplan so initial setup was fairly straightforward.
* Was able to set up the redundant proxy services using the following guide: https://accelazh.github.io/loadbalance/HA-Of-Haproxy-Using-Keepalived-VRRP

## VyOS Changes
* Had to alter the nat destination http rule to translate to the virtual haproxy IP address.
* Allowed all traffic through OPT-to-LAN and LAN-to-OPT traffic for simplicity. Will properly set up firewall rules later.