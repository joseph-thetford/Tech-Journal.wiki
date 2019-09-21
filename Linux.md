# Common Linux Commands/Configuration
## Navigation
* cd - Change directory, can be followed by either a directory within the current directory, a specific directory (example: /home/joe/sys255/assignments), or .. to move up one directory
* ls - Shows the contents of the current directory
    * -l - shows more info on the contents
* tree - Shows the contents of the directory and every directory within until no more directories can be shown.
* ~ - shortcut to the home directory
* sudo - execute command with root privileges.
    * -i - Remain in root until 'exit' command
* history - shows all command inputs since .bash_history was cleared
    * | head -n x - shows the last x entries in .bash history
* cat - view the contents of a file
## Configuration
* useradd **(username)** - creates a new user for the system
* passwd **(username)** - creates or changes a password for the specified user
* nmtui - opens a GUI for configuring network settings
    * Set static IP address via nmtui: Edit a Connection > (select interface) > From here changes can be made to the IP address, Gateway, DNS server(s), and search domains. Make sure IPv4 Configuration is set to manual for a static IPv4 address.
## File Permissions
* ls -ld - view permissions of a directory (but not its contents)
    * r - read
    * w - write
    * x - execute (traverse a directory)
* groupadd (group name) - creates a new group that users can be assigned to.
* usermod -aG **(group name) (user name)** - adds user to the group
* (as root): su - **(username)** - impersonate another user
* echo **(text)** > **(file)** - writes over a file
    * ">>" to append
* chgroup **(group name)** - /**(directory)**/ - apply group to the directory
* chmod g+w **(directory or file)** - allow group to write to directory/file
* chmod o-rwx **(directory/file)** - cuts off permissions for others
    * replace end with * to apply to all files in the current directory.
* File permissions can also be configured with binary
    * u g o
    * x w r
    * 1 2 4
        * Example: chmod 741 #user has all three permissions, group has read permissions, others only have execute permissions.