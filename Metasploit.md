# Metasploit

## Getting started
Start PostgreSQL: `sudo service postgresql start`
* Verify: `ss -ant` and ensure port 5432 is listening

Initialize Metasploit PostgreSQL database: `sudo msfdb init`
* Only needs to be done once

Start Metasploit Console: `msfconsole`

## Metasploit Console
`help` or `?` to bring up the help menu

Workspaces:
* Add a workspace: `workspace -a [name of new workspace]`
* See workspaces: `workspace`
* Change workspace: `workspace [name of workspace]`

Execute and record nmap scan: `db_nmap`

Module searching:
* `search [term] port:[port number] type:[auxiliary, exploit, etc.]`
* when modules come up in search can type `use [result number]` to go to the module

Using modules:
* get variables: `info`
* change variables: `set [variable] [value]`
* launch module: `exploit`

## Finding Vulnerabilities
1. Get active services with nmap
2. Search for scanners for the port/service
3. Use the scanner to get the version of the service
4. Look the service up on Google
* Look for CVE numbers. CVEDetails.com is a good resource
5. Search for the CVE number in modules.
6. Use the module to exploit the vulnerability