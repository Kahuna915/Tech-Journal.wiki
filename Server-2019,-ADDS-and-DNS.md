* [[Prerequisites]]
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

 
