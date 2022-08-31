* [Connect to vSphere](vSphere-Remote-Access-Spot-Check#setting-up-vsphere)
### Add network adapter
* Right click server -> Edit settings...
* Add new device -> Network Adapter
* Click on network -> Browse...
* Choose network
### Access server
* Power on server
* Launch web console
* Wait
### Choose adapters for WAN and LAN
* Check MAC addresses of network adapters
* `1` to assign interfaces
* `n` to not assign vlans
* Enter which device to be WAN and LAN
* `y` to proceed
* Wait
### Set WAN IP address
* `2` to assign IP address
* `1` for first device (WAN)
* `n` for no DHCP
* Enter IP address `10.0.17.113`
* `24` for 24 bit subnet mask
* `10.0.17.2` is upstream gateway
* `n` for no DHCP (IPV6)
* `<ENTER>` for no IPV6
* `n` to use https
### Set LAN IP address
* `2` to assign IP address
* `2` for second device (LAN)
* Enter IP address `10.0.5.2`
* `24` for 24 bit subnet mask
* `<ENTER>` for no upstream gateway
* `<ENTER>` for no IPV6
* `n` for no DHCP
* `n` to use https
### Make Windows user
* Change Windows 10 network adapter to connect to LAN
* Open Windows 10 VM
* Login with default account
* Right click This PC -> Properties -> Change Settings -> Change...
* Enter computer name `wks01-eitan`
* OK -> Close -> Restart Now
* Search `lusrmgr.msc`
* Right click Users -> New User...
* User name and Full name `eitan.jacobsohn-loc`
* Set password
* Deselect "User must..."
* Select "Password never expires"
* Click Users -> eitan.jacobsohn-loc -> Member Of -> Add...
* enter `WKS01-EITAN\Administrators` -> OK -> OK
* Log out and log into new account
### Setup Network (Windows 10)
* Control Panel -> Network and Internet -> Network and Sharing Center -> Ethernet0 -> Properties
* Click Internet Protocol Version 4 -> Properties
* Click "Use the following IP address:"
* Enter IP `10.0.5.100`
* Enter subnet mask `255.255.255.0`
* Enter default gateway `10.0.5.2`
* Enter DNS server `10.0.5.2`
* OK -> Close -> Close
### Setup Network (pfsense)
* `10.0.5.2` in browser
* Continue even if browser gives a warning
* Sign in
* Next -> Next
* Set hostname to `fw1-eitan`
* Set domain to `eitan.local`
* Set Primary DNS to `8.8.8.8`
* Next -> Next
* Uncheck "Block private networks from entering via WAN"
* Next -> Next
* Set admin password
* Next -> Reload

 