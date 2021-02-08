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
    * Criteria: http port forwarding via virtual IP
    * Input: `curl 10.0.17.82`
* Test 2:
    * ssh port forwarding via virtual IP
        * SSH protected by MFA
    * Input: `ssh 10.0.17.82` Enter password and verification key
* Test 3:
    * Criteria: Ensure traffic is traveling to the proper gateway
    * Input: `tracepath 10.0.17.2` / `arp -a`
* Test 4:
    * Criteria: Redundant Gateways
    * Input: Disconnect vyos1 network interfaces and repeat tests 1-3
***
## [Config Files](https://github.com/joseph-thetford/Tech-Journal/tree/master/SEC440/project-1-configs)
Includes:
* Web01:
    * sshd_config file
    * pam/sshd file
* Vyos 1 & 2:
    * configuration files
    * configuration commands files
