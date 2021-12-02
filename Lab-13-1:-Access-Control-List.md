### Commands to create a standard ACL on a Cisco switch, with an explanation of each option (for example, inbound vs. outbound)
    > ip access-list standard *nameofacllist*
        > Add in ACL statements
    > exit and then go into interface for the particular vlan/port it runs on
        > interface fastethernet 0/0
        > ip access-group *nameofacllist* in(for inbound)
    > Standard is: ip access-list standard name_of_list | followed by rules...permit/deny ip_address wildcard mask(subnet mask inverted)

### Commands to create an extended ACL on a Cisco switch, with an explanation of each option (for example, inbound vs. outbound)
    > ip access-list standard *nameofacllist*
        > Add in ACL statements
    > exit and then go into interface for the particular vlan/port it runs on
        > interface fastethernet 0/0
        > ip access-group *nameofacllist* out(for outbound)
    > Extended is: IP access-list extended name_of_list | followed by rules... permit/deny protocol source_ip wildcard mask destination ip wildcard mask and port. 

### How to apply an ACL to a switch interface
    > interface fastethernet 0/0
        > ip access-group *nameofacllist* in/out