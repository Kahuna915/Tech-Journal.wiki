# Difference between A Records and PTR Records:
    > A Records translate machine names to IP addresses 
        > jets.com IN A 192.168.1.1
    > PTR records translate IP address to machine names!
        > 1.168.1.192.in-addr.arpa. IN PTR jets.com
# Uncheck block RFC1918 Private Networks:
    > The private IP addresses are used to conserve IPv4 addresses from depletion by reserving ranges of IPV4 addresses for the devices which are inside a private network. I believe this stops devices on the LAN from communicating with anything outside the LAN.
# Upstream Gateway:
    > Allows for the devices to communicate on both subnets, data following up the chart of the system. 