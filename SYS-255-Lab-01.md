This weeks Tech Journal:

Lab 01: Environment Setup for VMware

Using VMware, and going to https://vcenter01.cyber.local could setup up the remote connection of my workstation.
Go into fw1 and change the WAN and LAN with option 1, making sure em0 is WAN and em1 is LAN.
Then go into setting up the WAN:
Select 2 to Set interface IP Address
Select 1 for the WAN
No for DHCP for WAN IPv4 address
Use 24 bits for sub-net mask
Use upstream gateway given for WAN
Use the gateway as your IPv4 name server as well
Respond no for option of IPv6
Press enter for bypassing of IPv6
No for HTTP option

and same process for setting up LAN with the LAN's IP Address.

**Make sure for wks01 setup to have local admin account**

Go into the network setting for the wks01 and setup for IPv4 network by going into Ethernet, right-clicking, and going into properties 
Setup using the IP Address given in the lab/canvas page
Finish setup by going into the PFsense login and connecting to the schools Wifi.

Some of the steps and new features I learned about was the tracert -h function for setting the max amount of hops in a trace. Another was using PFsense login for setting up internet connection between my wks01 and the school.
 