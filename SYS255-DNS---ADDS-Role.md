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
* Computer name -> Change... -> `ad01-eitan` -> OK -> OK
* Restart
* Server Manager
* Manage -> Add Roles and Features -> Next -> Next -> Next
* Check Active Directory Domain Services -> Add Features
* Next -> Next -> Next
* Check "Restart the destination server automatically if required" -> Yes
* Install
* Wait