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

