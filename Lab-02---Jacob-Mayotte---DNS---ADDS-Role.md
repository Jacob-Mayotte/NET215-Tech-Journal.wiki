For this weeks lab I configured a system on a 2019 Windows server VM that will provide domain name and active directory services for the 10.0.5.0/24 network.  We added two new machines to the Vsphere environment, 1 being Ad01 and the second being dhcp01. I had to cable the AD01 machine appropriately to the correct adapter. I entered a new application I have not seen before being, Server Manager. This can be done by hitting windows key then searching Server Manager. I used the Server manager to ensure the environment was connected correctly. Inside the Server Manger app, I could add roles and features by clicking "manage," in the top right corner. This then follows me through a list of conditions and directions to add roles. I used Powershell at one point to make sure everything was connected correctly, while there I used the following commands: 
nslookup 10.0.5.2 (this will perform a reverse dns query)
nslookup fw01-yourname (this will query by host name)
nslookup yourname.local (this will find the domain's DNS server)
whoami (this will show that you are logged in as DOMAIN/User
Hostname (this will show the name of your workstation). 

Ultimately this lab is constructing the ability to practice adding workstations and roles to servers and machines.