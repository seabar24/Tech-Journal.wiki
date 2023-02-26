# Firewall Config
![nat destination ssh to jump](https://user-images.githubusercontent.com/71162295/221390529-f162057c-0f97-4ee3-952a-a387828857c1.png)


![firewall rule ssh to jump](https://user-images.githubusercontent.com/71162295/221390560-ba0e2ea1-0453-41a9-afbf-c4998580fad5.png)
## Key Based SSH
The use of Key based SSH is by having ssh-keygen on a box and having the firewall be set to have that box's NAT destination set to the jump for ssh. This is done by setting the appropriate firewall configs above and then generating the keys through the command:

**ssh-keygen -t rsa -C _optional to have a comment_**

In this example, the keypair is on the rw01 box which is on the WAN network. I then sent the public key to the jump box for making a passwordless ssh for a user. But otherwise, with the firewall configs set, ssh can be made from the WAN network into the jump box.