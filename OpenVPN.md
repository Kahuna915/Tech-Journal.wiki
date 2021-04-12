### Prerequsites:
    > Download an active directory and create two accounts, one admin:
### Create a certificate revocation list
    > As root on ca go to /etc/pki
        > echo 1000 > CA/crlnumber
        > openssl ca -gencrl 
## Create a CSR and keypair on edge01:
    > set service ssh listen-address 172.16.150.2
    > commit and save
    > On srv01 ssh into edge and then type sudo -i
        > mkdir cert; cd cert
        > openssl req -new -newkey rsa:2048 -nodes -keyout edge01-noah.key -out edge01-noah.csr
    > Transfer the car from edge01 to the newcerts directory on CA
    > ON CA in the newcerts directory run openssl ca -in edge01-noah.csr -out edge01-noah.cert
    > Transfer the signed cert back to edge01 /root/cert directory and also transfer the cacert.pem
    > On edge01 go into /root/ert and run oppenssl dhparam -out dh2048.pem 2048
    > copy cacert.pem, dh2048.pem, fw01-harry.cert and fw01-harry.key to /config/auth.  The .csr file is no longer needed.
## Create the openvpn vtun0 interface:
![image](https://user-images.githubusercontent.com/62860262/114404113-68feb780-9b73-11eb-9874-9018c8b1ea10.png)

### Create Zone and firewalls for new interface
    > create a firewall for:
![image](https://user-images.githubusercontent.com/62860262/114404308-951a3880-9b73-11eb-8db6-60aa78b2023c.png)

    > Make sure to add them to zones
## Provisioning VPN Clients
    > On CA create a directory for rw01s certs
        > cd /etc/pki/CA
        > mkdir -p vpn/rw01
        > cd vpn/rw01/
        > openssl req -new -nodes -keyout rw01.pem -out rw01.csr
        > In /etc/pki/CA/vpn/rw01
            > sign the certificate:
            > openssl ca -in rw01.csr -out rw01.cert
        > Transfer the files to rw01 by
        > in /etc/pki/CA/vpn/rw01, cp /etc/pki/CA/cacert.pem .
        > cd ..
        > zip -er client_keys.zip rw01
            > scp client_keys.zip noah.stiles@cyber@10.0.17.3:
## Configure the VPN client rw01
     > scp noah.stiles@cyber@10.0.17.3:~/client_keys.zip .
     > Then unzup client_keys.zip (all on terminal rw01)
### Setting VPN Up
     > edit connection add vpn, if open vpn fails to show up download the network-manager-openvpn-gnome package and restart network manager. 
     > edit VPN-to-Sec350 vpn and add in all your certificates
     > Note: for rw01.cert you have to enter the rw01.cert by doing ctrl+L
     > Your VPN is set up!
## Firewall setup:
     > We want to set up VPN<-->LAN & VPN<-->DMZ

![image](https://user-images.githubusercontent.com/62860262/114405781-fee71200-9b74-11eb-934e-6b8daa64a078.png)

![image](https://user-images.githubusercontent.com/62860262/114405853-0f978800-9b75-11eb-938f-be47dc9629e2.png)

![image](https://user-images.githubusercontent.com/62860262/114405935-2047fe00-9b75-11eb-9d87-57367f14f122.png)

![image](https://user-images.githubusercontent.com/62860262/114406081-3e156300-9b75-11eb-98e0-caff253f28db.png)

Firewall management:

![image](https://user-images.githubusercontent.com/62860262/114406147-4cfc1580-9b75-11eb-90c7-6086b30fe517.png)
