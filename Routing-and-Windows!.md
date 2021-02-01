* [[Terms not too familiar with]]
# FW01
    > FW01 -network adapter #1 to WAN and #2 to LAN
### Setting IP address on FW01
    > Select option 2, pick the WAN first
    > Then follow this:
    > configure IPv4 via DHCP:n
    > Enter your IPv4 address
    > enter the subnet (24)
    > Enter the upstream gateway in our case 10.0.17.2
    > Configure IPv6 WAN with DHCP6: n
    > Skip WAN IPv6 address
    > Revert to HTTP:n
    > Now Pick option 2 again but this time select 2 - to configure LAN
    > enter IPv4 address, subnet 
    > Then for LAN hit enter and IPv6 hit enter
    > Enable DHCP server on LAN: n
    > Revert to HTTP webConfig: n
# WKS-01
    > Make sure network adapter is set to the LAN
    > Setup new local administrator: 
         > Search lusrmgr.msc
         > right click new-user set it up, change passsword to never expire.
         > Add it to administrators
    > Go to change adapter properties: 
          > Give the system static IP address, of 10.0.5.100, netmask 255.255.255.0, and gateway and DNS as 10.0.5.2
          > Also change the hostname, search rename in windows and rename it to what you want
     > Now navigate to 10.0.5.2 on google which is our default gateway also pfense
          > Following the FW01 wizard adjust accordingly:
               > hostname change to fw01-noah
               > domain: noah.local
               > Primary DNS Server: 8.8.8.8
               > Uncheck block RFC1918 Private Networks
               > Now your wks should be able to ping the LANs gateway 10.0.5.2, and resolve ping google.com
# AD01 Server Core:
    > Network adapter to the LAN
    > Sconfig it up!
        > Go into network settings:
            > IP: 10.0.5.5
            > Netmask: 255.255.255.0
            > Gateway: 10.0.5.2
            > Preferred DNS: 10.0.5.2
        > Then go into computer name and change it to ad01-noahstiles
## Installing AD on Server Core:
     > On AD01-noahstiles, on command line type 'start powershell' or 'powershell'
     > From there run Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
     > After that works, run: Install-ADDSForest -DomainName noah.local
     > To make sure it works in command prompt type whoami and your domain with account should appear
### Join WKS01 to the domain:
     > Go to IPv4 network adapter properties and change the DNS to automatic
     > In powershell run Add-Computer -DomainName "noah.local" -restart
     > Prompted with credentials type noah\administrator, with the password.
# Configure MGMT01
     > Network adapter to LAN
     > Sconfig it up!
         > set ip to 10.0.5.10, gateway: 10.0.5.2, DNS: set ip of ad01 10.0.5.5, hostname mgmt01-noah, then join to noah.local, reboot
     > On MGMT01, Install these services:
![image](https://user-images.githubusercontent.com/62860262/106478545-4ff0d080-6477-11eb-8216-8e4b7f71ce30.png)

     > Right-click on servers hit add server type ad01-noahstiles
     > In the active directory create admin user and nonadmin user.
         >  Add the admin account to the domain admins group!
     > DNS!!!!!
         > Create a reverse lookup zone of 10.0.5 
         > Create an A record with PTR record of fw01-noah (10.0.5.2)
         > After this go add records for ad01 and mgmt01
