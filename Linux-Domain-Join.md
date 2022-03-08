To do Linux Domain join:

We must first install realmd using the following line: sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

Once installed, you can join the domain with the line: realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list

*Note to self, my username uses my full name with sean.barrick-adm instead of simply sean-adm

And then logout and login in through ssh your-domain-admin-username@yourdomain.local@web01-yourname in powershell or PuTTY