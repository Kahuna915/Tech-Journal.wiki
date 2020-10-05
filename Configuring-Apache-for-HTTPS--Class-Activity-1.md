# Setting up Certificate and Key on web server
    > On your CentOS Web Server - make sure to copy the files into the following locations:
    > Web Server certificate: /etc/pki/tls/certs
    > Web server private key: /etc/pki/tls/private
    > Install mod-ssl for apache:
    > yum -y instasll mod_ssl
    > If done correctly it should work but update /etc/httpd/conf.d/ssl.conf
    > Find SSLCertificateFile and make sure the path and filename match your certificate file
    > Find SSLCertificateKeyFile and make sure the path and filename match your key file
    > Update firewall to allow port 443 and reload the firewall 
    > firewall-cmd --zone=public --add-port=443/tcp
    > Restart httpd
    > Your server should now have a certificate that works on HTTPS!!!!