# Firewall Configs
I made some changes to the firewall config to allow mgmt01 to ssh into jump. This made the process easier for downloading the deb package from wazuh into MGMT, then scp the package into jump, and set the configure the right configs for agents using commands from the Wazuh Agent setup. 

![firewall screenshot](https://user-images.githubusercontent.com/71162295/221390829-358992ae-60cb-4e02-aeda-ab397403d9f6.png)

And then have SSH only be listening on the LAN interface:

![ssh service](https://user-images.githubusercontent.com/71162295/221390852-4d1629fa-f5d4-4bbf-826f-1cc63dd8d824.png)
## Downloading Wazuh Package
Go onto Wazuh from mgmt01 and install the correct package for the jump server. In this case the package was: wazuh-agent_4.3.10-1_amd64.deb. From there, you scp the package into jump.
### Configuring Wazuh Agent
Go into Wazuh Agent on mgmt01 > Deploy a New Agent and Follow the Configuration below, except only use the commands after && in the Installing Agent part: **AFTER the &&. DO NOT USE the CURL COMMANDS AS IT WILL NOT WORK**. 

![Agent Config on Jump](https://user-images.githubusercontent.com/71162295/221391328-7e18dce2-88f9-4665-b3e2-98cfa988c188.png)

After starting the Wazuh Agent on Jump, refresh the page on mgmt01 and it should have the agent there.
