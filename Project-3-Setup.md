# SEC-440 Project 3: Ransomware and Mitigation
Collaborators: Liam Kelly and Joe Thetford

## Hosts:
* Xubuntu-lan: Target
* Web02: Backup server

## Software Used:
* Python 3
* RSync
## Ransomware:
To encrypt a directory with a given key: 

`python3 ransom.py [public key file] [directory]`

## Backups:
To back up directory (from Xubuntu-lan): 

`rsync -av --delete -e ssh [directory] champuser@10.0.5.101:/home/champuser/backuptest`

To restore directory (from web02): 

`rsync -av --delete -e ssh [backup directory] champuser@10.0.5.101:[path to original directory]`
    
[Demo]()

[Proof of Concept](https://github.com/joseph-thetford/SEC440-Project3)
***
Resources:
    https://nitratine.net/blog/post/asymmetric-encryption-and-decryption-in-python/#getting-a-key

    https://devqa.io/encrypt-decrypt-data-python/

    https://n0obit4.medium.com/how-to-create-your-first-ransomware-in-python-c04b56d73e39

    https://github.com/n0obit4/Namazu_Ransom/blob/main/Namazu_Crypter.py

    https://www.howtogeek.com/135533/how-to-use-rsync-to-backup-your-data-on-linux/ 