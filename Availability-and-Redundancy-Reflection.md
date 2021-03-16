# Problem 1:
Inconsistencies across VyOS firewall systems. These systems need to be reflective of eachother for every firewall that they have active. These settings need to remain consistent throughout firewall updates.

## Solution:
* Either manually configure settings on each firewall or use the configuration commands file from one of the firewalls as a script for configuring the other.
* Configure Ansible for future firewall configurations so that they are automatically applied to both firewalls.

# Problem 2:
While rsync works to back up files on a remote server, how will we know if the original files have been tampered with? My crontab scheduling gives administrators a 12 hour window to recognize that the files have been compromised and take appropriate action to halt the scheduled backup but that may not be enough time if they are not alerted.

## Solution:
Create a canary file that will send an alert if it is accessed. One can be created using Python (https://python.plainenglish.io/creating-file-canaries-with-python-2d3c279b2d7f). This will give administrators enough time to take appropriate action.

# Problem 3:
In order for the rsync backup scheduling via crontab to carry through, the client system needs to have passwordless SSH access to the backup servers. However, if the bad actor spreading malware has access to that client system, they will have that same passwordless access to the backup servers. Currently, I have scheduled the backup servers to only open their SSH port during backup time. However, this presents two problems:
* There is a whole minute in which the malicious actor can SSH in and potentially disable the scheduled closing of the port.
* Administrators will be unable to SSH into the backup server.

## Solution:
* Research a way to schedule so that only **passwordless* SSH is locked down while backup is not in progress.
* Find a way to close the time window where that passwordless SSH is open as much as possible. Every second counts.
* Set crontab on backup servers to schedule a brief closing of the SSH port after the backup is complete and passwordless SSH is disabled to kick off anybody who may have gained SSH access during that window of passwordless access.