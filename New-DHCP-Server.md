# New DHCP Server
* Make sure the server designated to serve DHCP has a static IP address
* ad02 > Server Manager > Manage > Add Roles and features
* Select designated server
* Select DHCP Server
* Install with automatic restarts checked
* Follow link to set up DHCP
* If DHCP Manager is not installed on ad02, do so via ADDS
* __RC__ fs01 > DHCP Manager
* __RC__ IPv4 > New Scope
    * Set ranges