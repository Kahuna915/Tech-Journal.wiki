### Configuring rw01
    > First: Make sure network adapter is set to SEC350-WAN
![image](https://user-images.githubusercontent.com/62860262/105878910-8c33b500-5fcf-11eb-9941-c97a0fffa21d.png)

     > After this start up the machine, switch to root using sudo su.
     > Then run through these commands:
     > adduser *nameofuser* 
     > usermod -aG sudo *nameofuser* (adds it to the sudo group)
     > Then reboot the system
### Wiring rw01
     > Hit on Network --> IPV4 settings 
     > Switch it to manual, and then enter in the address with the subnet mask, gateway, and DNS server, then hit save!

![image](https://user-images.githubusercontent.com/62860262/105879449-30b5f700-5fd0-11eb-82da-82f2ed1c79cd.png)

### Configuring basic routing on fw01
     > Make sure the connections look similar to this:
![image](https://user-images.githubusercontent.com/62860262/105883080-6bba2980-5fd4-11eb-92ad-fdc6d6649d28.png)

     > Remember in Vyos configure, commit, save and exit!
     > To set the hostname we do:
![image](https://user-images.githubusercontent.com/62860262/105883195-94422380-5fd4-11eb-8f85-b196e4180e23.png)

     > If there is DHCP setup... run delete interfaces ethernet eth0 address dhcp
     > After deleting DHCP, time to set up the interfaces!
     > We run configure --> set interfaces ethernet eth0 address 10.0.17.143/24 commit --> Save
     > Then we want descirptions we run configure --> set interfaces ethernet eth0 description SEC350-WAN --> commit--> save--> exit 
     > You continue this process for the rest!
     > Setting gateway and DNS
     > run configure--> set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 --> set system name (hit tab) --> set system name-server 10.0.17.2 --> commit --> save

### Configuring Web01
    > Make sure the network adapter is on SEC350-DMZ-noah.stiles
    > add a user using adduser *noah* --> passwd *noah* --> usermod -aG wheel *noah*
    > nmtui, adjust the settings appropriately

## Configuring fw01 for NAT and DNS forwarding in fw01
    >  On Fw01 do:
![image](https://user-images.githubusercontent.com/62860262/105886433-68c13800-5fd8-11eb-8fd4-772cd571bd0d.png)

    > On web01 you should be able to ping 8.8.8.8 but not be able to nslookup it.
### Configure fw01 for DNS forwarding 
    > On fw01 configure it like so:

![image](https://user-images.githubusercontent.com/62860262/105886848-eab16100-5fd8-11eb-9bc9-57bd89f65c33.png)

    > ON web01 you should be able to ping google.com and lookup google.com 
