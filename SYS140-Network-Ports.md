SUBMISSION: Open a command prompt and run the command
ipconfig /all
and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.
<pre>
Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Killer Wireless-n/a/ac 1535 Wireless Network Adapter
   Physical Address. . . . . . . . . : **9C-B6-D0-C5-96-C5
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::cd0f:dbe2:d8a3:9e95%10(Preferred)
   IPv4 Address. . . . . . . . . . . : **69.5.123.14(Preferred)
   Subnet Mask . . . . . . . . . . . : **255.255.255.128
   Lease Obtained. . . . . . . . . . : Sunday, November 8, 2020 3:53:41 PM
   Lease Expires . . . . . . . . . . : Sunday, November 8, 2020 4:33:18 PM
   Default Gateway . . . . . . . . . : **69.5.123.1
   DHCP Server . . . . . . . . . . . : 204.13.41.66
   DHCPv6 IAID . . . . . . . . . . . : 261928656
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-26-94-74-A0-9C-B6-D0-C5-96-C5
   DNS Servers . . . . . . . . . . . : 204.13.41.10
                                       204.13.41.13
                                       204.13.40.14
   NetBIOS over Tcpip. . . . . . . . : Enabled
</pre>
SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.  

<pre> 192.168.1.33 - 192.168.1.62 </pre>

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

<pre> 192.168.4.1 - 192.168.4.254 </pre>

SUBMISSION: What is the nmap command displayed in the Command window?

<pre> nmap -sn 192.5.123.1 - 192.5.123.126 - disable </pre>

SUBMISSION: Look at the Nmap Options Summary Page. What does the option –sn specify?

<pre> Ping Scan - disable port scan </pre>

