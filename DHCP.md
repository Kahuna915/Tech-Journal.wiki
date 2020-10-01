* [[Securing SSH]]
* [[Linux File Permissions]]
# DHCP Lab 04
## Install DHCP Services
    > First things first SSH from AD01 --> DHCP01
    > To do this we are going to use putty!
    > On AD01 go to https://www.chiark.greenend.org.uk
    > Connect to the right host using putty
    > Now to install DHCP use sudo yum install dhcp (it executes it as root)
## Configuring DHCP Services!!!!
    > Run sudo -i to become root for a few commands
    > Now using vi/nano we are going to edit the file
    > I used vi /etc/dhcp/dhcpd.conf
    > Make it look like:
![image](https://user-images.githubusercontent.com/62860262/94837038-ba1e3980-03e1-11eb-9bea-3a432abb1328.png)
### Starting DHCP Services
    > systemctl start dhcpd
    > Then check its status to make sure it is running correctly
    > Enable it to start at boot:
    > systemctl enable dhcpd
## Configuring Firewall to allow incoming DHCP requests
    > firewall-cmd --add=service=dhcp --permanent
    > firewall-cmd --reload
    > firewall-cmd --list-all
# Windows 10 DHCP Client
    > Go to internet protocol version 4 (TCP/IPv4) Properties
    > Hit obtain an IP automatically
## DHCP clients lease time
    > Go into the file and write default-lease-time *seconds*;
    > To set the max-lease-time *seconds*;
### DHCP Packets
    > Transaction ID is different so the host can see the different requests by the user
    > DHCP Release is from the ipconfig /release which forgets the IP
    > DHCP discover, offer, request and ack are all from ipconfig /renew which sets new ip