# Configuration
* Make sure dhcp01 is connected to SYS255-LAN-joseph.thetford
* default root password is Ch@mpl@!n!19
* use nmtui to change network settigs to the following:
    * IP address and Netmask: 10.0.5.3/24
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.5
    * Search Domain: joe.local
    * Hostname: dhcp01-joe
* add named user:
    * add user (UserName)
* add user to wheel group:
    * usermod –aG wheel (UserName)
* double check by pinging fw01, ad01, and google.com
* Add PTR to DNS configuration on ad01
* Access with SSH from ad01