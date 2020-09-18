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