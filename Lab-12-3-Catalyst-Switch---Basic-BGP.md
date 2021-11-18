### How to configure OSPF routing on a multilayer switch (from last week's lab)
    > On the wing switches run: 'router ospf 1'
    > run 'network 192.168.202.0 0.0.0.255 area 0
    > network 192.168.x.0 0.0.0.255 area 0 (x is the vlan)
    > On the backbone run 'router ospf 1'
    > network 192.168.202.0 0.0.0.255 area 0
### How to configure BGP on your router
    >  Need to create a BGP instance for your AS#
        > run 'router bgp 1X00
        > run 'neighbor 192.168.1.1 remote-as 1000'
    > Configure the VLANS your group has
        > network 192.168.X.0 mask 255.255.255.0
    > Do not advertise the backbone VLAN or the ISP VLAN