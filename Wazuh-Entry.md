# Initial Setup
For configuration, you will use net plan. Use the command **netplan generate**. From there edit the file from the path /etc/netplan/00-installer-config.yaml. Enter under ethernets, ens160: and add the nested within ens160. addresses: [172.16.200.10/28], gateway4: 172.16.200.2 nameservers:. Nested within nameservers, addresses: [172.16.200.2]. Save and exit. Type in **netplan apply**. Then add the hostname within the file /etc/hostname and edit the file /etc/hosts with 127.0.1.1 _hostname_. Finally, reboot the server to have the changes apply.


Before installation, make sure to change the firewall configuration to allow MGMT to have rip and NAT to WAN. Set up RIP on fw01 first with the command: **set protocols rip interface eth2** and then advertise the DMZ with **set protocols rip network '172.16.50.0/29'**. And enable RIP on fw-mgmt with the the same command but on the interface eth0 and advertising the MGMT network with '172.16.200.0/28'. Finally set up the nat source rule to rule 20 and set up NAT from MGMT to WAN. 

For installation, run the command: **curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a**. //REMEBER THE ADMIN ACCOUNT AND PASSWORD GIVEN FROM INSTALL// You can then access the server from a web browser on mgmt01.

You can add an Agent from the web browser by going into groups > create new group named **linux**. Then go into the agents tab and deploy a new agent with the config Redhat/CentoS > CentOS 6 or higher > x86_64 > IP address: 172.16.200.10 > linux group. Then go into web01 and copy the command given on Wazuh browser. From there start Wazuh.

 

