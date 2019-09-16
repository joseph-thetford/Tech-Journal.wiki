# Dynamic Host Configuration Protocol
## Basics:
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
## Initial setup on CentOS:
* sudo -i
* yum install dhcp
* (vi or nano) /etc/dhcp/dhcpd.conf #to add the following:

subnet 10.0.5.0 netmask 255.255.255.0 {

    option routers 10.0.5.2;

    option subnet-mask 255.255.255.0;

    option domain-name "joe.local";

    option domain-name-servers 10.0.5.5;

    range 10.0.5.100 10.0.5.150;

    #extra

    default-lease-time 3600 #for one hour

    max-lease-time 14400 #for four hours
}
    
* systemctl start dhcpd #to start dhcp
* system status dhcpd #to check if running
* systemctl enable dchpd #to start on boot
* firewall-cmd --add-service=dhcp --permanent #add dhcp to firewall white list permanently
* firewall-cmd --reload
* firewall-cmd --list-all #to make sure the command was successful
## Windows 10 DHCP Client
* Make sure you have administrative privileges
* Go to IPv4 Properties
* Select "Obtain IP address automatically."
* Select "Obtain DNS server address automatically."
* Commands:
    * ipconfig /release
    * ipconfig /renew