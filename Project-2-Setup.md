# Network Layout
![image](https://user-images.githubusercontent.com/54678845/108016158-e7a9ff00-6fdf-11eb-9f9f-eaa7d3e1c4ea.png)

# New/Altered Host addresses
* web01 (altered)
    * ens192(LAN): 10.0.5.100
* web02
    * ens192(LAN): 10.0.5.101
* haproxy01
    * ens160(OPT): 10.0.6.40
* haproxy02
    * ens160(OPT: 10.0.6.41

# Software used:
* Haproxy
* Keepalived

# Test Plan
Requirement: Prove Redundancy
1. Connect to Virtual IP (10.0.17.82) from xubuntu-wan web browser
    * Refresh to round-robin between web01 and web02
2. Disconnect Primary Vyos Firewall via vsphere
    * `arp -a` from xubuntu-wan to see which is primary

Repeat step 1

3. Disconnect Primary haproxy server via vsphere
    * `ip a` from each haproxy server to see which is primary

Repeat step 1

4. Disconnect web01 via vsphere

Repeat step 1
***
# [Config Files](https://github.com/joseph-thetford/Tech-Journal/tree/master/SEC440/project-2-configs)
The only changes to VyOS 1/2 were accepting all traffic through the OPT-to-LAN and LAN-to-OPT firewalls and changing the nat destination rule for http to have an address translation of 10.0.6.39.
