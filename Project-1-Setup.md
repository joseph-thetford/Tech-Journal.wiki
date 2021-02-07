# Network Layout

![image](https://user-images.githubusercontent.com/54678845/107151837-c63b7a00-6932-11eb-8961-00ee5807795e.png)

# Configured Hosts

* VYOS 1:
    * eth0(WAN): 10.0.17.22/24
    * eth1(LAN): 10.0.5.2/24
    * eth2(OPT): 10.0.6.2/24
* VYOS 2:
    * eth0(WAN): 10.0.17.62/24
    * eth1(LAN): 10.0.5.3/24
    * eth2(OPT): 10.0.6.3/24
* xubuntu-wan:
    * ens160(WAN): 10.0.17.42/24
* xubuntu-lan:
    * ens160(LAN): 110.0.5.6/24
* web01:
    * ens192(OPT): 10.0.6.100/24

# Test Plan
* Test 1:
    * Criteria: From WAN, using arp, determine the real firewall host behind your virtual IP
    * Input: `arp -a`
* Test 2:
    * Criteria: From xubuntu-lan, determine active firewall using tracepath 10.0.17.2
        * tracepath from xubuntu-lan should show the first hop as the redundant firewall
        * xubuntu-lan should still be able to route to the internet
    * Input: `tracepath 10.0.17.2`
* Test 3:
    * Criteria: Active WAN and LAN firewalls should be either vyos 1 or 2.
    * Input:
* Test 4: 
    * Criteria: Kill the active firewall (it should be vyos1 or vyos2 for the active WAN/LAN connections
    * Input: Shut down vyos network interfaces and ping virtual IP 10.0.17.82
* Test 5:
    * Criteria: Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls
        * Multi-Factor Authentication for ssh
    * Input: `curl 10.0.17.82` and `ssh 10.0.17.82`