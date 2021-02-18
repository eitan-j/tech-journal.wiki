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
* `switch>` is non-admin mode
* `switch#` is admin mode
* `switch(config)#` is config mode
* `exit` to exit config mode
* `enable` to enter admin mode
* `switch#show mac-address table` to show MAC address table