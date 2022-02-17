# Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
    > enable - allows us to show config
    > config t - allows us to go into configuration mode
    > config-if - tells us that we are in a certain interface making changes for certain aspects
# Commands to create VLANS on switch
    > vlan x (x = vlan number)
    > name student (student = the name of the vlan)
    > end
# Setting access and trunk ports on switch
    > switchport mode trunk 
    > switchport mode trunk vlan x
    > or 
        > switchport mode access 
        > switchport access vlan x 
        > end
# Configure interfaces in "ranges"
    > interface range fastethernet 0/1-4