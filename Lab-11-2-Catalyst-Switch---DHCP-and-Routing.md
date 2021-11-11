### How to create and configure a DHCP pool on a multilayer switch
    > Create DHCP Pool:
        > 'ip dhcp pool xxxx_wing_pool'
    > Sets network to assign IP's from
        > network 192.168.x.0 255.255.255.0
    > Sets the default gateway that will be assigned to clients:
        > Sets the default gateway that will be assigned to clients
    > Set lease time to 0 days and 4 hours
        > lease 0 4
    > After the connection run:
        > show ip dhcp bind
### How to configure OSPF routing on a multilayer switch
    > On the backbone
    > Create the first OSPF process on the router
        > router ospf 1
    > Let everyone know that this router is on the backbone network
        > network 192.168.202.0 0.0.0.255 area 0
    > Let neighbors in area 0 know about the VLAN/subnet local to that wing
        > network 192.168.x.0 0.0.0.255 area 0 (x is vlan #)
    > show ip route