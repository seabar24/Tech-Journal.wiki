1/16/2023

VYOS is the firewall router used on the system to allow road warrior (rw01) and the DMZ networks (web01, log01) to have connection to each other and the WAN. The main set of commands used for vyos involve configure, commit, save, and exit. First step is to set a hostname with the command,** set system host-name fw01-_yourname_**, making sure you are in configure, committing, saving, and exiting. Next is to add interfaces for the networks to run through the firewall. Delete any dhcp servers running with: **delete interface ethernet eth_ address dhcp**. The start to add the interfaces with the description for each using the command: **set interfaces ethernet eth_ description ___________**. Filling in the appropriate blanks with appropriate interfaces for networks. (SEC350-WAN - eth0, YOURNAME-DMZ - eth1, and YOURNAME-LAN - eth2). Set the ip address to the right interface using the command: **set interfaces ethernet ethX address IPADDRESS/MASK**. Next is to setup the Default Gateway and DNS server. Default Gateway is set using the command: **set protocols static route 0.0.0.0/0 next-hop 10.0.17.2** and for the DNS Server: **set system name-server 10.0.17.2**. The Default Gateway and DNS Server in this case are both 10.0.17.2. 

Then there is the command to allow DMZ to use NAT to reach the WAN. The commands are: 
**configure**
**set nat source rule 10 description "NAT FROM DMZ to WAN"**
**set nat source rule 10 outbound-interface eth0**
**set nat source rule 10 source address 172.16.50.0/29**
**set nat source rule 10 translation address masquerade**
**commit**
**save**

This allows all on traffic from the DMZ to be able to reach the WAN through NAT. Afterwards, DNS Forwarding can be allowed from the DMZ on the firewall using the commands:
**configure**
**set service dns forwarding listen-address 172.16.50.2 **
**set service dns forwarding allow-from 172.16.50.0/29**
**set service dns forwarding system**
**commit**
**save**

1/24/2023

How to change password: Go into configure mode, enter the command **set system login user [username] authentication plaintext-password [password]**, putting appropriate username and the password you want to change it to. The commit and save.

Within vyos you can enter the command **set system syslog host 172.16.50.5 facility authpriv level info**. This allows for forward authentication of events from vyos to the syslog server and can be changed with whatever ip address is the host for your logging server.