# Ansible Install/Configuration
Make a user named 'deployer' for controller, ansible1 and ansible2.
To Install Ansible, use the command:

**sudo apt install ansible sshpass python3-paramiko**

Next, make the directory/file >> /etc/sudoers.d/sys265. Within the file, add the line: 

![image](https://user-images.githubusercontent.com/71162295/222633621-b88b1f96-2a7b-4af5-b88c-c73fd9f650ce.png)

Generate an RSA keypair using a passphrase protected private key. Copy the public key over to ansible1 and 2 with ssh-copy-id from controller. Then use these commands to decrypt the private key of controller for a specified amount of time:

![image](https://user-images.githubusercontent.com/71162295/222634295-8eba4e94-3ece-44a9-b1dd-0618ffee4b6f.png)

Next, make a directory called ansible within controller as well as roles within the ansible directory. Go within ansible directory and make the inventory.txt with the host names of the of the targets you want to automate. From there, it's a matter of what playbook you want to make to automate tasks or installs.
# Ansible Commands
Pings all hosts associated within inventory.txt

![image](https://user-images.githubusercontent.com/71162295/222634880-216f3b1b-f526-41cf-b6dd-9caf528a4d8e.png)

Within inventory.txt, you can add tags to hosts to specify a specific host you are using from inventory.txt

![image](https://user-images.githubusercontent.com/71162295/222635122-33e589fe-a6d3-467c-8bfc-2e851571c6b3.png)

Installing ansible playbooks:

**ansible-galaxy install _specifiedplaybook_** And have it go go to the specific directory 

# Windows Ansible
First, you need to have OpenSSH installed/added to your Windows Server. In this case mgmt01. Here's a command to use within an Administrative Powershell to add OpenSSH.

![image](https://user-images.githubusercontent.com/71162295/222635723-53fb40ff-7a59-4d3a-a7e6-681526207a66.png)

Next, make Powershell the default shell for SSH using these commands within Administrator Powershell:

![image](https://user-images.githubusercontent.com/71162295/222635843-08388a66-5c53-42bb-b616-f6cc624f8f1c.png)

Within the inventory.txt, set the windows server host name with the [windows] tag, as well as variables with the group. 

![image](https://user-images.githubusercontent.com/71162295/222636016-84e5e3f8-7dc9-4818-b9ee-d316916a20c3.png)

From there you can making playbooks to automate installations on Windows.
## YAML Files
apache.yml for apache install on ansible1 using geerlingguy.apache:
https://github.com/seabar24/Tech-Journal/blob/main/apache.yml 

webmin.yml for webmin install on ansbile2 using semuadmin.webmin:
https://github.com/seabar24/Tech-Journal/blob/main/webmin.yml
