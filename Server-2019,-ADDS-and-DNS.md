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
# Time For DNS!
    > Please note that your DNS server now points to 127.0.0.1 which is the loop back adapter for your computer and the DNS queries not handled locally are forwarded to your server which in turns forwards it to the DNS server 
## Adding DNS Record
    > Run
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


 
