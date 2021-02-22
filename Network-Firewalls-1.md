### Prerequisites
    > rw01 can ping web01, rw01 can browse to web01
    > web01 can ping wks01 (you will likely need to create a windows firewall rule to allow in ICMP)
    > web01 can ping log01
    > log01 can ping wks01 and web01
# Configuring FW01
    > We first need to create and link firewall zones to interfaces (eth0, eth1, eth2)
    > To do this we run:
        > set zone-policy zone WAN interface eth0 (the eth0 matches the WAN we setup earlier)
        > set zone-policy zone DMZ interface eth1
        > set zone-policy zone LAN interface eth2
        > commit and save
     > You should be able to ping wks01 from log01
     > So fw01 is locked, we need to create firewall rules that cover zone to zone traffic. We also need to begin logging traffic that is dropped.

## WAN and DMZ
    > Here we will create firewalls for WAN to DMZ and DMZ to WAN. First, we are going to lock them down with default drop directive and log violations of the firewall rules. 
    > The commands to run:
        > set firewall name WAN-to-DMZ default-action drop
        > set firewall name WAN-to-DMZ enable-default-log
        > set firewall name DMZ-to-WAN default-action drop
        > set firewall name DMZ-to-WAN enable-default-log
        > commit & save
        > Then run:
            > set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
            > set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
            > Commit & Save
        > Attempt to connect web01 via rw01 (wget http://172.16.50.3/
        > On fw01 monitor the firewall logs with this command:
            > tail /var/log/messages
            > This indicates the default drop rule for WAN-to-DMZ via eth0. Even here we see the DPT (Destination Port) and DST (destination address). 
        > So then to allow HTTP traffic from the WAN to the DMZ we run:
            > set firewall name WAN-to-DMZ rule 10 action accept 
            > set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
            > set firewall name WAN-to-DMZ rule 10 destination port 80
            > set firewall name WAN-to-DMZ rule 10 protocol TCP
            > set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
            > Commit and Save
         > Try to connect again it will fail!
         > We need to explicitly tell the DMZ-to-WAN firewall to allow authorized connections initiated from the WAN back out again!
         > To do this we run:
             > set firewall name DMZ-to-WAN rule 1 action accept
             > set firewall name DMZ-to-WAN rule 1 state established enable
             > commit & save
 
