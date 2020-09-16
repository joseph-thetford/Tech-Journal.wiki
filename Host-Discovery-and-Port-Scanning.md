# Host Discovery and Port Scanning
## NMAP
* Find a list of live hosts on the fast ICMP blocking 192.168.4.240/28 network: `nmap 192.168.4.240/28 -Pn -T5 -PS`
* SYN scan for port 80 using a file: `sudo nmap -iL hostList.txt -sS -p 80 -T5
* Run an OS detection Scan against a few servers on the network: `sudo nmap 192.168.4.240-246 -O --osscan-limit --max-os-tries 2 -Pn -T5 -p 80,22,2222,443`
* Comprehensive port scan of hosts on the network: `nmap 192.168.4.241-246 -p 1-10000 -T5 -Pn
