2/10/2023

# **Configure RIP**
To configure RIP on VYOS, you need to determine which interface will be allowing rip on. Go within configure mode and use the command **set protocols rip interface ethX** to configure RIP on the interface with which you want RIP to run. You will then need to set it up on the network that will share the appropriate network to the firewall. Use the command **set protocols rip network '_ipaddress_'**. Commit and Save.

## **Firewall Zone and Rule Creation**
To setup zones within Firewall use the command: **set zone-policy zone _network_ interface ethX** This is setting the network zone to the set interface, for example zone WAN interface eth0. Next you want to create the firewall names to add rules to and then add to zones. use the command: **set firewall name _nameoffirewall_ default-action drop**. This is making a firewall and setting its default action to drop traffic. You can use the same command but changing the **default action drop** to **enable-default-log** or **rule XX** (putting whatever number into XX) to start setting rules. When setting rules you want to follow these commands: 

**set firewall name _nameoffirewall_ rule XX action accept**
**set firewall name _nameoffirewall_ rule XX description "_general description of rule_"**
**set firewall name _nameoffirewall_ rule XX destination address _ipaddress_** *if needed
**set firewall name _nameoffirewall_ rule XX destination port** *if need*
**set firewall name _nameoffirewall_ rule XX protocol** *if needed
commit
save

The name of the firewall should be the traffic of a network going to another networking. For example, LAN-to-WAN or WAN-to-LAN being two separate firewalls. Some rules like rule 1, would only be used to let established connections back out again. That command would look like:

**set firewall name _nameoffirewall_ rule 1 action accept**
**set firewall name _nameoffirewall_ rule 1 state established enable**
commit
save

Then to add the firewall to a zone, use the command:

**set zone-policy zone _network_ firewall name _nameoffirewall_**

You want to add firewalls with the name of the zone they are to associated with. Ex: zone DMZ firewall name DMZ-to-WAN and DMZ-to-LAN

### Debugging Firewall Blocks

Some debugging/troubleshooting that I did while setting up the firewalls was in fw-mgmt, where when setting up the Firewall destination addresses, you need to add the CIDR notation to the end of the IP Address. This gave me a headache as I wasn't sure why it wasn't working, but adding the CIDR notation allowed it to work. 