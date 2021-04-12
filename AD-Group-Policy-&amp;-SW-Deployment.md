## Prepare an OU, user, and workstation
    > Make test ou, and add in an account and your wks
    > Invoke a PowerShell module on AD01 & run:
    
![image](https://user-images.githubusercontent.com/62860262/114441621-9bbba680-9b99-11eb-8a9d-183789d86cb8.png)

## Deploy Software with a GPO:
    > On MGMT download PuTty
    > Next create a share on mgmt and place the putty msi inside of the share
    > got to //mgmt01-noah//shares/software on wks01 to make sure you can see the share
    > In group policy on mgmt create a GPO named Deploy SW within the software Deploy OU
    > Edit the new GPO by creating a new software installation and assign Puttys MSI package.
        > Its under policies and software settings
    > On wks01 run a gpupdate /force and restart device
    > Log into wks01 and Putty is installed!
## Event Viewer showing Putty install
    > The event log will be under system and once you know where it is go into PowerShell and run these commands:
   
![image](https://user-images.githubusercontent.com/62860262/114442278-64012e80-9b9a-11eb-98a1-88431f9b8ae9.png)

