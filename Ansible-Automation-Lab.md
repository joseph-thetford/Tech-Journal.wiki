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

## Installing Ansible
Install ansible on controller01
* _sudo apt-get install sshpass ansible python-pip python-setuptools -y_
* sudo pip install wheel pywinrm pywinrm[kerberos]

Give ansible01 and ansible02 deployer users passwordless sudo privilege
* _sudo usermod -aG wheel deployer_
* _vi /etc/sudoers.d/sys265_

`deployer    ALL=(ALL)    NOPASSWORD: ALL`

## Encryption
Create RSA keypair with a private key protected by a password as the deployer user on controller01.
* _ssh-keygen -t rsa -C "[keyname]"_

Copy Public Key to ansible01 and 02
* _ssh-copy-id -i /path/publickey deployer@ansible01_

Set private key to only require a password every four hours
* _eval $(ssh-agent)_
* _ssh-add -t 14400_
* Enter Password

## Ansible Setup
Create Ansible Subdirectory and Inventory File
* _cd /hoome/deployer_
* _mkdir -p ansible/roles_
* _cd ansible_
* _vi inventory.txt_

`ansible01-joe`

`ansible02-joe`

Confirm Ansible Connectivity using inventory.txt
* (from ansible directory) _ansible all -m ping -i inventory.txt_

Feed Command to both ansible hosts using inventory.txt
* _ansible all -a id -i inventory.txt_

Categorize hosts by type in inventory.txt under webmin tag
* _vi inventory.txt_

`ansible01-joe`

`[webmin]`

`ansible02-joe`

You can now target the webmin tagged host(s) with the previous ansible commands by inserting the "webmin" parameter after "ansible".

## Webmin Setup
Install Webmin playbook from Ansible Galaxy
* _ansible-galaxy install semuadmin.webmin -p roles/_
* _vi webmin.yml_
* Playbook file can be found here: https://github.com/joseph-thetford/Tech-Journal/blob/master/SYS265/controller/webmin.yml

Execute the Webmin Playbook
* ansible-playbook -i inventory.txt roles/webmin.yml

You can now login to Webmin by navigating to ansible02.joe.joe.local:10000 in your browser

## Ansible on MGMT
Pull Ansible Agent from GitHub
* (On mgmt01 in Powershell) _wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1_

Execute Ansible Configuration Script
* Run Powershell as Administrator
* _Unblock-File.\ansible.ps1_
* _.\ansible.ps1 -Verbose_

Create Windows Variables in Ansible
* (On controller01 in the ansible directory) _vi inventory.txt_
* Reference inventory.txt: https://github.com/joseph-thetford/Tech-Journal/blob/master/SYS265/controller/inventory.txt

Configure chocolatey for installing/uninstalling software on Windows
* (On controller01 in roles directory) _vi windows_software.yml_
* Reference windows_software.yml: https://github.com/joseph-thetford/Tech-Journal/blob/master/SYS265/controller/windows_software.yml
    * Under win_chocolatey, you can set the names of the software that you want to act upon and whether you want to install or uninstall (present/absent) them.

Execute Playbook
* (on controller01) _ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass_