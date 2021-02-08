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
