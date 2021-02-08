* [[Setting the time zones on machines]]
## log01: Log Organization
    > On Log01 re-commet the lines in /etc/rsyslog.conf like this:
![image](https://user-images.githubusercontent.com/62860262/107230349-f8111700-69ec-11eb-978d-9f6fbeb0f74a.png)

    > On log01 create a file called /etc/rsyslog.d/03-sec350.conf
    > either type this into the file:
![image](https://user-images.githubusercontent.com/62860262/107230523-2ee72d00-69ed-11eb-9251-53ac1d22b4f6.png)

    > Or wget it; by doing wget http://10.0.17.3/sec350/03-sec350.conf
    > Make sure the file is in /etc/rsyslog.d/ directory
    > restart rsyslog service on log01 and the run the following test
    > On web01 run the comand: 
        > logger -t SEC350 Testing from web01 to log01 with custom rsyslog config
    > On log01 you can run ls -lR --color /var/log/remote-syslog/
        > Then on log01 run cat /var/log/remote-syslog/web01-noahstiles/2021.02.10.SEC350.log
### WEB01 authpriv logging
    > Lets add logging on web01 by sending authentication messages to log01.
        > Add the authpriv.* line to the sec350.conf on web01:
![image](https://user-images.githubusercontent.com/62860262/107232011-ef214500-69ee-11eb-9401-8c246da446b4.png)

    > To test this ssh from rw01 to web01 and type the password in wrong at least once!
    > On log01 run: ls -l /var/log/remote-syslog/web01-noahstiles/
        > Then cat the sshd log: cat /var/log/remote-syslog/web01-noahstiles/*sshd*.log
## Fw01 authpriv configuration
    > On the vyos configuration we are going to send authentication messages from fw01 to log01
        > In configure mode run: set system syslog host 172.16.50.5 facility authpriv level info
        > commit it then save it
    > Exit vyos until prompted to login again...login again, have one failed logon attempt. 
    > On log01 install the tree package:
        > yum install tree -y
        > Then tree the remote-syslog directory tree /var/log/remote-syslog/
        > To check the login log contents cat the *login.log located in
            > cat /var/log/remote-syslog/fw01-noahstiles/*login.log
## Splunk on Log01
    > On log01 wget splunk over...
        > wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm
    > Then rpm -ivh splunk-8.0.5.rpm
        > To start splunk we cd /opt/splunk/bin 
        > Then ./splunk start --accept-license
        > ./splunk enable boot-start
    > Add port 8000/tcp to the firewall:
        > firewall-cmd --add-port=8000/tcp --permanent 
        > firewall-cmd --reload
    > Go to http://192.168.50.5 on rw01 should bring up the Splunk webserver.
### Adding Data to Splunk 
    > Go into settings --> Data Inputs --> Files and Directories --> New Local File and Directory
        > In file directory write /var/log/remote-syslog
        > Instead of automatic, do select and write linux_messages_syslog
        > App Context: Do app browser 
        > Click segement in path and put the number 4
        > In the create new index click yes and then put remote-syslog
![image](https://user-images.githubusercontent.com/62860262/107234900-2513f880-69f2-11eb-8bce-245afa51d272.png)
 
        > Should look like this.
### Enable SSH login on fw01
    > On the vyos system: Go into configure mode
        > Use: set service ssh listen-address 10.0.17.143
        > commit and save
### Generate auth logs on vyOS and web01
    > Open putty on the Champlain VDI 
    > Connect to the jump box 192.168.4.32:2222
    > Cyber local login, then ssh to vyos and then ssh into web01 using their IPs
### To search on Splunk examples:
    > index="remote-syslog" processes="sshd" "fw01-noahstiles" OR "web01-noahstiles"
    > index="remote-syslog" 
    > If the times are messed up, your machines are probably in different time zone
        > I fixed this issue by changing the time zone on fw01, web01, and log01 to Eastern Standard time


