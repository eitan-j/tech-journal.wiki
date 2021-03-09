## Week 1

### Lab 1-1
* [`ipconfig`](Windows-Commands#user-content-networking:~:text=ipconfig,-gives) gives network info
* [`ipconfig /all`](Windows-Commands#user-content-networking:~:text=ipconfig%20%2Fall) gives more ip info
* [`ping [addr]`](Windows-Commands#user-content-networking:~:text=ping%20%5Baddr%5D) test connectivity to [addr]
* [`tracert [addr]`](Windows-Commands#user-content-networking:~:text=tracert%20%5Baddr%5D) shows hops to [addr]
* [`nslookup [addr]`](Windows-Commands#user-content-networking:~:text=nslookup%20%5Baddr%5D) requests info for [addr] from DNS
* Command prompt
  * Win+R
  * cmd
  * Enter

## Week 2

### Lab 2.1
* Connect to Xubuntu VM
  * [[https://viewportal.champlain.edu]]
  * Remote Student VDI
  * [[https://vcenter01.cyber.local]]
* [`passwd`](Linux-commands#user-content-user:~:text=passwd) to change password
* [[Add user in Xubuntu]]
* [`whoami`](Linux-commands#user-content-user:~:text=whoami) to show user
* [`sudo -i`](Linux-commands#user-content-user:~:text=sudo%20%2Di) to become root
* [`ip addr`](Linux-commands#user-content-networking:~:text=ip%20addr) and [`ifconfig`](Linux-commands#user-content-networking:~:text=ifconfig) for network info
* [`ping [addr]`](Linux-commands#user-content-networking:~:text=ping%20%5Baddr%5D) test connectivity to [addr]
* [`arp -a`](Linux-commands#user-content-networking:~:text=arp%20%2Da) to show ARP cache

### Lab 2.2
* Installed wireshark
  * [`apt install [program] -y`](Linux-commands#user-content-application:~:text=apt%20install) to install program
* Added eitan to wireshark group
* Relogged
* Used wireshark

## Week 4

### Lab 4.1
* Assigned [IP addresses](Packet-Tracer#assign-ip-address-to-pc) and [gateway addresses](Packet-Tracer#assign-default-gateway-to-pc) to PCs
* [Assigned IP addresses to switch](Packet-Tracer#assign-ip-address-to-switch)

### Lab 4.2
* [Switch CLI](Packet-Tracer#switch-cli)

### Lab 4.3
* Used [simulation mode](Packet-Tracer#simulation-mode)
* [Saved router config](Packet-Tracer#save-router-config-in-nvram)

## Week 5

### Lab 5.2
* [Spreadsheet](https://docs.google.com/spreadsheets/d/1AwLTwva0lfN9g6fDQ5kiRPvvarY1v1vVf4L8U4WxFKc)
* [Added serial ports to routers](Packet-Tracer#add-component)
* Notes
  * Remember to [save NVRAM](Packet-Tracer#save-router-config-in-nvram) before restarting
  * Packet tracer will _sometimes_ automatically guess the correct Subnet Mask
  * Remember to turn on router interfaces

## Week 6

### Lab 6.1
* Modified previous network with [VLSM](Terminology#vlsm)
* Switched to RIP v2