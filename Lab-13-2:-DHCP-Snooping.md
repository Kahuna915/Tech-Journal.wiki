### How to configure DHCP snooping on a switch
    > Turn on DHCP snooping for a switch:
        > ip dhcp snooping
    > Enable snooping on any VLANs that use DHCP
        > ip dhcp snooping vlan 10
    > Set the interface facing the DHCP server as Trusted
        > interface gi0/4
        > ip dhcp snooping trust

### How to set the DHCP snooping rate limits on a switch
    > On trusted ports (those facing DHCP server)
        > ip dhcp snooping limit rate 25 (25-100)
    > If you are very worried about Rogue DHCP
        > interface fa0/2-48 (range of ports)
        > ip dhcp snooping limit rate 10 (5-15)