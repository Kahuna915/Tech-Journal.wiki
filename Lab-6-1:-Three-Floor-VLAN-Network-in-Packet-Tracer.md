## How to define VLANs and to show the VLANs on a switch
    > In cli config mode run:
        > vlan 200(# that you want the vlan to be defined by)
        > name Sales (name of the vlan)
        > exit
    > In enable mode type show vlan brief to see all the vlans on the network
## How to configure a range of interfaces & How to configure access ports
    >  In config mode run: interface range fastethernet 0/1-5(this allows you to enter config mode for a range of ports)
        > Then run: switchport mode access
        > Then assign the correct vlan id to the ports: switchport access vlan 200
    > In enable mode run show vlan brief
## How to configure trunk ports and allow all VLANs to access them
    > In config mode for the apporiate gigabit interfaces(interface range gigabit 0/1-2)
    > Then run switchport mode trunk
    > Then run switch port trunk allowed VLAN all
    > From enable mode run show interfaces trunk
