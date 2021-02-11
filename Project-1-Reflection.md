# Week 1
## Basic Setup
No issues with initial set up of hosts

## Redundant Gateways
* Used this documentation to set up VRRP: https://docs.vyos.io/en/latest/configuration/highavailability/
* Had an issue where vyos 2 and vyos 1 both held a master position in the OPT vrrp group. Deleting and restoring the group on vyos2 appeared to resolve the issue.
* Sometime after testing vyos 2 on the LAN xubuntu-lan refused to connect to vyos1 and would only connect to vyos2. I never figured out why this was.

## SSH and HTTP port forwarding
* No issues with this

# Week 2

## SSH protected by MFA
* Used Google Authenticator
* Had issues with installing google authenticator. Reinstalling epel-release fixed this issue
* After initial configuration, web01 would not accept my password via ssh. Commenting out the auth/substack/password-auth line in /etc/pam/sshd fixed this issue. I tested a valid and invalid password  to make sure it wasn't accepting any old password.