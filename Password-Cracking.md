# Password Cracking
Tools used: scp, unshadow, Jon the Ripper

## Process
1. Copy /etc/passwd and /etc/shadow from the target to a directory on the local Kali system.
* Using scp is an effective way to do this: `scp [options] [user]@[source host]:[path to target file] [usder]@[destination host]:[path to desired copy location]`
* Root permission is needed to move shadow
2. On Kali **as root**: use unshadow with the copied passwd and shadow files:
* `umask 077`
* `unshadow [copied passwd file] [copied shadow file] > mypasswd`
3. Use John the Ripper with the mypasswd file: `sudo john mypasswd`
* After the first few minutes, John the Ripper will have (hopefully) cracked what passwords it could using its wordlist.
    * At this point, stop the process.
4. Show all the results: `sudo john --show mypasswd`
* Passwords will be shown in the second column

More found here: https://www.openwall.com/john/doc/EXAMPLES.shtml

## Configuration
Configuration file for John the Ripper can be found at: /etc/john.conf
* Wordlist = [path to wordlist file]


More found here: https://www.openwall.com/john/doc/CONFIG.shtml
