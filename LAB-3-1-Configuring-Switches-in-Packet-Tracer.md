### How to set a password for 'enable' on a switch
    > enable
    > config t
    > enable password cisco
    > enable secret student
    > service password-encryption
### How to set a username for remote switch logins
    > username 'insetusernamehere' password 'insertpasswordhere'
### How to enable SSH access on a switch
    > Set a domain name: ip domain name admin
    > crypto key generate rsa
    > enable password admin
    > Set username and password for local login: username 'admin' password 'admin'
    > ip ssh version 2 (specifies the version of ssh we want to use) 
    > Connect to vty lines and configure the SSH protocol
       > line vty 0 15
       > transport input ssh
       > login local
    > That is it 
### How to configure LINE (remote connections via telnet/ssh) and CONSOLE access (through console cable)
    >  For telnet configuration, 
    > line vty 0 15
       > exec-timeout 8 20
       > password 'insertpassword'
       > logging synchronous
       > login
       > history size 15
    > That is it 
    > To telnet and ssh from switch to switch using the cable
       > Connect to one Switch and stay out of config then run: telnet 'ipaddressofswitch'
       > Do the same thing with ssh
### How to show the MAC address table on a switch
    > From the switch console run "show mac address-table"