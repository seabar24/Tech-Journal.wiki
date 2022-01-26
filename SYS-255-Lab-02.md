This lab deals with DNS and ADDS roles in the vsphere.

*Any time yourname is mentioned, it is meant for input on your part to put your name into it or for it to show up.

To setup the the ad01, go into vsphere and power on the ad workstation. With having the fw01 and wk01 powered on for later.

Before going into the ad01, go into settings and change the network adapter to SYS255-02-LAN-yourname.

When you login to ad, server manager will automatically open and is where most of the where the work is done.

Setup the ad internet in the bottom right corner using the correct IP address, subnet mask, and default gateway that is in the lab.

If the "Discoverable" option pops up after, click yes to make it easier for internet setup in the future.

Change the local server's computer name to ad-yourname

Then go into manage tab in server manager, and go to "Add roles and features"

Go through the setup process and make sure to click check for "Active Directory Domain Services"

This will begin installation which will then lead into promotion.

Click the flag icon after installation and click on "promote this server to a domain controller"

Go into the option of deploying a new "forest," making the new root domain --> yourname.local. As well as setting up a password.

This will restart the ad, once installation and restart is done,  login into Domain Administrative as opposed to local administrative.

Go back into server manager, go into DNS and right click for DNS Manager. Go into Forwarders and make sure the IP Address is the default gateway from earlier, as well as fw01-yourname.yourname.local As well as checking to see if the Preferred DNS Server is 127.0.0.1 in internet change adapter properties.
(If the usual way for going into internet adapter properties is unavailable, go into control panel, go into Network and sharing center, and change adapter settings.)

Go into DNS Manger and under Forward Lookup Zones, go into making a New Host(A or AAAA) by right clicking on yourname.local.

You should have an entry for ad01.yourname and one for fw01.yourname with the ip address for ad01 being 10.0.5.5 and fw01 being 10.0.5.2

Go into Reserve Lookup Zones, make a New Zone. Go through the default making the Reverse Lookup Zone Name's Network ID 10.0.5.

Create a new PTR record from the Host A records by unchecking, clicking apply, and re-applying fw01's properties. Do the same for ad01's.

Go into AD DS in server manager, go into the Active Directory Users and Computers option. Find your way into the User's folder and right click to new and from there select "User".

Create a user with your firstname, lastname, and full name with (adm) after it. User logon name is firstname.lastname-adm. Make password and uncheck password to be change on next login.

Go into profile and right click the newly created user and add to a group. Make sure to then enter the objects name as Domain Admins, clicking Check Names, once it is underlined press ok.

Create another user with the username firstname.lastname. Don't add to group or make administrator.

Go into wks01 internet change adapter properties and change preferred DNS server address to 10.0.5.5
Check to see if it works fine by pining

The go into Control Panel, System and Security, System, System properties. Click on change for naming of computer and click on Member of Domain, with the domain being yourname. Sign-in to your admin account and it should be done from there.





