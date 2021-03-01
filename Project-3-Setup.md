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
### Manual:
To back up directory (from Xubuntu-lan): 

`rsync -av --delete -e ssh [directory] champuser@10.0.5.101:/home/champuser/backuptest`

To restore directory (from web02): 

`rsync -av --delete -e ssh [backup directory] champuser@10.0.5.101:[path to original directory]`

### Automated Setup:
1. Create ssh keypair on xubuntu-lan: `ssh-keygen -t rsa -C "rsync"`
    * Give no password
2. Copy the public key to web02: `ssh-copy-id -i [public key] champuser@10.0.5.101`
3. Change ssh port on web02 `sudo nano /etc/ssh/sshd_config` and restart sshd `sudo systemctl restart sshd`
4. Open new ssh port on web02: `sudo firewall-cmd --add-port=42424/tcp --permanent` and `sudo firewall-cmd --reload`
5. On xubuntu-lan edit the crontab as champuser `crontab -e` and enter the following:
![image](https://user-images.githubusercontent.com/54678845/109240817-2c832200-77a6-11eb-813c-66ebddac0396.png)
6. On Web02 as root edit the crontab: `crontab -e` and enter the following:
![image](https://user-images.githubusercontent.com/54678845/109240591-bbdc0580-77a5-11eb-9f7e-31bbb843bff8.png)

This will automatically back up the directory. Between the backups ssh will be locked down on web02. Ideally backuptest 1 and 2 would be on two different servers but for testing purposes they are both on web02. The automated backups have a twelve hour discrepancy in case a ransomware attack takes place before one of the designated backup times.
***
## Test
1. Verify that the files in the test and backuptest directories hold different contents
2. Back up the test/ directory to backuptest: (From xubuntu-lan:/home/champuser/Desktop/): `rsync -av --delete -e 'ssh -p 42424' test/ champuser@10.0.5.101:/home/champuser/backuptest1/`
3. Encrypt the contents of the test directory: (From xubuntu-lan:/home/champuser/Desktop/): `python3 SEC440-Project3/ransom.py public.pem test/
4. Verify that the contents of the test/ directory have been encrypted.
5. Restore the files from the backup: (From web02:/home/champuser): `rsync -av --delete -e 'ssh -p 42424' backuptest1 champuser@10.0.5.101:/home/champuser/Desktop/test/`
6. Verify that the files have been restored on xubuntu-lan:/home/champuser/Desktop/test/

***
[Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=36195e69-c821-452d-bf1f-acde01082462)

[Proof of Concept](https://github.com/joseph-thetford/SEC440-Project3)
***
### Resources:
* https://nitratine.net/blog/post/asymmetric-encryption-and-decryption-in-python/#getting-a-key
* https://devqa.io/encrypt-decrypt-data-python/
* https://n0obit4.medium.com/how-to-create-your-first-ransomware-in-python-c04b56d73e39
* https://github.com/n0obit4/Namazu_Ransom/blob/main/Namazu_Crypter.py
* https://www.howtogeek.com/135533/how-to-use-rsync-to-backup-your-data-on-linux/ 