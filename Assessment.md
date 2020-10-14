# Assessment Notes
## Firewall settings prior to Assessment
### FW01:
**LAN-to-DMZ:**
* default action drop
* enable-default-log
* rule 20:
    * action accept
    * description "proxy access from LAN"
    * Destination:
        * address 172.16.50.4
        * port 3128
    * protocol tcp
* rule 30
    * action accept
    * description "ssh"
    * destination:
        * address 172.16.50.3
        * port 22
    * protocol tcp
* rule 50
    * action accept
    * description "DNS return path"
    * protocol tcp_udp
    * source:
        * address 172.16.200.11
        * port 53

**DMZ-to-LAN:**
* default-action drop
* enable-default-log
* rule 1
    * action accept
    * state
        * established enable
* rule 10
    * action accept
    * destination
        * address 172.16.200.10
        * port 514
    * protocol udp
* rule 50
    * action accept
    * description "DNS initial path"
    * destination
        * address 172.16.200.11
        * port 53
    * protocol tcp_udp

**LAN-to-WAN:**
* default-action drop
* enable-default-log
* rule 10
    * action accept
    * destination
        * port 123
    * protocol udp

**WAN-to-LAN:**
* default-action drop
* enable-default-log
* rule 1
    * action accept
    * state
        * established enable

**DMZ-to-WAN:**
* default-action drop
* enable-default-log
* rule 1
    * action accept
    * state
        * established enable
* rule 10
    * action accept
    * description "allow ntp to DMZ"
    * destination
        * port 123
    * protocol udp
* rule 20
    * action accept
    * description "proxy outbound
    * protocol tcp_udp
    * source
        * address 172.16.50.4


**WAN-to-DMZ:**
* default-action drop
* enable-default-log
* rule 1
    * action accept
    * state
        * established enable
* rule 10
    * action accept
    * description " allow WAN access to Web01 HTTP"

**Services:**
* dns
    * forwarding
        * allow-from 172.16.50.0/29
        * allow-from 172.16.150.0/24
        * domain sec350.local
            * server 172.16.50.2
        * listen-address 172.16.50.2
        * listen-address 172.16.150.2
* ssh
    * listen-address 10.0.17.150
    * listen-address 10.0.17.140
    * port 22

### FW-MGMT
**LAN-to-MGMT:**
* default-action drop
* enable-default-log
* rule 1
    * action accept
    * state
        * established enable
* rule 10
    * action accept
    * description "allow logs to log01"
    * destination
        * address 172.16.200.10
        * port 514
    * protocol tcp
* rule 20
    * action accept
    * description "allow LAN ping to log01
    * destination
        * address 172.16.200.10
    * protocol icmp
* rule 50
    * action accept
    * description "DNS initial path"
    * destination
        * address 172.16.200.11
        * port 53
    * protocol tcp_udp

**MGMT-to-LAN:**
* default-action drop
* enable-default-log
* rule 1
    * action accept

**Services:**
* dns
    * forwarding
        * allow-from 172.16.200.0/28
        * allow-from 172.16.150.0/24
        * domain sec350.local
            * server 172.16.50.2
        * listen-address 172.16.150.2
        * listen-address 172.16.150.3
        * listen-address 172.16.200.2