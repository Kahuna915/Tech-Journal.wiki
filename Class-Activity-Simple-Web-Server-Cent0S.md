# Class Activity-Simple Web Server-CentOS
### Set Network Adapter to Bridged
# Set-up Apache/HTTPD
    > Run dhclient to request an Ip address
    > Type ip addr to see if you have an ip, try to ping google
    > yum install -y httpd
    > firewall-cmd --permanent --add-port=80/tcp
    > firewall-cmd --reload
    > firewall-cmd --query-port=80/tcp (should say yes)
    > systemctl start httpd
    > systemctl status httpd
## Checking our server
    > curl http://ipaddress | grep "working properly"
    > Go to IP to see if apache server is there!
  

