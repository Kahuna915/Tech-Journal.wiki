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