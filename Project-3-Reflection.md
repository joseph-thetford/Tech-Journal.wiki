Partnered with Liam Kelly
# Week 1
## 2/16
* Decided on Python3 to create the ransomware with
* Decided to use the MGMT Windows server as the environment
* Watched the illustration and grasped the scope of the project
* Set meeting schedule
## 2/18
* Changed course to work on a Linux environment
* Started working on the ransomware
    * found modules within the cryptography package that will work for symmetric and asymmetric encryption
* Decided to use remote backup as a mitigation measure
    * Decided to use Rsync for backup
# Week 2
## 2/23
* Completed the encryption part of the ransomware
    * Code is able to encrypt the entirety of a directory
    * Implemented command line argument passing for the public key and directory selection
* Began working on the decryption code but to little success
    * We were able to get symmetric decryption to work but not the asymmetric decryption of the symmetric key

## 2/25
* We continued to try to get the asymmetric decryption to work but were ultimately unsuccessful.
* We were able to use Rsync to back up and restore our test directory.
* We completed the build documentation