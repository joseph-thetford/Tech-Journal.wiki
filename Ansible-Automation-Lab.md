# Ansible Automation

## Setup

Three new machines:
* 1 Ubuntu system: "controller01" 10.0.5.90
* 2 CentOS systems: "ansible01" 10.0.5.91 and "ansible02" 10.0.5.92
* Connect them to the network
* Create DNS entries for each host

Create one "deployer" sudo user on each of the three new machines with the same password.
* _sudo useradd deployer_
* _sudo passwd deployer_

Install ansible on controller01
* _sudo apt-get install sshpass ansible python-pip python-setuptools -y_
* sudo pip install wheel pywinrm pywinrm[kerberos]

Give ansible01 and ansible02 deployer users passwordless sudo privilege
* _sudo usermod -aG wheel deployer_
* _vi /etc/sudoers.d/sys265_

`deployer    ALL=(ALL)    NOPASSWORD: ALL`

Create RSA keypair with a private key protected by a password as the deployer user on controller01.
* _ssh-keygen -t rsa -C "[keyname]"_

Copy Public Key to ansible01 and 02
* _ssh-coopy-id -i /path/publickey deployer@ansible01_

Set private key to only require a password every four hours
* _eval $(ssh-agent)_
* _ssh-add -t 14400_
* Enter Password

Create Ansible Subdirectory and Inventory File
* _cd /hoome/deployer_
* _mkdir -p ansible/roles_
* _cd ansible_
* _vi inventory.txt_
`ansible01-joe

ansible02-joe`

Confirm Ansible Connectivity using inventory.txt
* (from ansible directory) _ansible all -m ping -i inventory.txt_

Feed Command to both ansible hosts using inventory.txt
* _ansible all -a id -i inventory.txt_

Categorize hosts by type in inventory.txt under webmin tag
* _vi inventory.txt_
`ansible01-joe

[webmin]

ansible02-joe`


