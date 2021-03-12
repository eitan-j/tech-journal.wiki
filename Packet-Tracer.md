### Assign IP address to PC
* Click PC Icon
* Click Config
* Click Interface name (FastEthernet0 or similar)
* Enter IPv4 address and subnet

### Assign default gateway to PC
* Click PC Icon
* Click Config
* Click Settings
* Enter default gateway IP address
* Default gateway should be IP address of connection to network switch

### Assign IP address to switch
* Click switch icon
* Click Config
* Click desired interface
* Enter IP address and subnet mask
* IP address should be the same as the default gateway of the connected device

### Switch CLI
* `hostname>` is non-admin mode
* `hostname#` is admin mode
* `hostname(config)#` is config mode
* `exit` to exit config mode
* `enable` to enter admin mode
* `show mac-address table` to show MAC address table

### Router CLI
* `copy running-config startup-config` to save config in NVRAM

### Simulation Mode
* Click Simulation button
* Click Show All/None
* Click Edit Filters
* Choose desired protocols

### Save router config in NVRAM
* Click router icon
* Click Config
* Click Save
* Equivalent command is `copy running-config startup-config`

### Add component
* Click device icon
* Save device config if needed
* Physical
* Click power switch/button
* Click desired component
* Drag component into desired slot
* Click power switch/button

### Enable RIP v2
* Click router icon
* Click CLI
* `enable`
* `config t`
* `router rip`
* `version 2`
* `network ipaddress`