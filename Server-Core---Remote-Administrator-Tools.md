# FS01
    > Set it to a SYS255-B-LAN
    > Make the configurations look like:
![image](https://user-images.githubusercontent.com/62860262/96650895-ad667480-1301-11eb-87f2-16cb42bcba1e.png)

    > Use the sconfig line to set the IP, Subnet Mask, Default Gateway, DNS Server (Static IP)
    > Go into Network Setting to set everything (8)
    > Reboot it and use ESC to switch between users and sign in to the domain, in our case noahstiles.local
    > Should look like this after reboot sconfig:
![image](https://user-images.githubusercontent.com/62860262/96651159-3382bb00-1302-11eb-814f-4f6c7cba5bf4.png)

## Using RSAT to manage Active Directory
    > On your Active directory go into tools add roles and features
    > Go down to features and click Remote Server Administration tools, Role Administration tools, AD DS and AD and then add DNS Server Tools and File service toolsand file service resource manager tools should all be clicked. 
    > Looks like:
![image](https://user-images.githubusercontent.com/62860262/96651407-c28fd300-1302-11eb-891e-be25fb6821a3.png)

### Add FS01 To All Servers
     > Click on all servers hit add servers
     > Name = FS01-noahstiles
### AD02 Create an OU structure
     > Create this structure: 
![image](https://user-images.githubusercontent.com/62860262/96651617-2f0ad200-1303-11eb-8d48-a2fdec07f061.png)

     > Add a security group (Sales-Users) in the Groups OU
     > Then create two users (Bob and Alice) as regular users 
     > Add Alice to the Sales-Users group
## Use RSAT to add File Servicies to Fs01 and create a Sales Users share 
     > On AD02 Use the add roles and features option on FS01
     > Add server roles: File and Storage Services --> File and iSCSI Services --> File Server --> File Server Resource Manager 
     > On fs01 Run this command
     > netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
     > On AD02 go to servers under file and storage servicies and select File Server Resource Manager 
# Create a new share on FS01 using Server Manager 
    > Go to File and storage services --> Shares 
    > Click New Share 
    > Choose the SMB quick Share option
    > Choose the FS01 server and leave the volume alone 
    > Share name is Sales (take notice of the path)
    > In pemisions under share change everyone to Sales-Users
    > Under Alice login to workstation go to File Explore and type in the bar
    > \\FS01-noahstiles\Sales
### Through Group policy add an s drive to the Sales-Users group
    > Open Group policy Click on the OU group create a GPO (In our lab SYS255)
    > Name the Drive, hit ok
    > Right click select edit 
    > Then go to prefrences, window settings and drive maps!
    > Hit new MappedDrive
    > Fill out the location as \\FS01-noahstiles\Sales
    > Select letter 
    > Go to common select Run in logged-on users security context
    > and Item-level targeting and type the Sales-Users group
## Client
    > Sign in on the workstation wherever you intended to put the drive and run these commands
    > gpupdate
    > gpresult /r
### Troubleshooting
    > When installing the new drive, I put it under the Groups OU in the SYS 255 OU
    > I learned the Policy has to be under the SYS 255 to work for groups in that OU