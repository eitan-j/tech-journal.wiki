* Change AD server network adapter to LAN
* Power on AD server
* Wait
* OK
* Create new password
* OK
* Start "Server Manager"
* Close popup
* "Local Server" -> "Ethernet0"
* Right click Ethernet0 -> "Internet Protocol Version 4" -> Properties
* Enter new IP info
* OK -> Close
* Computer name -> Change... -> `ad01-eitan` -> OK x2
* Restart
* Server Manager
* Manage -> Add Roles and Features -> Next x3
* Check Active Directory Domain Services -> Add Features
* Next x3
* Check "Restart the destination server automatically if required" -> Yes
* Install
* Wait
* "Promote this server to a domain controller"
* "Add a new forest"
* `eitan.local`
* Next
* Create DSRM password
* Next x5 -> Install