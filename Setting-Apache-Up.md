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
    > Then save and exit and restart sshd systemctl restart sshd
    > Then ssh from ad02 to web01 
    > ssh noah@web01-noahstiles
## Running apache 
    > While ssh switch to root and install apache(yum install httpd)
    > Make sure to add the ports to firewall by doing 
    > firewall-cmd --permanent --add-port=80/tcp | firewall-cmd --permanent --add-port=443/tcp 
    > MAKE SURE TO RELOAD FIREWALL!!
    > firewall-cmd --reload
    > Then make sure to enable httpd 
    > systemctl enable httpd
### Removing files and setting up our web server!
    > delete welcome.conf file path is (/etc/httpd)
    > create a file named index.html in /var/www/html/
    > Use html format for file