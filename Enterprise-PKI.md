# Creating a Standalone Certificate Authority
    > Go to /etc/pki/misc
    > Run: ./CA -newca
## WEB01 Certificate Signing Request:
    > SSH into web01 from srv01
    > As a user(noah) run:
        > openssl genrsa -aes256 -out web01.secure.key
        > Remove any passphrase:
        > openssl rsa -in web01.secure.key -out web01.key
### Create a Cert signing request:
    > run openssl req -new web01.key -out web01.csr
    > To decode the key you can run:
        > openssl req -in web01.csr -noout -text
## Signing the CSR
    > First pull the web01.csr from srv01 and push it to the CA
    > On srv01 you can run:
        > scp noah@172.16.50.5:/home/noah/web01.csr
        > Then run:
            > scp web01.csr noah@172.16.200.12:
    > No on CA move to the /etc/pki/CA/newcerts directory
    > On the CA sign the cert by running:
        > openssl ca -in web01.csr -out web01.cert
        > On CA open the cert file and delete everything to the "---beging certificate---" line.
        > Then run, cp web01.cert /home/noah/
        > Then send a copy over to srv01:
            > scp noah@172.16.200.12:/home/noah.web01.cert .
        > Push it to web01:
            > scp web01.cert noah@172.16.50.5
        > Cp /etc/pki/CA/cacert.pem .
        > edit it and delete everything but ---begin certificate--
        > Copy it over to srv01 and then to web01
            > scp noah@172.16.200.12:/home/noah/cacert.pem .
            > scp cacert.pem noah@172.16.50.5
        > On web01 examine the cacert.pem file
            > openssl x509 -in cacert.pem -noout -text
### WEB01 SSL
     > on web01 sudo mkdir /etc/httpd/ssl
     > sudo cp cacert.pem web01.cert web01.key /etc/httpd/ssl/
     > sudo chown -R root:apache /etc/httpd/ssl
     > sudo chmod 640 /etc/httpd/ssl/*
     > sudo ls -l /etc/httpd/ssl
     > Modify the /etc/httpd/conf.d/ssl.conf file to reference the locations of our ticket

![image](https://user-images.githubusercontent.com/62860262/114401266-c1808580-9b70-11eb-9bb5-5841de60e634.png)

## SELinux
    > On web01
    > sudo restorecan -R /etc/httpd
    > ls -lZ /etc/httpd/ssl
    > Update your firewall and restart httpd
### Trust the CA on wks01 or mgmt01
    > Open manage computer certificates control panel app
    > Import your trusted root certification authorities certificate store
    > hostname mismatch:
        > Change C:\Windows\System32\drivers\etc\hosts
        > at the bottom type your IP address and then tab and write web01-noah
        > Restart your machine
        > It should work!