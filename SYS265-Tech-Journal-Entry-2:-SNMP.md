SNMP is the Simple Network Management Protocol that acts as Network Manager for servers with service/agents given to managed devices. This is supported through pfsense for this lab and runs on ports 161 and 162/udp, and is used to have an SNMP client to query the firewall for SNMP information. Along with SNMP services is traps, which can be activated upon setting a condition. This can then send the information along port 162/UDP to the management system to give it information. 

One topic from the lab that was interesting to me was the snmpwalk command and the extra filters added. You can add -CE and then the OID of where you want to end the walk for specificity. As well as -Ct to have the total wall-clock time of the walk for it to collect the data.

The second topic from the lab that was interesting to me was the remote PowerShell session from AD01 from mgmt01. You would go into powershell in mgmt, and type the command Enter-PSSession -ComputerName ad01-yourname -Credential yourusername. Once that's done, you are in powershell for ad01.

The third topic from the lab that was interesting to me was tcdump. This is a command line version of Wireshark, used in this case to pick up the traffic from the snmp query from nmon01 against web01. One of the filters that interested me was the -AAA filter which allowed for ASCII to be printed with each packet. But you can also set the exact interface used with -i and micro/nano to specify the time stamp with nano seconds from capture and micro seconds. 

