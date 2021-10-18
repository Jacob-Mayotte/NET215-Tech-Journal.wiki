I used this link and followed the directions while veering off only a few times: 
https://activedirectorypro.com/map-network-drives-with-group-policy/ 

I followed the steps for Example 1 on the website. The first thing that I Did was navigate to AD02 and search in wondows search box "Group Policy Management." Then I navigated to my SYS255 folder and right clicked and selected 'create  a gpo in this domain and link it here..' I configured the GPO by editing the drive I created.  

Then I created the mapped drive, I navigated to Drive Mappings and right clicked on the drive I created. Then I changed action to 'create.' used the letter s for the drive letter and selected ' show the drive and show all drives. 

This seemed to work flawlessly for me. 