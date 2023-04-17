## Joining WKS01 to Domain
In order to allow WKS01 to join the domain, there need to be a number of firewall ports open to allow traffic between the Domain Controller and the Workstation. These changes should be made on fw-mgmt and the rule added should look like this.

![image](https://user-images.githubusercontent.com/71162295/230745961-8cfa29e7-d864-4d55-88f0-7ab25de89460.png)

You can use this site as a source for what each opening of the port is for: https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/config-firewall-for-ad-domains-and-trusts. This is essential to get the communication between the Domain on mgmt02 and the Domain join wks01. From there, it's pretty standard setup for joining a domain.
## Wazuh Agent Deployment on Windows
For deploying a Wazuh Agent on Windows, there is a little more involvement to getting the .msi install on the Windows box. I ran into an issue where it wouldn't run the NET START WazuhSvc command; which I found out was because when inputting the .msi package commands, I didn't input the right package name. Though I ended up setting up OpenSSH.Server on my WKS01 to directly SCP the install from mgmt01 and then run the command again with `wazuh-agent-4.3.10-1.msi` instead of `wazuh-agent-4.3.10.msi`. **Also make sure to be in elevated powershell when running the commands.**

I sort of cheated when it came to installing the package on mgmt02. I ended up switching my mgmt02 to the LAN network, setting up DHCP to give it an IP Address, and doing an Invoke-WebRequest in elevated powershell as well as setting the appropriate queries for the .msi file with the WAZUH_MANAGER. Once it showed up on my Wazuh manager site, I switched back to the MGMT network and it's original IPv4 setup and it updated on the Wazuh Manager to reflect those changes. It still works appropriately when an event takes place on mgmt02.  


`https://github.com/wazuh/wazuh/issues/13092 <-- Great Link if NET START WazuhSvc isn't working and Wazuh is showing the agent as disconnected.`
Essentially, you would go inside of the ossec.conf file, and make sure it looked like this:

![image](https://user-images.githubusercontent.com/71162295/232560568-d63392cf-1cf5-4ad4-9190-9b9aa7812dd1.png)

Then try `NET START WazuhSvc`.