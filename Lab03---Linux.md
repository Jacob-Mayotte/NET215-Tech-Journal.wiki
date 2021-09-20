For this weeks lab I completed setting up the dhcp CentOS box in my vsphere environment. The first thing I had to do was switch the network adapter up  to appropriate adapter (Being the LAN connection). I watched the video : https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing which helped navigate the new system and how to create a user / password and assign the machine its specs (IP, Default). One important thing I found was that while setting the IP it is important to include the subnet /24 in this case, or else the box wont work. I then ran commands in command center that I am feeling more confident in: 
ping -c1 ______ (how to ping another network or address)
Then I navigated to powershell where I performed MANY commands: 
I used a ssh session from my workstation to enter Powershell through jacob@dhcp-01. 
commands: 
ssh jacob@dhcp01-jacob
Present Working Directory: pwd
cd = change directory 
cd /home navigates you to the home directory
lists of files and directories = ls 
show the manual  (very useful)= man hier
shortcut to home directory is: cd ~
To elevate privilege's on a certain account use: sudo -i