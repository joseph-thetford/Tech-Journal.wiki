# Configuring Firewall with Powershell
Source: https://4sysops.com/archives/managing-the-windows-firewall-with-powershell/

## Display Rules
* Get-NetFirewallRule -DisplayGroup **"Rule Name"**

## Action and direction:
* Get-NetFirewallRule -Action **(Allow/block)** -Direction **(inbound/outbound)** 

##Disable Rule
Disable-NetFirewallRule **"Rule Name"**