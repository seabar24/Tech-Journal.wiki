1/24/2023

# Add User and Privileges
How to change password: Go into configure mode, enter the command set system login user [username] authentication plaintext-password [password], putting appropriate username and the password you want to change it to. The commit and save.

## Forward Authentication
Within vyos you can enter the command set system syslog host 172.16.50.5 facility authpriv level info. This allows for forward authentication of events from vyos to the syslog server and can be changed with whatever ip address is the host for your logging server.