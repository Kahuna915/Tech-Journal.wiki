# How to create pools
    > In services tab, enable dhcp
    > Create the name and then the correct info
# Working with serverPool
    > Make sure to select the right information or it won't work
    > If you run into snag look at the config files of the switches
    > Make sure to put the default gateway of the subnet
    > Max users should be to the closest possible number for the subnet
    > starting IP should start 5, 10 ,20, or 100

# Assigning ip helper addresses
    > Go into the interface:
        > config t, interface vlan XX
        > Once in vlan config; use ip helper-address and use the IP address of the DHCP server
        > Make sure to do it for each vlan
# Any issues you encountered
    > Double check the IP's and make sure they match.
    > Only one core switch needs addressed due to communication!
