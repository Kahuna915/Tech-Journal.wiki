# Linux and Windows on Amazon's EC2
    > Prerequisites:
        > Accepted invitation to the classroom
## Redhat Instance:
    > AWS console
    > EC2 --> Launch a virtual machine
        > Select a free iso (Redhat enterprise)--> Make sure t2 micro selected --> hit next --> Launch VM 
    > Create a new key pair SYS265SP21 and make sure to download the keys!!!!!!!
    > From here go into puttygen and select file load new key, save this file
    > From here type in the IP of the virtual machine in putty, and then go down to the session and select auth and put your key there then hit save the configuration 
    > And then connect default username is...ec2-user or root
        > You're in!
### How to update and install python3.8
    > To update
        > sudo yum update
    > To install python 3.8:
        > sudo dnf install python3
### Firewalls in EC2
    > mkdir test-firewall
    > cd test-firewall/ 
    > echo "testing EC2 firewall" > index.html
    > python3 -m http.server 9000
