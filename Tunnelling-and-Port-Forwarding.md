## Web01's index.html
    > cd /var/www/html
    > vi index.html 
### NAT destination rule on fw01, establish port forwarding to web01 from the WAN
    > set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"
    > set nat destination rule 10 destination port 80
    > set nat destination rule 10 inbound-interface eth0
    > set nat destination rule 10 protocol tcp
    > set nat destination rule 10 translation address 172.16.50.3
    > commit & save
## ViewPortal -> Putty -> JumpBox # Tunneling with PuTTY
    > the host name is 192.168.4.32 and port 2222
    > Save the session and then go to ssh expand the menu
    > click tunnels and put source port 8080 and select Dynamic, Auto
    > Click add
    > Then save and then open the session
## Proxy Google chrome
    > stop and restart google viewportal champlain 
    > Go to internet properties and then connections
    > Hit LAN settings
    > check box that says use a proxy servcer for your LAN and then under SOCKS type localhost 8080 as the port
    > after done with proxy unclick the changes you made.