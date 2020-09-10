# Passive Recon Tools
## TheHarvester
### Syntax
_theHarvester -d [domain] -b [web source (google, bing, etc.)] -f [file location to save results]_

**(for more parameters: theHarvester -h)**

## DNSRecon
### Syntax
_dnsrecon -d [domain]_ 

**(for more parameters: dnsrecon -h)**

## Netcraft
### Usage
* Go to sitereport.netcraft.com
* Enter the domain into the search bar
* Results
## Metagoofil
### Syntax
_metagoofil -d [domain] -t [filetype] -l [number of searches] -n [number of files to find] -e [delay between searches in seconds] -o [directory to place results file]_

**(for more parameters: metagoofil -h)**

## Issues
* Google blocked searches when using theHarvester and Metagoofil after accidentally including the google dorks argument in a Harvest command. Reboot seemed to fix it.