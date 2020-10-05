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