# Assessment time!
    > Here is everything we have done into one place, my plan is to try to follow this best I can
    > I have this which is all extremely in-depth processes, I have recorder every problem that I have encountered during these labs.
    > My plan for this is after class Friday to start the assessment, I am hoping to finish in two hours I believe I can without problems.
    > I am going to focus on getting everything connected and being able to contact each other first after that I will worry about Active Directory, Group Policy. 
    > I believe where I may stumble on mistakes is the firewall and not putting the right command to make it permanent. I have accounted for this and will go extremely slow and review the commands for DHCP setup. 
* [[Linux File Permissions]]
* [[Linux commands playbook]]
* [[Securing SSH]]
* [[Commands format]]
* [[Environment Setup]]
* [[DHCP]]
* [[Lab-ADDS---Group-Policy]]
* [[Linux Configuration]]
* [[Server 2019, ADDS and DNS]]


![image](https://user-images.githubusercontent.com/62860262/92753602-08e33100-f358-11ea-92d5-72e775c80be5.png)


### Presettings:
![image](https://user-images.githubusercontent.com/62860262/95124829-050db900-0722-11eb-87fa-e7d67c98531c.png)

# Assigning Interfaces (ON PfSense):
    > Make sure on Virtual Hardware settings, that Network adapter 1(WAN) and 2(LAN) are set up correctly 
    > Check to see if the MAC addresses of the network are assigned to the right interface
    > Select option 1:
        > Do not configure VLANs
        > Change the WAN name to em0 and LAN to em1
        > If prompted for an optional interface, hit enter to skip
        > If set up properly you get:
![image](https://user-images.githubusercontent.com/62860262/92754684-16e58180-f359-11ea-88a0-69602601faee.png)
## Step 2: Set Interface IP address:
    > The first interface em0 will be assigned to an address that is documented in the course [Network assingments](https://docs.google.com/spreadsheets/d/1l7iQOrr9hVnbtVJ8F1TdgBMcBFuhlGsM8a2-zeq76qk/edit#gid=0)
    > Now hit 2, which will set an interface IP address
        > Select 1 again to pick WAN interface (be careful here properly read it)
        > Do not use DHCP to configure WAN IPv4
        > Enter your address 10.0.17.x 
        > For the WAN, upstream gateway is 10.0.17.2
        > Use the gateway as the IPv4 name server as well
        > Respond with NO when asked about DHCP
        > Hit enter to bypass IPv6 Config
        > Respond with No when asked about HTTP
    > Now hit 2, which will set other interface's IP address
       > Select 2 to pick LAN interface
       > NO DHCP
       > LAN IP Address is 10.0.5.2
       > 24 bit subnet mask
       > There is no upstream LAN gateway
       > Press enter to bypass IPv6 config
       > No revert to HTTP

### New Local User Admin Account:
    > Type lusrmgr.msc (!!! Write out the exact there is no shortcuts, do not forget .msc!!)
        > Right-click hit new user don't forget the credentials!!!!!!
        > Hit users right-click on the name hit a member of and add to admins.
#### Make sure IP For Workstation is set up:
    > To do this right-click on ethernet hit network & internet settings
    > Then click change adapter, right-click on ethernet, and hit properties, then find 
    > Internet Protocol Version 4 (TCP/IPv4). Then update the settings
## GUI CONFIGURATION Pfsense:
    > System Wizard: General Information
        > Hostname: Fw1-yourname
        > Domain: yourname.local
        > Primary DNS: 8.8.8.8
    > System Wizard: Configure WAN Interface
        > RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
    > System / User Manager : Set root Password (make sure to remember it)




---------------------------------------------------------------------------------------------------------------------------------------
# Make Sure everything is working properly!
# ADDS
    > In server manager hit on manage -> Add Roles and Features
    > (Everything not listed here is default configurations)
    > Select Active Directory Domain Services -> Add Features
    > Select Active Directory Domain Services
    > Choose restart destination server option and select yes on the confirmation dialog.
## PROMOTION!!!!!!
    > After the installation is complete we have to configure the server to be the primary domain controller for our domain!
    > In the top right where there is a little flag hit the link and make sure you set the hostname before moving to promote the system
    > Promotion looks like:
![](https://www.windows-noob.com/forums/uploads/monthly_2018_03/5abd3d6276ae1_postdeploymentconfiguration.PNG.972a1c465ddcf5e8979e6e1e7d9dc038.PNG)
       
     > To create a new forest, name the forest and hit in the deployment configuration add a new forest
     > Make sure to name it something.local
     > Also enter a DSRM password for recovery
# DNS Error
    > Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators.
    > Reboot the system and login with the Domain Administrator as opposed to your local user.
    > Looks like:
<img width="377" alt="Signingintodomain" src="https://user-images.githubusercontent.com/62860262/93496803-acdf5600-f8dd-11ea-8f1e-755687648f6a.PNG">

# Time For DNS!
    > Please note that your DNS server now points to 127.0.0.1 which is the loop back adapter for your computer and the DNS queries not handled locally are forwarded to your server which in turns forwards it to the DNS server 

## Adding DNS Record
    > Run:
<img width="319" alt="Runthesecommandds" src="https://user-images.githubusercontent.com/62860262/93497562-8cfc6200-f8de-11ea-9a76-2db706c20940.PNG">

    > As we can see we can't access fw01 by name and only by IP address, we need to create a DNS record on our server so that anyone using ad01 as a DNS server including itself can resolve the domain name to 10.0.5.2
    > Go to DNS right click on AD01 and hit on DNS manager
    > *Pay attention here*
    > Click on Forward Lookup Zone - noah.stiles.local
    > Right click on noah.stiles.local 
        > Hit New Host (A or AAAA)
        > Looks like:
<img width="255" alt="New host" src="https://user-images.githubusercontent.com/62860262/93498033-3f342980-f8df-11ea-9c0c-79d8a2755502.PNG">

    > You should already have an entry for ad01.noah.stiles, this is what allows you to ping ado1 by hostname.
    > Go back to New Host (A or AAAA)
<img width="205" alt="type this in" src="https://user-images.githubusercontent.com/62860262/93498218-83bfc500-f8df-11ea-9c2c-885a15c735a4.PNG">

    > You want to make it look like this
    > Now click Create associated (PTR) record
    > You should now get an error that says record cannot be created because reverse lookup cannot be found.
### Reverse DNS
    > Go to DNS manager again (you probably haven't left)
    > Right click Reverse Lookup Zones
    > Obviously hit New Zone
    > All settings are default except 
<img width="228" alt="Not default" src="https://user-images.githubusercontent.com/62860262/93498639-09437500-f8e0-11ea-97b5-ded40e7accf2.PNG">

    > Now this you have to make sure to do,
    > on the the records of both fw01 and ad01 uncheck and check the update associated printer record
    > On the reverse lookup it should look like this now and if not check the records:
<img width="375" alt="Reverse lookup" src="https://user-images.githubusercontent.com/62860262/93503990-d781dc80-f8e6-11ea-88ca-f1f5ddccc23f.PNG">

## Creating named domain users on ad01
    > Go to AD DS -> Right click on the server name and hit Active Directory Users and Computers
    > Now go to users -> right click and hit new user
    > Looks like:
<img width="227" alt="users admin" src="https://user-images.githubusercontent.com/62860262/93504215-2f204800-f8e7-11ea-85be-dff5e7c120a8.PNG">

     > Uncheck user has to change password for next login
     > Right click on account hit add to a group
     > Type in domain admins and hit check names
     > Now do this again but skip adding to group to create a basic user
### WS01 Joining your.local
    > Set the WS01's DNS to 10.0.5.5 or AD01's address!
        > Go to control panel -> System Security -> System and click change type in what you want for computer name and then select domain
    > Whatever your domain name is type that in and hit join
    > If everything went smoothly it should say welcome to the Noah domain and restart PC.
### Is It running smoothly
   > Try this commands to make sure it works 
<img width="285" alt="Commands to try" src="https://user-images.githubusercontent.com/62860262/93505157-7b1fbc80-f8e8-11ea-97d7-66172ade2024.PNG">

__________________________________________________________________________________________________________________________________________


# Make Sure everything works ping google etc.
# Linux Configuration
    > Check for IP address using ifcongif
    > If not assinged read on...
## Changing IP settings
    > Use the nmtui command
    > Edit connection ens192
    > Use the arrows to navigate 
    > Change IPv4 from automatic to manual
    > Add the IP in and the /24 for the subnet mask or whatever your subnet is
    > Fill in the gateway and other areas
    > Make sure there's "x" in automatic connect
    > Hit hostname, create your hostname
    > Hit quit 
### Make sure to restart the system after changes
    > After changing if you do ifconfig you probably won't have IP 
    > Type systemctl restart network
# Adding Privaleged user
    > Type useradd "nameoftheuser"
    > To give "nameofuser" a password tpype passwd "nameofuser"
## Giving admin privalges to "nameofuser"
    > Type "usermod -aG wheel "nameofuser"
### Remember to set up a DNS record for the linux dhcp
    > To do this refer to last weeks lab or remeber to go to DNS--> Manager --> New AAA host --> created record and update record!
 ## How to SSH(Secure shell)
    > To use SSH the command is:
    > ssh noah@dhcp01-noah.stiles.noah.local
______________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________

#NEXT PART !
# DHCP Lab 04
## Install DHCP Services
    > First things first SSH from AD01 --> DHCP01
    > To do this we are going to use putty!
    > On AD01 go to https://www.chiark.greenend.org.uk
    > Connect to the right host using putty
    > Now to install DHCP use sudo yum install dhcp (it executes it as root)
## Configuring DHCP Services!!!!
    > Run sudo -i to become root for a few commands
    > Now using vi/nano we are going to edit the file
    > I used vi /etc/dhcp/dhcpd.conf
    > Make it look like:
![image](https://user-images.githubusercontent.com/62860262/94837038-ba1e3980-03e1-11eb-9bea-3a432abb1328.png)
### Starting DHCP Services
    > systemctl start dhcpd
    > Then check its status to make sure it is running correctly
    > Enable it to start at boot:
    > systemctl enable dhcpd
## Configuring Firewall to allow incoming DHCP requests
    > firewall-cmd --add=service=dhcp --permanent
    > firewall-cmd --reload
    > firewall-cmd --list-all
# Windows 10 DHCP Client
    > Go to internet protocol version 4 (TCP/IPv4) Properties
    > Hit obtain an IP automatically
## DHCP clients lease time
    > Go into the file and write default-lease-time *seconds*;
    > To set the max-lease-time *seconds*;
### DHCP Packets
    > Transaction ID is different so the host can see the different requests by the user
    > DHCP Release is from the ipconfig /release which forgets the IP
    > DHCP discover, offer, request and ack are all from ipconfig /renew which sets new ip
__________________________________________________________________________________________________________________________________________

#MAKE SURE EVERYTHING WORKS YOU ARE ALMOST THERE!
# Lab ADDS/Group Policy
## OU Structure Creation
    > Open up Active directory users and computer
    > (Under local server, manage top right users and computers)
    > On noah.local right-click hit new Organizational Unit
    > After this hit on that OU and repeat the process naming them accordingly
![image](https://user-images.githubusercontent.com/62860262/95121684-62ebd200-071d-11eb-8555-38b48091e5c4.png)
![image](https://user-images.githubusercontent.com/62860262/95121714-6d0dd080-071d-11eb-8da8-9ea6c0a39c90.png)

### Creating Users
    > Right-click on the folder you are adding to hit new users
    > Then bring our computer from computers OU to our Sys255\computers OU
    > Then on groups right-click new group and hit add type the name of the user in and hit check name
# Group Policy - User
    > Hit tools and group policy management
## Creating User Policy
    > Right-click the sys255 in group policy management and create a GPO in this domain 
    > Add the custom-desktop group we created earlier to the security filter 
    > Then remove the authenticated users
    > Add the domain computers
    > Go to delegation --> and uncheck apply group policy and check to deny for domain computers!
![image](https://user-images.githubusercontent.com/62860262/95122364-63d13380-071e-11eb-82a8-3144e3c60f92.png)

### How to get rid of the recycle bin icon
    > Under User Configuration then click edit policy setting in the group policy editor. (Group policy management right-click on the policy and hit edit.)
    > Read Carefully but for this one hit enable remove recycle bin icon from the desktop
### Disable the ability to see the last login
    > Create a GPO on the SYS255\computers OU call it disable the last login, then edit the policy and find do not display the last user name and enable it.
# How to view if policies were updated
    > In powershell or command prompt run gpresult /r
    > Use gpupdate /force as admin 
    > Followed by gpresult /scope computer /r 
# BIG CONGRATS I HOPED THIS HELP!!!!!!