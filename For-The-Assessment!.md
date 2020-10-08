# For the assessment rebuilding the keys for my website.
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


# Making a webpage
    > go to /var/www/html as root (cd)
    > Create a file using vi example: index.html (webserver looks for index.html for homepage use index):

![image](https://user-images.githubusercontent.com/62860262/95137173-8753a880-0735-11eb-8e2f-97515dcc707f.png)
![image](https://user-images.githubusercontent.com/62860262/95137264-b2d69300-0735-11eb-95cc-561f71845cea.png)
   
    > Go to webpage http://ipaddress (is your webpage there? If not:
    > The document jets.html has to be in /var/www/html in order to work!



# Configuring a Certificate Authority
    > Look at the steps for CA's
![image](https://user-images.githubusercontent.com/62860262/95138584-938d3500-0738-11eb-8836-aad361d687d6.png)

## CentOS
    > Create another VM different from the webserver VM
    > Should look like:
![image](https://user-images.githubusercontent.com/62860262/95138675-c8998780-0738-11eb-814b-294c6d5b2160.png)
 
### Enable SSH
    > sudo yum –y install openssh-server openssh-clients
    > sudo systemctl start sshd
    > sudo systemctl status sshd
    > To make sure it runs everytime 
    > sudo systemctl enable sshd
### Allowing a port through firewall for ssh
    > firewall-cmd --zone=public --add-port=*port number*/tcp --permanent
    > firewall-cmd --reload


### configure a Certificate Authority using OpenSSL.  You will then request a certificate from a separate web server - and use your CA to issue that certificate.
# Create the Certificate Authority
     > File System Prep (On the CentOS server)
     > cd /etc/pki/CA
     > touch index.txt
     > echo 1000 > serial 
## Create your CA's private key
     > openssl genrsa -des3 -out private.cakey.pem 2048
### Create your CA certificate
     > openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem
     > Fill the prompts accordingly
# Create the certificate request on your web server
    > On your second VM 'CA'
    > Generate a private key for the webserver and a certificate request file
    > openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr
    > make sure all the entries are the same as the other
    > Do not forget the password!
    > SCP the csr file to the CA
    > scp websrv.csr yourusername@remotehost.edu /etc/pki/CA
### Sign the certificate on the Certificate Authority
    > On the Certificate Authority Server
    > openssl ca -out websrv.crt -infiles websrv.csr
    > Using SCP transfer websrv.crt back to the web server 
    >  scp websrv.csr yourusername@remotehost.edu /etc/pki/CA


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



