# Set up Apache to listen on port 8008
    > For Ubuntu/Debian-based servers - sudo nano/vi /etc/apache2/ports.conf
    > For Red Hat-based servers - sudo nano/vi /etc/httpd/conf/httpd.conf
    > In the document next to listen on 80 put the port you also want so 8008
    > After the change restart apache systemctl restart httpd
## Firewall
    > Update the firewall to allow the prot you added
    > firewall-cmd --permanent --zone=public --add-port=*port number*/tcp
    > Reload the firewall again firewall-cmd --reload
    > systemctl restart firewalld