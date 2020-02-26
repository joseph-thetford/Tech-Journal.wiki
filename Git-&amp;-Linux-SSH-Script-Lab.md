# Git & Linux SSH Script
## Git on Docker
Install Git
* sudo apt update
* sudo apt install git

Clone Git Repository
* git clone https://github.com/joseph-thetford/Tech-Journal

Create Directory Structure
* /home/joe/Tech-Journal/SYS265/docker01

Add, Commit Push
* git add [content]
* git commit -m "[message]"
* git push

Always remember: 
* pull > make change > push
* make changes on one system at a time
* "git checkout" can restore files changed since last pull

## Git on Windows
* On browser navigate to git-scm.com/download/win
* Download and install 64-bit version
    * Commands are the exact same in tthis interface

Sidenote: get hostname in text file with "echo $HOSTNNAME > [file]"

## Hardening SSH
Create RSA Keypair on web01
* ssh-keygen -t rsa -C "[keyname]"

Copy **public** key to github repo
* cp /home/joe/.ssh/id_rsa.pub /home/joe/Tech-Journal/SYS265/public-keys
* remember to add, commit, push

SSH Hardening Script
* On client system (docker01) pull git repository

"Create RSA User" Script:

https://github.com/joseph-thetford/Tech-Journal/blob/master/SYS265/secure-ssh.sh


