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