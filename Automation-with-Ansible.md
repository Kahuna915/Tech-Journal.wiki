### Networking
    > controller 10.0.5.90
    > ansible1 10.0.5.91
    > ansible2 10.0.5.92
    > create deployer account on all machines and give it sudo. create a sudo account on controller too
    > Add in the DNS records
    > Make sure to reboot NetworkManager
## Ansible
    > On controller run:
    > Sudo apt install ansible sshpass python3-paramiko
    > on each machine create a file in /etc/sudoers.d/sys265 (the file is sys265, not a directory)
    > In this file write:

![image](https://user-images.githubusercontent.com/62860262/111654109-d4f13880-87de-11eb-9d7b-5b6a4e3daf87.png)

    > On controller create an RSA keypair with a passphrase. You can do that with:
    > ssh-keygen -t rsa -C "sys265"
    > eval $(ssh-agent)
    > ssh-add -t 14400
    > ssh-copy-id deployer@ansible1
## Testing ansible
    > mkdir -p /home/deployer/ansible/roles (On Controller)
    > cd into ansible and run echo ansible1-noah >> inventory.txt and then run echo ansible2-noah >> inventory.txt 
    > Then to make sure it works run ansible all -m ping -i inventory.txt
    > Add a tag into the inventory.txt file bove the mahcines you want in the tag write [webmin]
    > To use a command on a preticular tag run:
    > ansible webmin -m ping -i inventory.txt
### webmin playbook installation 
    > ansible-galaxy install seemuadmin.webmin -p roles/
    > In roles create a webmin.yml file

![image](https://user-images.githubusercontent.com/62860262/111656099-99576e00-87e0-11eb-8032-984fc7a954c0.png)

    > Execute the playbook: ansible-playbook -i inventory.txt roles/webmin.yml
### Prepare MGMT01 for ansible
    > Make sure OpenSSH SSH Server is running om mgmt01
    > ssh from the controller to mgmt
    > update your inventory.txt file with mgmt01 should look like:

![image](https://user-images.githubusercontent.com/62860262/111656530-feab5f00-87e0-11eb-9f8e-ac2edd9565d9.png)

    > Then run a ping test by running:
    > ansible windows -i inventory.txt -m win_ping -u noah.stiles-adm@noah.local --ask-pass
    > Do the same to wks01 but you will get a fail message
    > To fix this either ssh into wks01 or create a file in /home/deployer/ansible/ansible.cfg
    > Make it look like:

![image](https://user-images.githubusercontent.com/62860262/111656993-6a8dc780-87e1-11eb-90f1-4554b7d13a7a.png)

## Chocolatey
    > Construct this playbook in roles/windows_software.yml
 
![image](https://user-images.githubusercontent.com/62860262/111657189-94df8500-87e1-11eb-9d15-79993b39f035.png)

    > Run the playbook:
    > ansible-playbook -i inventory.txt roles/windows_software.yml -u noah.stiles-adm@noah.local --ask-pass
