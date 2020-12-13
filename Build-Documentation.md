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

## Logging System:
* Hostname syslog01-joe
* IP Address:172.16.200.10
* Gateway Address: 172.16.200.2

# Cowrie Setup

## Install Cowrie Dependencies

`yum install epel-release`

`yum install -y python-virtualenv gcc libffi-devel python-devel openssl-devel git python-pip pycrypto`

`pip install configparser pyOpenSSL tftpy twisted==15.2.0 `

## Change The SSH Port

since the honeypot will be accessible via port 22, we want to change the ssh port to 222 so that authorized users can still use ssh, just on a different port.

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

Create a python environment called cowrie-env: `virtualenv --python=python3 cowrie-env`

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
    
Take note of the log_path variable just underneath the hostname

* interactive_timeout = 3600

![image](https://user-images.githubusercontent.com/54678845/101994246-f8ac5c00-3c8e-11eb-9257-9ecd65fa835f.png)

* timezone = same timezone as the rest of your network

![image](https://user-images.githubusercontent.com/54678845/101994474-aff5a280-3c90-11eb-8ca9-b58365fd4feb.png)

## Setting the Port

You may notice that you can change the listen_endpoints value to change the port that the honeypot is listening on but another way to do this is to port forward from port 22/tcp to port 222/tcp which cowrie runs on by default.

`firewall-cmd --add-forward-port=port=22:proto=tcp:toport=2222 --permanent`

`firewall-cmd --reload`

![image](https://user-images.githubusercontent.com/54678845/101996266-dcb0b680-3c9e-11eb-9cf7-47a7678dce36.png)

## Start Cowrie

From the cloned cowrie directory: `bin/cowrie start`
* Only the cowrie user can start cowrie by defaultexit
* Cowrie cannot be started as Root

Check that the service is running with: `ss -lntp | grep twistd` and `bin/cowrie status`

## Create basic filesystem

Stop cowrie: `bin/cowrie stop`

Delete existing empty filesystem: `rm share/cowrie/fs.pickle`

Create a new slightly more robust filesystem: `bin/createfs -l honeyfs -o share/cowrie/fs.pickle -v`

Start Cowrie: `bin/cowrie start`

# Quick Cowrie Test

## Allow for SSH

Make sure ssh is allowed through the LAN-to-DMZ firewall.

"Ssh" into the cowrie system from btv01
* make sure that you delete any known_host entries that would have been created by connecting to the system previously.

![image](https://user-images.githubusercontent.com/54678845/102001431-34abe500-3cc0-11eb-9d94-f26c60ab74ef.png)

# Logging Cowrie

Navigate to the Splunk webUI on srv01

Go to Settings > Data Inputs > HTTP Event Collector

Add a new token named cowrie
* Assign it a _json source type
* Give it a new index called cowrie

![image](https://user-images.githubusercontent.com/54678845/102002234-72147080-3cc8-11eb-9da5-f6d2aecec3ea.png)

Note the Token Value field.

Back on the cowrie system configure the [output_splunk] section of the cowrie.cfg file to reflect the following:

!![image](https://user-images.githubusercontent.com/54678845/102002347-a5a3ca80-3cc9-11eb-8f22-3cc35a1232d3.png)

But use the token value noted earlier for the token value here.

# End of the Line
This is unfortunately where I was unable to get the syslog to receive the logs. One of the methods I tried made me have to start over from scratch, giving me little time to do much more.

***

# Relevant Firewall Configurations

## EDGE01:
DMZ-to-LAN:

![image](https://user-images.githubusercontent.com/54678845/102022740-bfd7ba00-3d56-11eb-872c-1cab0ec78dbb.png)

![image](https://user-images.githubusercontent.com/54678845/102003186-f91a1680-3cd1-11eb-9c68-df2b33fb643e.png)

LAN-to-DMZ:

![image](https://user-images.githubusercontent.com/54678845/102003200-21097a00-3cd2-11eb-8307-06892485e48b.png)

![image](https://user-images.githubusercontent.com/54678845/102003214-4c8c6480-3cd2-11eb-8a16-96bcc5fcbbdd.png)

![image](https://user-images.githubusercontent.com/54678845/102003220-629a2500-3cd2-11eb-9ad4-7151277d97fb.png)

## FW-MGMT: 
LAN-to-MGMT:

![image](https://user-images.githubusercontent.com/54678845/102003036-7a70a980-3cd0-11eb-9db5-bed4f93442e5.png)

![image](https://user-images.githubusercontent.com/54678845/102003052-98d6a500-3cd0-11eb-8baa-382ad3fa7a9b.png)

![image](https://user-images.githubusercontent.com/54678845/102003056-b3108300-3cd0-11eb-8f23-25dc0e6dfb3c.png)

MGMT-to-LAN:

![image](https://user-images.githubusercontent.com/54678845/102003249-ea802f00-3cd2-11eb-80d5-6396e719b61f.png)

## COWRIE SYSTEM

![image](https://user-images.githubusercontent.com/54678845/102022574-c74a9380-3d55-11eb-8bae-11fd9d2c89d0.png)

## SYSLOG SYSTEM

![image](https://user-images.githubusercontent.com/54678845/102022635-21e3ef80-3d56-11eb-9b96-80f8d53e2db3.png)

# Sources

https://cowrie.readthedocs.io/en/latest/INSTALL.html#step-1-install-dependencies

https://cowrie.readthedocs.io/en/latest/splunk/README.html 

https://medium.com/@mt46/how-to-setup-a-ssh-honeypot-server-f16dee29dcef 

https://www.tecmint.com/fix-semanage-command-not-found-in-centos-rhel/ 

https://blog.tinned-software.net/change-ssh-port-in-centos-with-selinux/ 

https://leifdreizler.com/2016/Installing-Cowrie/ (https://web.archive.org/web/20200926210410/https://leifdreizler.com/2016/Installing-Cowrie/)
