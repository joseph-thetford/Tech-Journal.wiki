# Domain Name System (DNS)
Source: https://www.cloudflare.com/learning/dns/what-is-dns/

The Domain Name Service translates domain names into IP addresses for applications such as web browsers to direct to. A good analogy is a phone book.

DNS Servers Involved in the translation:
* Recursive DNS Resolver: Takes DNS requests from a client host and accesses the other servers in this list in order to fulfill that request.
* Root Nameserver: Points to Top Level Domain (TLD) nameservers from given information.
* TLD Nameservers: Hosts the Top Level Domains, such as ".com", ".gov", ".net" etc. Points to Authoritative nameservers.
* Authoritative Nameservers: Provides the requested IP address for the requested domain to the Recursive Server (If accessible).