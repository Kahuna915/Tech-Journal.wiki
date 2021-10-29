## Commands to enable "sticky" port security and to see port security info
    > int range r0/1-10
    > switchport mode access
    > switchport port-security
    > switchport port-security mac sticky
    > switchport port-security max 1
    > switchport port-security violation shut
    > sh port-security
    > sh port-security addresses 
    > sh port-security interface fastethernet 0/1
    > show run

## How to allow authorized machines to reconnect to the switch once a port has been shut down due to unauthorized access
    > If a port is shutdown from our security rules,
    > Make sure it's clear and run no shutdown to activate the ports
## How to shut down a range of ports on a switch
    > int range r0/1-15 
    > Shutdown