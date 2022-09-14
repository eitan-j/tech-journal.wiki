### CentOS Server
* Connect to LAN network
* Turn on and Sign in
* `nmtui`
* Select Edit a connection
* Choose device
* Select <Automatic> next to IPv4 configuration -> Manual
* Select <Show> next to IPv4 configuration
* Enter config
  * Address `10.0.5.3/24`
  * Gateway `10.0.5.2`
  * DNS servers `10.0.5.5`
  * Search domains `eitan.local`
* OK -> Back
* Set system hostname `dhcp01-eitan` -> OK -> Quit
### Add new superuser
* `useradd eitan`
* `passwd eitan`
* Set password
* `usermod -aG wheel eitan`
* `exit`