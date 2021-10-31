Linux Domain Join: 
To start this process i had to install: sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd through powershell on AD01 for Web01. Then I ran the following line of code: realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local THEN: 
realm list 

After completing these steps I logged out of jacob@web1 and used alice to ensure that I joined jacob.locals realm. I did this by checking the AD DS records in server manager in AD01. Web01 appeared in AD User and computers for the jacob.local network. 

The Apache Lab segment also explains this very well. 
