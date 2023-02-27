# Creating user for Passwordless SSH
For passwordless SSH we are going to exchange the public key made on rw01 with the jump box and give it to a new user called "_yourname_-jump". 

![image](https://user-images.githubusercontent.com/71162295/221628462-fee2ccef-8d71-4d68-8136-d8759bee4a53.png)

**^^This shows how to generate rsa keys. Do this on rw01. Name the private/public keys appropriately and remember the passphrase if you give it one.^^**

I created a script that should work with just entering the name of the user that you want to have passwordless SSH. Here's the link to the script: https://github.com/seabar24/Tech-Journal/blob/main/passwordless-ssh.sh. If this doesn't work, you can follow the steps within the script to manually create the user. This also involved changing the firewall config to allow NAT Destination from WAN into jump, and changing the firewall config of WAN-to-DMZ. So when you SSH into jump from rw01, use the command: 

**ssh -i _privatekeylocation_ _user_@_WANipaddress_**

And voila, passwordless ssh into Jump from WAN.