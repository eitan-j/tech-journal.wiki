### Networking
* `ip addr` gives network info
* `ifconfig` gives network info
* `ping [addr]` test connectivity to [addr]
* `arp -a` shows ARP cache

### User
* `whoami` shows user
* `sudo -i` to become root
* `passwd` to change password

### Application
* `apt install [program]` installs [program]
  * adding `-y` to the end auto accepts any prompt

### DHCP
* `dhclient -r` releases DHCP IP address
* `dhclient` get new DHCP IP

### FTP
* `ftp addr`
* option `-i` "Turns off interactive prompting during multiple file transfers."
  * Not sure if this is relevant
* `put filename` to put file
* `ls` lists files and folders
* `get filename` to get file
* `passive` to enter passive mode
  * passive mode makes all inbound traffic to port 21