### nmcli
     > sudo nmcli con edit ens192
     > remove ipv4 addresses
     > set ipv4.addresses 10.0.5.234/24
     > save
     > activate
     > quit
     > You can also do it like:
         > sudo nmcli con mod ens192 ipv4.addresses 10.0.5.234/24
         > sudo nmcli networking off
         > sudo nmcli networking on 
## Cockpit
     > sudo systemctl enable --now cockpit.socket
     > sudo systemctl start cockpit
     > sudo dnf install cockpit dashboard
     > sudo systemctl restart cockpit
### On other systems specifically CENTOS
     > sudo yum install cockpit
### Joining a Domain using Cockpit
     > In the overview section there is a GUI option that says domain click on this and enter in your data.
     > Log out and then log back in using:
          > noah.stiles-adm@noah.local  
# Add DA to sudoers File
     > cd /etc/sudoers.d
     > Then create a file sys265
     > Make it look like:

![image](https://user-images.githubusercontent.com/62860262/112487571-366f5500-8d53-11eb-9399-ff941372b934.png)


