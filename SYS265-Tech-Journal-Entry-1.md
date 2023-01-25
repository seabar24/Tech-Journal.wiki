This week was setting up routes and windows operation on our network. 

The main configuration involves the firewall having two interfaces, em0 - 10.0.17.111/24 as the WAN and em1 - 10.0.5.2/24 for the LAN with WAN upstream gateway being 10.0.17.2. 

Next is the settings for wks01 which is on the LAN network, which is 10.0.5.100/24 and the Default Gateway/DNS being 10.0.5.2 and a hostname of wks01-sean. After the connection is made, pfsense was set up by using the LAN ip address for the firewall in a browser to setup a pfsense user. The hostname for pfsense/firewall server is fw01-sean in the sean.local domain, and a Primary DNS server being 8.8.8.8. wks01 is also a part of the sean.local domain. 

Next is the AD server which is a windows server. Using sconfig in AD, the ip is: 10.0.5.5/24 with Default Gateway/Preferred DNS being 10.0.5.2 and the computer name being ad01-sean. The AD server has AD-Domain-Services installed with Management Tools and also has installed the ADDS-Forest with the Domain Name of sean.local.

Next is the MGMT server or GUI Windows management server, going into sconfig in command prompt, the ip address is: 10.0.5.10 with a default gateway of 10.0.5.2 and the DNS being 10.0.5.5 (the ad server ip). The hostname for the server is mgmt01-sean and is a part of the sean.local domain. The MGMT server has Remote Server Administration Tools, Role Administration Tools, AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools installed.

The DNS Manager has ad01, mgmt01, fw01, and wks01 A Records and PTR records. 

One topic I wanted to look into more was DNS Services and commands within Powershell. Three commands I found were:
- Get-DnsServerResourceRecord: There different filters you can add for it, rrtype being the different types of records looked up like Ptr, A, NS and many other types. CimSession which will start a remote session based on the ComputerName entered. Node will specify the exact root to pull the records from instead of the both the root and child records. And many more filters.
- Get-DnsServerZone: This helps in finding the zone of those on the DNS Server. This was helpful when determining the zone for PTR records as part of the 5th deliverable. It also has similar filters to Get-DnsServerResourceRecord like ComputerName and CimSession. 
- Add-DnsServerResourceRecord: This is the command line version of adding DNS records into the DNS Manager. This involves using almost all the filters from the previous two commands liek ComputerName, ZoneName, Type, Name, and other filters like IP Address and TimetoLive.