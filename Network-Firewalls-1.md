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
 ## DMZ and LAN Traffic
    > Going to create default firewalls for LAN and DMZ and link them to zone policies
    > We run:
        > set firewall name DMZ-to-LAN default-action drop
        > set firewall name DMZ-to-LAN enable-default-log
        > set firewall name LAN-to-DMZ default-action drop
        > set firewall name LAN-to-DMZ enable-default-log
        > Commit and save:
        > Then:
            > set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
            > set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
            > Commit and save
    > Right now our firewall drops everything!
    > Run a logger -t testfw Web01-to-Log01 and then check:
        > On Fw run:cat /var/log/messages | grep --color DPT=514
    > To allow traffic through, we must run:
        > set firewall name DMZ-to-LAN rule 10 action accept
        > set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
        > set firewall name DMZ-to-LAN rule 10 destination port 514
        > set firewall name DMZ-to-LAN rule 10 protocol udp
        > commit & save
    > Try the logger test again! And it should work! 
## LAN to DMZ
    > We need to create a firewall rule to allow traffic between the LAN and DMZ 
    > To create the Firewall rule on LAN-to-DMZ which allows port 80/tcp 
        > set firewall name LAN-to-DMZ rule 10 action accept
        > set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
        > set firewall name LAN-to-DMZ rule 10 destination port 80
        > set firewall name LAN-to-DMZ rule 10 protcol tcp
        > commit and save
        > set firewall name LAN-to-DMZ rule 1 action accept
        > set firewall name LAN-to-DMZ rule 1 state established enable
        > set firewall name DMZ-to-LAN rule 1 action accept
        > set firewall name DMZ-to-LAN rule 1 state established enable
        > commit and save
## LAN-to-WAN
    > set firewall name LAN-to-WAN default-action drop
    > set firewall name LAN-to-WAN enable-default-log
    > set zone-policy zone WAN from LAN firewall name LAN-to-WAN
    > commit & save
    > set firewall name LAN-to-WAN rule 1 action accept
    > commit and save
## WAN-to-LAN
    > set firewall name WAN-to-LAN default-action drop
    > set firewall name WAN-to-LAN enable-default-log
    > set zone-policy zone LAN from WAN firewall name WAN-to-LAN
    > Commit and Save
    > set firewall name WAN-to-LAN rule 10 action acceot
    > set firewall name WAN-to-LAN rule 10 destination address 172.16.200.10
    > set firewall name WAN-to-LAN rule 10 destination port 514
    > set firewall name WAN-to-LAN rule 10 protocol udp
    > commit and save
    > set firewall name WAN-to-LAN rule 1 action accept
    > set firewall name WAN-to-LAN rule 1 state established enable
    > commit and save
# Configuring Firewall Mangement! 
    > set zone-policy zone LAN interface eth0
    > set zone-policy zone MGMT interface eth1
    > commit and save
        > set zone-policy zone LAN from MGMT firewall name LAN-to-MGMT
        > commit and save
    > set firewall name LAN-to-MGMT rule 20 action accept
    > set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
    > set firewall name LAN-to-MGMT rule 20 protocol icmp
    > Commit and Save
    > set firewall name LAN-to-MGMT rule 10 action accept
    > set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
    > set firewall name LAN-to-MGMT rule 10 destination port 514
    > set firewall name LAN-to-MGMT rule 10 protocol udp
    > Commit and Save
    > set firewall name LAN-to-MGMT rule 1 action accept
    > set firewall name LAN-to-MGMT rule 1 state established enable
    > commit and save
    > MGMT-LAN
        > set firewall name MGMT-LAN default-action drop
        > set firewall name MGMT-LAN enable-default-log
        > set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
        > commit and save
    > set firewall name MGMT-to-LAN rule 1 action accept
    > commit and save


 