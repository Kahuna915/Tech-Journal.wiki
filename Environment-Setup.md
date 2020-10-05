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

 
    