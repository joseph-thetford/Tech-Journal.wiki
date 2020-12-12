# System Details
## Honeypot Server:
* Hostname: cowrie01-joe
* IP Address: 172.16.50.6/29
* Gateway address: 172.16.50.2
* Operating System: CentOS 7

## "Attacking" System:
* Hostname: btv-joe
* IP Address:172.16.150.50
* Gateway address: 172.16.150.2
* Operating System: Windows 10

# Cowrie Setup

## Install Cowrie Dependencies

`yum install -y python-virtualenv git gcc`

## Change The SSH Port

since the honeypot will be accessible via port 22, we want to change the ssh port so that authorized users can still use ssh, just on a different port.

### Detour: Fix semanage

`yum whatprovides semanage` to see if something is missing

In this case it is policycoreutils-python-utils so I installed that with: 

`yum install policycoreutils-python`

### Change the SSH Port

1. `semanage port -a -t ssh_port_t -p tcp 222`

2. `sed -i -e 's/^#Port 22/Port 222/g' /etc/ssh/sshd_config`

3. `systemctl restart sshd`

### Allow the new port through the firewall

1. `firewall-cmd --add-port=222/tcp --permanent`

2. `firewall-cmd --reload`

### Add a user called cowrie

`useradd cowrie`

Don't bother giving it Root privileges. Cowrie cannot be run by Root.

Switch to the cowrie user: `su cowrie`

## Install the Cowrie honeypot in the cowrie home directory

Clone the Cowrie git directory: `git clone http://github.com/cowrie/cowrie`

Navigate to the new cowrie directory (/home/cowrie/cowrie/)

### Change Requirements.txt

Make a backup just in case: `cp requirements.txt requirements.txt.bak`

Edit requirements.txt so that they don't have a version number.

![image](https://user-images.githubusercontent.com/54678845/101993946-82a6f580-3c8c-11eb-96fb-28709d002d50.png)

Create a python environment called 'cowrie-env': `virtualenv --python=python2.7 cowrie-env`

Activate the environment:  `. cowrie-env/bin/activate

![image](https://user-images.githubusercontent.com/54678845/101994019-0a8cff80-3c8d-11eb-9f83-fc85fc895666.png)

Upgrade pip: `pip install --upgrade pip`

Install Cowrie Python library requirements: `pip install --upgrade -r requirements.txt`

Deactivate the environment: `deactivate .`

## Cowrie Server Initial Configuration

Navigate to /home/cowrie/cowrie/etc/ 

Make a copy of the cowrie.cfg.dist in the same directory called cowrie.cfg: `cp cowrie.cfg.dist cowrie.cfg`

### Configure cowrie from the new cowrie.cfg file to reflect the following:

* hostname = cowrieHONEYPOT-joe

![image](https://user-images.githubusercontent.com/54678845/101994294-66f11e80-3c8f-11eb-8c9f-bb659fd3ea90.png)

For testing purposes, make sure that the hostname in cowrie.cfg can be differentiated as a honeypot. We don't want to accidentally mess something up on the actual system when we thought it was the honeypot.
    
Take note of the log_path field just underneath the hostname

* interactive_timeout = 3600

![image](https://user-images.githubusercontent.com/54678845/101994246-f8ac5c00-3c8e-11eb-9257-9ecd65fa835f.png)

* timezone = same timezone as the rest of your network

![image](https://user-images.githubusercontent.com/54678845/101994474-aff5a280-3c90-11eb-8ca9-b58365fd4feb.png)

## Setting the Port

You may notice that you can change the listen_endpoints field to change the port that the honeypot is on but another way to do this is to port forward from port 22/tcp to port 222/tcp which cowrie runs on by default.

`firewall-cmd --add-forward-port=port=22:proto=tcp:toport=222 --permanent`

`firewall-cmd --reload`

## Start Cowrie

`bin/cowrie start`
* This can only be done by the cowrie user by default
* Cowrie cannot be started as Root

Check that the service is running as a sudo user: `ss -lntp | grep twistd`

# Quick Cowrie Test

## Allow for SSH

Make sure ssh is allowed through the LAN-to-DMZ firewall.

"Ssh" into the cowrie system from btv01

# Logging Cowrie