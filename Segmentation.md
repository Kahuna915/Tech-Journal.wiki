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
