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
