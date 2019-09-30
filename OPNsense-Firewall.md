# OPNsense Firewall
Documentation: https://docs.opnsense.org/index.html
## Introduction
OPNsense is an open source firewall that released as a fork of pfSense in 2015 and has been kept up to date as of July 2019. Its code uses a Model-View-Control (MVC) structure. The front and back ends are written in Phalcon and Python respectively. 
    Direct control of the firewall is handled through a text-based UI. However a web-based GUI can be accessed remotely.

* Recognized Features:
    * Blacklisting
    * VPN functionality
    * DHCP functionality
    * Backup/restoration via cloud or local drive
    * DNS Server
    * Intrusion Detection System (IDS)
    * Dynamic Packet Filtering (Stateful Inspection)

## Setup
* Make sure fw01 is connected properly
    * first network assigned to WAN
    * second network assigned to LAN-josephthetford
* Boot up fw01
* Assign Interfaces
    * Do not configure VLANS now
    * Change WAN interface to em0
    * Change LAN interface to em1
    * When prompted for an optional interface, hit ENTER
* Set interface IP address
    * Set WAN interface
    * Do not use DHCP
    * Enter address 10.0.17.144
    * 24
    * upstream gateway: 10.0.17.2
    * IPv4 name server: 10.0.17.2
    * Do not use IPv6, no DHCP
    * ENTER to bypass IPv6 config
    * Respond no to HTTP GUI
* Set Interface IP address
    * Set LAN interface
    * 10.0.5.2/24
    * No upstream gateway (hit ENTER)
    * No DHCP
    * Bypass IPv6
    * Do not enable DHCP Server
    * Do not revert to HTTP
## Accessing GUI
* Make sure wks01 is connected to SYS-LAN-joseph.thetford
* Boot up wks01
* Use the following network settings
    * IP address: 10.0.5.100
    * Subnet Mask: 255.255.255.0
    * Default Gateway: 10.0.5.2
    * Preferred DNS server: 10.0.5.2
* Set hostname to wks01-joe
* Go to 10.0.5.2 in a browser
* Enter login credentials from OPNSense
* System Wizard: General Information:
    * Hostname: fw01-joe
    * Domain: joe.local
* System Wizard: Configure WAN interface:
    * RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
* System Wizard: Set Root Password