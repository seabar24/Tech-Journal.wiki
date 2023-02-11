# Configuring Netplan on Ubuntu

For configuration, you will use net plan. Use the command **netplan generate**. From there edit the file from the path /etc/netplan/00-installer-config.yaml. Enter under ethernets, ens160: and add the nested within ens160. addresses: [_ipaddress_], gateway4: _defaultgatewayaddr_  nameservers:. Nested within nameservers, addresses: [_dnsaddress_]. Save and exit. Type in **netplan apply**. Then add the hostname within the file /etc/hostname and edit the file /etc/hosts with 127.0.1.1 hostname. Finally, reboot the server to have the changes apply.
## Adding Sudo User on Ubuntu
First you add a user with the command: **sudo adduser _user_**. Then you add them to the sudo group with the command: **sudo usermod -aG sudo _user_**. Unlike Centos, Ubuntu uses sudo instead of the wheel group. 
### Docker Commands
Some of the commonly used Docker commands were: 

**docker version** - checks which version of docker is used in both the client and server.

**docker run** - will run a command within its library, but if it doesn't exist will pull from the Docker library online.

**docker ps** - will check what image it currently has in stock with the name, version, and port it uses. 