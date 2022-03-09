In order to setup for DHCP configuration on windows, you need to add a new server role to FS01 or any server you wish to configure dhcp through. On Server roles in Add Roles and Features wizard, select DHCP Server and automatically the features for Remote Server Administrator Tools, Role Administrator Tools, and DHCP Server Tools should be installed. If they are not selected, go to features and select them. Click install and go into "Complete DHCP Configuration." From there it is going to setup the DHCP Administrator and Users group, go into authorization and set the users credentials according to the Administrator. If the domain is not joined to the server, then select skip AD authorization. Afterwards, go into summary and it should say the status' are done and you can close the Post-Install configuration window.
 
*I was having problems using FS01 at first so the work around I found was to add ad02 first then FS01 afterwards in order to get DHCP manager to show up in tools to edit it. I then made sure to right click on fs01 and go into DHCP through that server.

Afterwards go into the DHCP manager through tools and right click on IPv4 and select New Scope.
Set the scope name to LAN
Set the scope depending on the IP address from X.X.X.1 - X.X.X.254 and the subnet mask length dependant on the IP Address, but most likely /24.
You can set exclusions and delays, but I skipped over it.
Set the lease time to as long as you need temporary DHCP.
Click Yes, I want to configure these options now for Configure DHCP Options
Set the default gateway
Set the server name to the server that you wish to give DHCP and set the DNS Server if it is not already there.
Skip over WIN
Click next for activating scope
And that ends it, DHCP should be setup.

