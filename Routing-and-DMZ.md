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
### Configuring log01
    > Make sure to edit the settings and connect the network adapter to DMZ
    > Then after that, power it on and add a user, change the hostname and addresses using nmtui
### Configuring httpd on web01
    > Install httpd, then add in the ports 80, 443 TCP for the httpd server
    > sudo firewall-cmd --permanent --zone=external-add-port=80/tcp | firewall-cmd --permanent --zone=external-add-port=443/tcp
    > Then firewall-cmd --reload
### Testing httpd on web01 from rw01 
    > Go back to rw01 and go into edit connection and into IPV4 settings click on routes and then add the route
![image](https://user-images.githubusercontent.com/62860262/105912448-7d61f800-5ff9-11eb-9dfb-fc1e0de913f7.png)

    > Make sure to close the internet and reopen it / Restart the network!!!!!
### Configuring rsyslog services on log01
    > Add port 514 for both UDP and TCP
    > sudo firewall-cmd --per,amemt --zone=external-add-port=514/udp 
    >  sudo firewall-cmd --per,amemt --zone=external-add-port=514/tcp
    > Go into /etc/rsyslog.conf and make these changes: 
![image](https://user-images.githubusercontent.com/62860262/105912803-00834e00-5ffa-11eb-8b28-f2395445f57b.png)

### Configuring rsyslog client on web01
    > create the file shown below in /etc/rsyslog.d/sec350.conf
![image](https://user-images.githubusercontent.com/62860262/105913132-67a10280-5ffa-11eb-8132-066dbdcc8657.png)

    > test to see if it works:
    > On Web01: 

![image](https://user-images.githubusercontent.com/62860262/105913311-a040dc00-5ffa-11eb-826e-bf22d23849d2.png)

    > On log01:
![image](https://user-images.githubusercontent.com/62860262/105913353-b5b60600-5ffa-11eb-8dc0-cda8dc3d86aa.png)

### SSH around
    > After all this you should be able to ssh from rw01 --> web01 --> log01 using the IP addresses of all of them!