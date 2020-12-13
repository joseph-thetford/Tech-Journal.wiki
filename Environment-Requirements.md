# Segmented Network with 1+ firewalls: LAN, WAN, DMZ, MGMT
The project uses the edge01 firewalls between DMZ and LAN as well as fw-mgmt

# Default systems part of log feeds

# Firewalls are default deny with only critical communications being allowed zone to zone
## EDGE01:
### DMZ-to-LAN:
![image](https://user-images.githubusercontent.com/54678845/102003112-22867280-3cd1-11eb-8b65-f1ce9ef4364e.png)
![image](https://user-images.githubusercontent.com/54678845/102003186-f91a1680-3cd1-11eb-9c68-df2b33fb643e.png)

### LAN-to-DMZ:
![image](https://user-images.githubusercontent.com/54678845/102003200-21097a00-3cd2-11eb-8307-06892485e48b.png)
![image](https://user-images.githubusercontent.com/54678845/102003214-4c8c6480-3cd2-11eb-8a16-96bcc5fcbbdd.png)
![image](https://user-images.githubusercontent.com/54678845/102003220-629a2500-3cd2-11eb-9ad4-7151277d97fb.png)

### DMZ-to-WAN
![image](https://user-images.githubusercontent.com/54678845/102015623-b6d0f380-3d2a-11eb-8c8e-a0537a926a44.png)

### WAN-to-DMZ
![image](https://user-images.githubusercontent.com/54678845/102015639-d700b280-3d2a-11eb-911a-413185ccbe10.png)

### LAN-to-WAN
![image](https://user-images.githubusercontent.com/54678845/102015710-31017800-3d2b-11eb-9c5c-10db05cc310e.png)

### WAN-to-LAN
![image](https://user-images.githubusercontent.com/54678845/102015780-948ba580-3d2b-11eb-8b16-64ae3991a8e6.png)

### LAN-to-VPN
![image](https://user-images.githubusercontent.com/54678845/102015891-24c9ea80-3d2c-11eb-897f-20fd05a9f4fb.png)

### VPN-to-LAN
![image](https://user-images.githubusercontent.com/54678845/102015910-3c08d800-3d2c-11eb-895a-f1fc3e773278.png)

### VPN-to-DMZ
![image](https://user-images.githubusercontent.com/54678845/102015973-8f7b2600-3d2c-11eb-9eec-3d5e5af9ea22.png)

### DMZ-to-VPN
![image](https://user-images.githubusercontent.com/54678845/102015989-a1f55f80-3d2c-11eb-851b-14407002117e.png)

## FW-MGMT: 
### LAN-to-MGMT:

![image](https://user-images.githubusercontent.com/54678845/102003036-7a70a980-3cd0-11eb-9db5-bed4f93442e5.png)

![image](https://user-images.githubusercontent.com/54678845/102003052-98d6a500-3cd0-11eb-8baa-382ad3fa7a9b.png)

![image](https://user-images.githubusercontent.com/54678845/102003056-b3108300-3cd0-11eb-8f23-25dc0e6dfb3c.png)

### MGMT-to-LAN:

![image](https://user-images.githubusercontent.com/54678845/102003249-ea802f00-3cd2-11eb-80d5-6396e719b61f.png)

# Any alert or detection that is found by the deployed security control should be logged and seen in a dashboard
Requirement not met

# There are feeds for firewall denies
![image](https://user-images.githubusercontent.com/54678845/102018363-cfe1a080-3d3a-11eb-9183-500fa4ab5a96.png)

![image](https://user-images.githubusercontent.com/54678845/102018445-454d7100-3d3b-11eb-9b43-34cbb99f793b.png)


# There is an integrated SIEM, ideally not Splunk
This requirement was not met.