### Problems I ran into in Packet Tracer
    > Please remember to do no shut on port 1 (it defaults to shutting down)
    > Remember after setting DHCP on to turn any PC that was either static/DHCP to the other option and back to refresh it.
    > Make sure that the DHCP pool is set up properly (had a 0 instead of a 1)
    > Use crossover cables from switches to switches
    > Set ports to trunk between switches
## The order remember
    > Create the VLANs' on the distribution area
        > Make sure for any on 1 to run no shut
    > Go to the switches and define the ports
        > interface range fastethernet 0/x-y
        > and make sure to set the port properly 
            > switchport mode access vlan x or switchport mode trunk vlan x