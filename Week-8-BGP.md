# Border Gateway Protocol
Once an OSPF Enterprise network has been established, do the following to set up BGP.
## Additional Configuration on Outward Facing Router
* Set default route to neighbor interface outside the enterprise: `ip route 0.0.0.0 0.0.0.0 [neighbor interface IP]`
* Advertise the interior network: `redistribute ospf [ospf instance number]`
## BGP Commands
* Define router BGP instance: `router bgp [AS Number]`
    * Do this for every exterior router
    * AS = Autonomous System
* Identify peers: `neighbor [IP address of neighbor] remote-as [neighbor AS number]`
    * Do this for every exterior router
    * Do this within (config-router) for the router's AS
* Advertise Network within the AS: `network [Network IP] mask [network mask]`
    * Do this for each network within the AS