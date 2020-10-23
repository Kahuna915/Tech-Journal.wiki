![image](https://user-images.githubusercontent.com/62860262/97057358-0714ac00-1559-11eb-8acd-5eeb0a4f0f39.png)

# DHCP
    > First thing I did was create a static IP in properties under network and settings and adapter settings
    > After this I headed to AD (our server manager)
    > In server manager I added the role DHCP to FS01-noahstiles
    > After this I added the DHCP Server Tools feature to our active directory 
    > DHCP Server Tools is under Remote Server Admin Tools 
## On FS01
    > So now our DHCP is almost set up, the last thing you have to do is:
    > Right click hit DHCP Manager adds a new scope and follow the prompt, add our host range 150- 175.
### Workstation
    > Go back to the workstation and set everything to automatic
    > You probably have to do an ipconfig /renew 