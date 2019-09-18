# Secure Shell
## Introduction
Secure Shell (SSH) is used to open a system's terminal remotely.
* Default SSH port: 22
## How to connect
On the controlling host:
* Open Terminal/Powershell
* Enter: ssh [username]@[ip address or host name]
## How to disable root privileges for SSH access:
On the system potentially being controlled:
* vi /etc/ssh/sshd_config
* Change Line PermitRootLogin **yes**
    * to **no**
* systemctl restart ssh