### log01
    > On splunk
    > Go into settings --> Data Inputs --> TCP --> New Local TCP
        > Port:514
        > Source Type: Structured->_json
        > Create New Index->Index Name: windows-json
### mgmt01
     > On google chrome create a proxy 

![image](https://user-images.githubusercontent.com/62860262/109510989-9cc4c880-7a70-11eb-985c-2704647d9c3f.png)
  
     > download nxlog-ce
     > First backup the nxlog.conf file
     > Then edit the nxlog.conf, run as administrator
     > Copy and paste the conf file from 10.0.17.3/sec350
     > Then save it!
## The nxlog service
     > Open services start the nxlog service or restart it and set it to automatically. 
### Make sure it is working:
     > On splunk search index="windows-json" failed 
     > Login to mgmt01 with the wrong password.