# Logging
## Log Organization
On log01, modify /etc/rsyslog.conf to reflect the following **recomments**:

![image](https://user-images.githubusercontent.com/54678845/93636910-b8587d00-f9c2-11ea-8384-ad3cd4de2943.png)

On log 01 create new file: /etc/rsyslog.d/03-sec350.conf:
1. `cd /etc/rsyslog.d`
2. `wget -c http://10.0.17.3/sec350-FA20/03-sec350.conf`

Repeat logging tests:
1. (on log01): `systemctl restart rsyslog`
2. (on web01): `logger -t SEC350 Testing from WEb01 to Log01 with Custom Rsyslog Config`
3. (on log01): `ls -lR --color /var/log/remote-syslog/`
4. (on log01): `cat /var/log/remote-syslog/web01-joe/[filename from previous results].log

## Web01 Authpriv Logging
1. On web01 modify /etc/rsyslog.d/sec350.conf to reflect the following:

    `user.notice @172.16.50.5`
    `authpriv.*  @172.16.50.5`

2. `systemctl restart rsyslog`

You can now see SSH attempts to connect to web01

## Fw01 authpriv Config
1. (On fw01): `set system syslog host 172.16.50.5 facility authpriv level info`
2. `commit` and `save`
3. logout and log back in to send authentication events to log01

## Splunk on log01
Download and install:
1. (on log01): `wget -c http://10.0.17.3/sec350-FA20/splunk-8.0.5.rpm`
2. `rpm ivh splunk-8.0.5.rpm` to install Splunk

Start:
1. `cd /opt/splunk/bin`
2. `./splunk start --accept-license`

    (Set Splunk credentials. **DO NOT FORGET**)

3. `./splunk enable boot-start`

Allow splunk through firewall: 
1. `firewall-cmd --add-port=8000/tcp --permanent`
2. `systemctl restart firewalld`

You can now access the Splunk UI on rw01 by browsing to 172.16.50.5:8000

## Get data in Splunk
1. Go to settings > Data Inputs > Files and Directories > New Local File and Directory

2. Input **/var/log/remote-syslog** in the File or Directory field

Remember the following:
* Select Operating System, linux_messages_syslog as a source type
* Select segment 4 in path
* Create new index: remote-syslog

## Enable SSH on fw01
1. (on fw01): `set service ssh listen-address 10.0.17.150`
2. `commit` and `save`

## Generate auth logs on fw01 and log01
1. SSH into the jumpbox via PuTTY on the viewportal VDI (NOT cyber.local RDP): 192.168.4.32:2222
2. login using cyber.local credentials
3. `ssh vyos@10.0.17.140`
4. `ssh joe@172.16.50.3`
5. logger -t SEC350 "SSH from SEC350.Cyberr.Local -> FW01 -> WEB01"

This will show up in splunk when the following search parameters are entered:

`index="remote-syslog" process=sshd "fw1-joe" OR "web01-joe"`

## New VyOS User
1. (on fw01) `configure`
2. `set system login user [name] full-name "[full name]"`
3. `set system login user [name] authentication plaintext-password [password]`
4. `commit` and `save`
5. `exit`
6. `sudo usermod -aG root joe`

## RSA SSH keypair
1. (on client system): `ssh-keygen -t rsa`

    Enter new password, don't forget it
2. ssh-copy-id [user]@[host address]
