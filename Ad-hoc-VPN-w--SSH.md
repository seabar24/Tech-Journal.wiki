# Firewall Config
Your Firewall configuration should add rules for DMZ-to-LAN on Edge01 and LAN-to-MGMT on Fw-mgmt. They should look the exact same. Everything else should be set up from week 6's configuration.

![image](https://user-images.githubusercontent.com/71162295/227746131-b31747e9-571d-43c9-857b-799a1335dca6.png)

# Powershell Command
The command in Powershell from Traveler to MGMT02 should use the jump box to reach mgmt. Because Traveler is on the WAN and MGMT02 is on the MGMT network. Using an ephemeral port at the beginning, using the destination IP, and then using the RDP for Remote Desktop Connection should get you a RDC between Traveler and MGMT02.

![image](https://user-images.githubusercontent.com/71162295/227746350-93b72a6e-6ac2-419f-aae9-6b54870f1562.png)

It's tricked into using ssh, but instead of it being read on port 22. It's actually going through 3389, as that is the port for a Remote Desktop Connection. 