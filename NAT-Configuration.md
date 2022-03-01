![image](https://user-images.githubusercontent.com/62860262/156241513-ab7682fd-6190-481f-bc1f-3fba4df6f10b.png)

### First, configure the proper interfaces on Router 1
    > enable
    > config t
    > interface fastethernet 0/0
    > ip address 10.0.0.1 255.0.0.0
    > no shutdown
    > interface serial 0/0/0 
    > ip address 20.0.0.2 255.0.0.0
    > no shutdown
### Configure proper interfaces on Router 0:
    > interface fastethernet 0/0 
    > ip address 30.0.0.1 255.0.0.0
    > clock rate 64000
    > bandwidth 64
    > no shutdown
### Second, configure routing:
    > On router 1: ip route 30.0.0.0 255.0.0.0 20.0.0.1
    > On router 0: ip route 50.0.0.0 255.0.0.0 20.0.0.2
### Configure Static NAT on Router 1:
    > interface fastethernet 0/0
    > ip nat inside
    > interface serial 0/0/0 
    > ip nat outside
    > Create a static rule: ip nat inside source static 10.0.0.2 50.0.0.1

![image](https://user-images.githubusercontent.com/62860262/156242916-a69cf1e7-989c-47a5-8049-257a0cb8b7b2.png)

# Configure PAT:
### On router 1:
    > Define outside and inside like previously done
    > Create address pool:
        > ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
    > Create am access-list which defines internal IPs that can use the Public IP pool test
        > access-list 1 permit 192.168.0.0 0.0.0.255
    > Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses)
    > can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients:
        > ip nat inside source list 1 pool test overload
