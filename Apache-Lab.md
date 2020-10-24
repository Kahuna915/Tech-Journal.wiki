### Pre-lab
    > Change IP address to 10.0.5.4 using the nmtui 
    > Change the VSphere network to LAN
    > Changing hostname is in nmtui
    > To create user (useradd "Nameofuser" --> Password type: passwd 'nameofuser'
    > Make the user have sudo (usermod -aG wheel 'nameofuser'
# SSH security
    > In a remote work environment we do not want people to ssh as root directly
    > To disable this you go in /etc/ssh/ using cd and vi/nano the sshd_config
    > Or you can vi /etc/ssh/sshd_config
    > You scroll down until you see PermitRootLogin Yes and you change 'yes' to 'no' and delete the '#'
