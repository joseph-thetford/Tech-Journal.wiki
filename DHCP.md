# Dynamic Host Configuration Protocol
* Assigns unique IP addresses to  hosts on a network
* Provides Subnet Mask, DNS, and default gateway address
* Comes as a client and a server
* Essential for large scale networks
* Steps:
    * DHCP Discover: Host broadcasts a search for a DHCP server on the network to obtain an IP address.
    * DHCP Offer: DHCP servers sends an available IP address to the host for it to use. The host will choose the first IP address it receives if more than one is sent.
    * DHCP Request: Host sends its claim of the received IP address to the DHCP server.
    * DHCP Acknowledgement (DHCPACK): DHCP server sends the IP address back to the host along with the Subnet Mask, DNS, and default gateway address. This address is leased out for a specified amount of time before it is returned to the DHCP server so that it can be used for other hosts.
* UDP Port
    * Client: 68
    * Server: 67
