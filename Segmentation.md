### WKS01
    > Change network adapter to SEC-350-LAN
    > Add your noah.stiles-adm account to the administrators group
        > Add someone to this PC
        > Change account type
        > Search lusrmgr.msc
        > New User --> Memeber of --> add, type administrators--> apply
     > Change workstations hostname
     > Set the IP, Netmask, Gateway, DNS
## FW01 LAN Configuration
     > Creating a rule for LAN TO WAN
     > set nat source rule 15 description "NAT FROM LAN TO WAN"
     > set nat source rule 15 outbound-interface eth2
     > set nat source rule 15 source address 172.16.150.0/24
     > set nat source rule 15 translation address masquerade
     > commit --> save

![image](https://user-images.githubusercontent.com/62860262/107980275-f5cf2f80-6f8d-11eb-96a1-33bd16d10420.png)

         > Configuring fw01 for DNS Forwarding
             > Tell Fw01 to forward DNS Requests from the WAN interface
                 > set service DNS forwarding listen-address 10.0.17.152
                 > set service DNS forwarding allow-from 10.0.17.0/24
                 > commit and save
                     > Should be able to go to your web server(172.16.50.3) on the LAN
### Fw-mgmt
    > This firewall is used to separate the main LAN from the systems used by administrators to manage the network. 
    > Change Network adapter to Sec350-LAN and the NEW NETWORK sec350-MGMT
    > Configure fw01 firewalls with address and interfaces:
![image](https://user-images.githubusercontent.com/62860262/107986456-1309fb00-6f9a-11eb-97c9-de2ce667be5a.png)

    > Go into configure mode:
        > delete interfaces ethernet eth* address dhcp (delete any with dhcp)
        > set interfaces ethernet eth0 address 172.16.150.3/24
        > set interfaces ethernet eth1 address 172.16.200.2/28
        > commit and save 
        > set interfaces ethernet eth0 descriptipn Stiles-LAN
        > Set interfaces ethernet eth1 description Stiles-MGMT
        > Commit and save
### Log01
    > DMZ is not a good place for log server, move it behind fw-mgmt and put it on SEC350-MGMT
    > Switch network adapter from DMZ to SEC350-MGMT
    > Change LOG01 IP, gatway and DNS
### FW-mgmt NAT and DNS Config
    > set nat source rule 10 description "NAT FROM MGMT TO LAN"
    > set nat source rule 10 outbound-interface eth0
    > set nat source rule 10 source address 172.16.200.0/28
    > set nat source rule 10 translation address masquerade
    > commit save
    > set service DNS forwarding listen-address 172.16.200.2
    > set service DNS forwading allow-from 172.16.200.0/28
### fw01 Static ROute 
    > set protocols static route 172.16.200.0/28 next-hop 172.16.150.3 commit and save
### Logging
    > delete everything in /var/log/remote-syslog directory
    > On web01 go into /etc/rsyslog.d/sec350.conf file and change to: 
![image](https://user-images.githubusercontent.com/62860262/107987632-5b2a1d00-6f9c-11eb-8dcb-89091be8afbb.png)
 
    > On fw01 run:
        > set system syslog host 172.16.200.10 facility authpriv level info --> commit and save
    > On fw01-mgmt run:
        > set system syslog 172.16.200.10 facility authpriv level info --> commit and save
### mgmt01-server 2019
    > Change network adapter to SEC350-MGMT
    > Configure the hostname, add a admin account, and set the IP address, netmask and gateway/DNS