![image](https://user-images.githubusercontent.com/62860262/160883872-2dab326a-c19a-42d7-a5b9-15db18b4240f.png)

# We will setup foster 202 Company first:
## Configuring interfaces
    > Start with the simplest network
    > Configure the interfaces
    > Assign correct vlan address with the appropriate port
# Configure routing
    > OSPF will build a routing table which in turn means no static routes are needed
    > Firstly on the BTV router turn on routing, then create an ospf instance, then configure the instance to advertise all directly connected networks.
    > Remember OSPF config uses wildcard notation for subnet masks!!
# Now we will set up the entirety of the network:
    > First set up a default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (the ISP)
    > In the OSPF config on the BTV router run default-information originate
    > Then still on the BTV router use "redistribute ospf 1" within the BGP config to advertise all of the Foster routes
## BGP routing for ISPs, Partner, Customer and external Foster 202
    > you define the router instance:
        > router bgp AS_Number_of_router
    > Identify neighboring networks: 
        > in config-router run neighbor ip_of_peer remote-as AS_number_of_peer
    > And then advertise Networks within the AS
        > example: ( config-router) network 10.200.24.0 mask 255.255.255.0