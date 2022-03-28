For this lab we had to create a new share, new OU with certain contents and deploy them with PowerShell. The lab was pretty straight forward and easy except for one area. When I was supposed to access the shared folder on network - I could not find it. I didn't realize that I had to search the exact path of the share of with back slashes like: //mgmt01-jacob.jacob.local/shares. Once I was over that hiccup the rest of the lab was easy. It was a fun challenge to have to find out how to utilize PowerShell to implement things we usually do by 'hand.' Below are the key things I learned about PowerShell commands: 

How to do these: 
Creating an OU via powershell
1. New-ADOrganizationalUnit -Name '(Insert title of OU here)' -Path 'DC=jacob,DC=local'

Deleting an OU via powershell 
1. Remove-ADOrganizationalUnti -Identity 'OU=(name of OU),DC=jacob,DC=local'
Finish the command by responding to the output of the console

Moving Items to a new OU (via powershell or gui)
Move-ADObject -Identity "OU=(Name of OU),DC=(Path),DC=(Path)" -Target "OU=(OU that is the destination),DC=(path),DC=(path)"

Searching the Event Log using Powershell
To search for a specific event log: 
Get-EventLog -LogName (Name of log where event will fall under, in this case system) -Instance ID (Aka Event Log ID)

Those were the commands I used to complete all of the tasks involving powershell. 