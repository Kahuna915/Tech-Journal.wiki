* [[Linux commands playbook]]
# Linux Configuration
    > Check for IP address using ifcongif
    > If not assinged read on...
## Changing IP settings
    > Use the nmtui command
    > Edit connection ens192
    > Use the arrows to navigate 
    > Change IPv4 from automatic to manual
    > Add the IP in and the /24 for the subnet mask or whatever your subnet is
    > Fill in the gateway and other areas
    > Make sure there's "x" in automatic connect
    > Hit hostname, create your hostname
    > Hit quit 
### Make sure to restart the system after changes
    > After changing if you do ifconfig you probably won't have IP 
    > Type systemctl restart network
# Adding Privaleged user
    > Type useradd "nameoftheuser"
    > To give "nameofuser" a password tpype passwd "nameofuser"
## Giving admin privalges to "nameofuser"
    > Type "usermod -aG wheel "nameofuser"
### Remember to set up a DNS record for the linux dhcp
    > To do this refer to last weeks lab or remeber to go to DNS--> Manager --> New AAA host --> created record and update record!
 ## How to SSH(Secure shell)
    > To use SSH the command is:
    > ssh noah@dhcp01-noah.stiles.noah.local
