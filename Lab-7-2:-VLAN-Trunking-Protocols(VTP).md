### Commands to set the VTP mode, domain name, and password
    > enable
    > configure terminal
    > hostname *name*
    > vtp mode *server/client*
    > vtp domain *domainname*
    > vtp password *password*
### How to set a VLAN's name and number via the terminal
    > In config mode (enable + config t)
    > vlan *number*
    > name *nameofvlan)
    > Keep doing it till all your vlans are setup
### Explanations of the "sh vlan brief" and "sh vtp status" commands and what information they give us
    > sh vlan brief:
        > Shows the name of the Vlans and number, plus the status of it and the ports that it is on
    > sh vtp status:
        > This command shows use the configuration of VTP
        > It shows the maximum allowed VLANs, the number of VLANs, the domain name, when it was modified, and which mode the machine is in(transparent, server, client)