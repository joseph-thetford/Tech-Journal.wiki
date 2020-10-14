# Enterprise DNS

## DNS on Windows Server
Set up DNS on mgmt01. You know how to do this. If you need a refresher: [[DNS]].
* During set up, on the forwarders window, set the forward DNS to the original fw01 LAN interface 172.16.150.2

Set all hosts to get DNS service from mgmt01, including mgmt01 itself.

## Firewalls
Make the firewalls reflect the following rules and service settings (includes ssh allowance):
### fw01:
LAN-to-DMZ:
![image](https://user-images.githubusercontent.com/54678845/96007191-42520500-0e0c-11eb-83a7-78d5bfcda3a3.png)
![image](https://user-images.githubusercontent.com/54678845/96007326-61e92d80-0e0c-11eb-922c-69717b7c8a3a.png)

DMZ-to-LAN:
![image](https://user-images.githubusercontent.com/54678845/96007696-bdb3b680-0e0c-11eb-975e-0dfd1fc9ebef.png)

Services:
![image](https://user-images.githubusercontent.com/54678845/96007889-f489cc80-0e0c-11eb-907b-9f6327dc130e.png)


### fw-mgmt:
LAN-to-MGMT:
![image](https://user-images.githubusercontent.com/54678845/96008091-3155c380-0e0d-11eb-8acc-5c78223e2c62.png)

Services:
![image](https://user-images.githubusercontent.com/54678845/96008340-75e15f00-0e0d-11eb-8f31-d762c1a19e8d.png)
