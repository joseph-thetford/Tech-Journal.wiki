# Firewall 2 and Web Proxy

Set the following on both firewalls to allow logs to log01:
* system syslog host 172.16.200.10
    * facility authpriv
        * level info
    * facility kern
        * level debug

Allow ntp (123/udp) to DMZ from WAN

Allow established traffic from WAN to DMZ

## Set up proxy server
* IP address: 172.16.50.4/29
* hostname: proxy01-joe

See web01 for other settings

* Allow all traffic from proxy through DMZ-to-WAN firewall
* download squid on proxy
* add squid service to the local proxy01 firewall
* Modify /etc/squid/squid.conf to reflect the following:

![image](https://user-images.githubusercontent.com/54678845/96177566-0e560d00-0efc-11eb-8bd7-895c09e3a542.png)
* enable and start squid
* create /etc/rsyslog.d/sec350.conf that reflects the following:

![image](https://user-images.githubusercontent.com/54678845/96177895-93412680-0efc-11eb-930c-5e2ec478706c.png)

## Set up for use of Proxy
* Set wks01/mgmt01 to use the proxy via chrome settings
* Create LAN-to-DMZ rule that allows Squid (3128/tcp)

 You should now be able to browse from wks01

## Lock down LAN-to-WAN firewall
On LAN-to-WAN:
* Allow ntp (123/udp) through
* remove rule 1

## Yum via Proxy
* Modify /etc/yum.conf to reflect the following:

![image](https://user-images.githubusercontent.com/54678845/96178659-b28c8380-0efd-11eb-9e19-06de84b93a5c.png)
* Modify /etc/yum.repos.d/CentOS-Base.repo so that the mirrorlist lines are commented out and the baseurl lines are not.
* `yum clean all`

New yum searches will now go through the proxy.