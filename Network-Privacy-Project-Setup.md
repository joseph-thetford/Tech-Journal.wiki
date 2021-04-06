# Tor (Onion Routing)
## General Overview
### What is Tor?
[Tor](https://www.torproject.org/) is an open source service that utilizes onion routing to encrypt TCP traffic offering near-complete anonymity to its user.
### What does it solve?
Any normal traffic can be sniffed for data before it reaches its destination. This is mitigated by TLS, hiding the body of the data, but the source and destination IP address as well as the destination port are still very much visible. This is further mitigated by a Virtual Private Network that offers an encrypted virtual tunnel. However, if that VPN is ever compromised, your data is on display to the malicious actor as it would be crossing their own network. In addition, the VPN may have logged traffic that is now potentially accessible by the malicious actor.
### How does it work?
In this test scenrio, Tor will be running on the Ubuntu-lan system and connecting to the world wide web via Tor.
![image](https://user-images.githubusercontent.com/54678845/113723756-ab318000-96bf-11eb-8a58-59b7a2e0c939.png)
Ubuntu-lan holds three separate symmetric keys that each correspond with one held by a tor server. Before sending the packet, it will be encrypted by each of the keys in the reverse order of the path of nodes they correspond with that are taken to the final destination. As they cross each tor node the layers of encryption are decrypted (peeled away like an onion). 
* As the packet travels from the source to the first node, the only information that can be sniffed from it is the source IP address and the first node's IP address. 
* As the peeling packet travels from node to node, the only information able to be sniffed are the IP addresses of those nodes.
* When the peeled packet travels from the last node to the destination, the only information  able to be sniffed is the IP of the last node and the IP and destination port of the destination server.

For the response packet, the process is reversed. Nodes three, two, and one encrypt the packet as it crosses them in that order. When the thrice encrypted response packet arrives back at Ubuntu-lan, it has all three symmetric keys required to decrypt its contents.

This allows for travelling packets to only allow either the source or final destination of the communication to be visible to prying eyes, never both.
### What's the catch
* One of the the big detractors from Tor is how incredibly slow it is. This is not a solution for everyday use. It should be used when anonymity is paramount.
* Tor only works with TCP packets. No UDP or ICMP packets will travel over Tor.
* Many services block connections that they detect are using Tor or require Captcha verification.
## Objectives:
* Research and implement the Tor service on the Ubuntu-lan system.
* Test its use on the world wide web using https://api.ipify.org
* Implement Tor for use with the Firefox browser.
## Build Procedures
### Systems:
Ubuntu-lan:
* IP address: 10.0.5.6/24
* Software: Tor

VyOS:
* IP addresses:
    * WAN:10.0.17.22/24
    * LAN: 10.0.5.2/24
### Tor Installation and Initial Testing:
On Ubuntu-lan:
* Update available packages: `sudo apt update`
* Install Tor: `sudo apt install tor -y`
* Ensure that Tor is running on port 9050: `ss -nlt`
* Test https without Tor: `wget -qO - https://api.ipify.org; echo`

This shows the public IP address
* Test https with Tor: `torsocks wget -qO - https://api.ipify.org; echo`

If Tor is working correctly a different IP Address should be returned from the second wget command
* Enable torsocks for the current session: `source torsocks on`
* Disable Torsocks for the current session: `source torsocks off`
* Enable Torsocks permanently (not recommended): `echo ". torsocks on" >> ~/.bashrc`
### Configure Tor Control Port
* Set the Tor password:
    * `torpass=$(tor --hash-password "Passw0rd!")`
    * `printf "HashedControlPassword $torpass\nControlPort 9051\n" | sudo tee -a /etc/tor/torrc`
* Restart Tor: `sudo systemctl restart tor`
* Ensure that Tor is now running on both 9050 and 9051: `ss -nlt`
### Request a New Circuit (Works great as a bash script!):
* `source torsocks off`
* `torsocks wget -qO - https://api.ipify.org; echo`
* `echo -e 'AUTHENTICATE "Passw0rd!"\r\nsignal NEWNYM\r\nQUIT' | nc 127.0.0.1 9051`
* `torsocks wget -qO - https://api.ipify.org; echo`
### Configure browser to use Tor:
* Open the browser and go to network settings and set the following proxy settings:
![image](https://user-images.githubusercontent.com/54678845/113642725-8224d700-964e-11eb-84fe-c55aaa6901e1.png)
* You can then go to api.ipify.org. You should get the same address that you received from the most recent torsocks wget command.
## [Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2b8558bb-335f-4729-8fef-ad020022cf98)
## References:
* https://2019.www.torproject.org/about/overview.html.en
* https://2019.www.torproject.org/docs/faq.html.en
* https://ubuntuhandbook.org/index.php/2021/01/install-tor-tor-browser-ubuntu-20-10-20-04/
