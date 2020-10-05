# Configuring a Certificate Authority
    > Look at the steps for CA's
![image](https://user-images.githubusercontent.com/62860262/95138584-938d3500-0738-11eb-8836-aad361d687d6.png)

## CentOS
    > Create another VM different from the webserver VM
    > Should look like:
![image](https://user-images.githubusercontent.com/62860262/95138675-c8998780-0738-11eb-814b-294c6d5b2160.png)
 
### Enable SSH
    > sudo dnf -y install openssh-server
    > sudo systemctl start sshd
    > sudo systemctl status sshd
    > To make sure it runs everytime 
    > sudo systemctl enable sshd
### Allowing a port through firewall for ssh
    > firewall-cmd --zone=public --add-port=*port number*/tcp --permanent
    > firewall-cmd --reload
### To connect ssh
    > ssh *user on system*@ipaddress of system
