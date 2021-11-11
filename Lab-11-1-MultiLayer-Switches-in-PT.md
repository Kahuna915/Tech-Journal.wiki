### How to enable routing on a multilayer switch
    > Enter config mode
    > run 'ip routing' to enable the layer 3 functionality 
### How to create a virtual interface on a multilayer switch and assign it an IP address
    > Each VLAN/Subnet needs a default gateway if traffic is going to cross between vlans/subnets. Instead of using a physical router, we can use the virtual router on the Multilayer Switches. This is done by creating "virtual interfaces" on the Multilayer Switches.
    > To do so:
        > run 'interface vlan 5' (this puts us into vlan 5 where we can configure it)
        > run 'ip address ip_address_of_what_you_want_the_gateway_to_be subnetmask'
            > Example: ip address 10.20.5.1 255.255.255.0
### How to set a default route on a router
    > Run 'ip route 0.0.0.0 0.0.0.0 ip_address_of_next_hop 
    > The next hop is the IP address of the other router on a network/subnet both devices share.