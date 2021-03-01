## Logging of firewall denied traffic
    > set system syslog host 172.16.200.10 facility authpriv level info
    > set system syslog host 172.16.200.10 facility kern level debug

![image](https://user-images.githubusercontent.com/62860262/109504986-2624cc80-7a6a-11eb-864d-6c43c15b1d94.png)

## Allowing Network Time Protocol
    > set firewall name DMZ-to-WAN rule 10 action accept
    > set firewall name DMZ-to-WAN rule 10 destination port 123
    > set firewall name DMZ-to-WAN rule 10 protocol udp
    > and then do set firewall name WAN-to-DMZ rule 1 action accept
    > set firewall name WAN-to-DMZ rule 1 established enable
### PROXY01
    > firstly nmtui this machine and set IP, Gateway and such
    > Create sec350.conf in /etc/rsyslog.d in this file make it:

![image](https://user-images.githubusercontent.com/62860262/109505982-26719780-7a6b-11eb-834c-09c73bdf8bf8.png)

    > Temporary WAN access:
        > set firewall name DMZ-to-WAN rule 20 action accept
        > set firewall name DMZ-to-WAN rule 20 description "Temp HTTP from proxy01 to WAN"
        > set firewall name DMZ-to-WAN rule 20 destination port 80
        > set firewall name DMZ-to-WAN rule 20 protocol tcp
        > set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
     > commit but don't save 
     > On proxy01 run sudo yum install squid -y 
     > add a sudo user and disallow remote root login /etc/ssh/sshd_config
### Firewall!
     > firewall-cmd --add-service=squid --permanent
     > firewall-cmd --reload
     > Allows squid through firewall
### Squid configuration
     > backup /etc/squid/squid.conf in squidbackup.conf

![image](https://user-images.githubusercontent.com/62860262/109507292-92a0cb00-7a6c-11eb-8246-7ef2a2e29618.png)

![image](https://user-images.githubusercontent.com/62860262/109507369-a815f500-7a6c-11eb-8eba-aa0604606b31.png)

## proxy01 rsyslog client configuration
     > systemctl restart rsyslog.d after you made that sec350.conf file
### Configuring wks01 to use the Web Proxy in the DMZ
     > Configure the proxy on wks01 browser and navigate to champlain.edu ... it should fail!
     > look at index-"remote-syslog" process=kernel host="fw01-noahstiles" DPT=1329
         > On fw01 create a LAN-to-DMZ rule 
             > set firewall name LAN-to-DMZ rule 20 action accept
             > set firewall name LAN-to-DMZ rule 20 adestination address 172.16.50.4
             > set firewall name LAN-to-DMZ rule 20 destination port 3128
             > set firewall name lAN-to-DMZ rule 20 protocol tcp
     > Try again...it will fail!
         > On fw01 we need to create a DMZ-to-WAN Rule 
             > set firewall name DMZ-to-WAN rule 20 action accept
             > set firewall name DMZ-to-WAN rule 20 description "Proxy outbound"
             > set firewall name DMZ-to-WAN rule 20 protocol TCP
             > set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
     > Now try to go to champlain.edu again from the workstation! It should work

## Locking down LAN-to-WAN firewall
     > LAN-to-WAN delete rule 1 action accept
### Linux Updates!
     > On both log01 and web01 edit a file
     > /etc/yum.conf

![image](https://user-images.githubusercontent.com/62860262/109509206-a8af8b00-7a6e-11eb-8501-1d2c5f17d708.png)

     > in the /etc/yum.repos.d/CentOS-Base.repo
     > comment out all of the mirrolist lines and uncomment the baseurl lines
 
![image](https://user-images.githubusercontent.com/62860262/109509458-e4e2eb80-7a6e-11eb-973a-7cc34cc20f09.png)

     > Run a yum clean all on both machines and then yum search Wireshark

## Field Extraction
     > index="remote-syslog" process=kernel
     > Click on actions --> field extraction --> regular --> next --> select WAN-to-DMZ --> name it --> validate it
     > search it by index="remote-syslog" process=kernel | top limit=20 firewall (this is what I named it)
### Field extraction source IPs
     > index="remote-syslog" process=kernel
     > Click on actions --> field extraction --> regular --> next --> select Source IP --> name it --> validate it
     > search it by index="remote-syslog" process=kernel | top limit=20 *whatever you named it*