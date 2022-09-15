### Networking
* `ip addr` gives network info
* `ifconfig` gives network info (old)
* `ping x` test connectivity to x
  * add `-c1` to ping once
* `arp -a` shows ARP cache

### User
* `whoami` shows user
* `sudo -i` to become root
* `sudo x` to run x as root
* `passwd` to change password
* `exit` to exit

### Installing
* `apt install [program]` installs [program] (Debian based)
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

### Directories
* `cd` to change directory
  * `cd` by itself will go to home directory
  * `cd x` will go to file x
    * \x is a absolute directory
  * `cd --` to go to last directory
  * `cd ..` to go up a directory
* `ls` to list files
  * `ls -a` to list hidden files
* `pwd` for current directory

### Files
* `cat x` to view x file
* `cp x y` to copy x to y
* `rm x` to remove x
  * `rm -r x` to remove x directory and all in it

### General/Meta
* `!!` is your last command
  * `sudo !!` to run last command as root
* `fuck` to fix last command
* `man x` to show manual for x command
* `history` to show bash history
  * `history -c` to clear history
* `x | grep y` to search for y in the output of command x

### Fun
* `cbonsai`
* `cowsay x` to make cow say x
* `cmatrix`
* `fortune` for fortune
* `lolcat x` to view x file with rainbows
* `asciiquarium`