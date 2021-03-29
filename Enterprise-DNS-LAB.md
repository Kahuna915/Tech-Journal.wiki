# MGMT01
    > On mgmt01 add a DNS role and configure it to be used as our DNS Server
    > Add roles and Features --> Role-based or feature-based installation --> select Mgmt01
    > On server role page select DNS Server and then click next and add the features
    > Confirm install
### Looking at DNS
    > On server dashboard go to Tools then DNS, your DNS Should be empty
## Configuring the Sec350.local forward zones
    > Right-click on mgmt01 icon and click configure DNS Server
    > Create a forward lookup zone
    > Select this server maintains the zone
    > zone name: sec350.local and click next
    > zone file --> select first option to create a new file if it hasn't been selected and type sec350.local.dns
    > Then click do not allow dynamic updates.
    > On the forwarders page select yes it should forward and then type the IP address of your fw01 LAN interface (172.16.150.2).
 ### Adding hosts:
    > right click add new host A Or AAA
    > Add in all of your machines
### Reverse zone lookup:
    > Right-click reverse zone and select New Zone --> Zone Type select Primary --> IPV4 Reverse Lookup Zone and set it up as 172.16.200. 
    > Right-click the zone and Create New Pointer PTR
    > PTR should be 172.16.200.11
    > and hostname should be mgmt01-noahstiles.sec350.local
    > Repeat this for all the hosts
### Configuring the Hosts to use Our Local DNS Server
    > Change the adpater settigns
    > Then ping your machines name
### DNS throughout the network:

![image](https://user-images.githubusercontent.com/62860262/112854195-99c2f500-907b-11eb-8969-09c2ee9441ee.png)

   > Make this DMZ-to-LAN firewall rule that allows DNS.
   > As well as this for DNS:

![image](https://user-images.githubusercontent.com/62860262/112854356-c7a83980-907b-11eb-8e5e-d73991f1169e.png)

![image](https://user-images.githubusercontent.com/62860262/112854424-d42c9200-907b-11eb-8070-e86833bbe7e2.png)

    > And it should all work!