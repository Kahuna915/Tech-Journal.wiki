### Command used to set a switch to be a root bridge
    > On the switch you want to be the root bridge
        > In config mode
        > Run 'spanning-tree vlan 1 priority 4096' or run 'spanning-tree vlan 1 root primary'
### Command used to set a switch to be a secondary root bridge
    > In config mode
    > Run 'spanning-tree vlan 1 root secondary'
### Command to set up PortFast on a switch
    > To get rid of the 30-50 second delay
    > We use portfast!
        > In config mode type:
            > interface Fastethernet '#ofport'(0/5)
            > Then run 'spanning-tree portfast'
    > What if you wanted to do this for a range of ports?
        > In config mode
            > Run interface range fastethernet '#ofports' 0/5-12 
            > Run: 'spanning-tree portfast'