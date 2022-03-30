## First set up the network
    > Enter the correct IPs for the routers
## Configure OSPF on the routers:
    > Create an OSPF instance:
        > router ospf instance_number [1 is fine]
    > Then we need to advertise on area 0 all the router you are on directly connected networks
        > network network_address wildcard_mask area 0
### Any problems?
    > Setting IPs was a little confusing because there was so much going on, but after sitting down and looking at it, I was able to figure it out.