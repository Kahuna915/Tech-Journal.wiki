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
    > 

