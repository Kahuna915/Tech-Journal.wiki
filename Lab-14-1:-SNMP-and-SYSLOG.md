### Commands to set the Read-Only and Read-Write community string names
    > snmp-server community nameofcommunity RO
    > snmp-server community nameofcommuntiy RW
### How to GET and SET settings via SNMP
    > Go to SNMP Management Station - Desktop - MIB Browser 
        > Go to advanced and fill in the info for the communities you created
    > Click okay
    > Select an object and then hit Get and go and it querys for the result
    > Change GET to set
    > set value for anything and select ok and go
### How to configure SYSLOG on a router
    > From config t (globaal config)
    > suppress logging to console with 'no logging console'
    > Configure router to use timestamps on log and debug messages
        > service timestamps log datetime msec
        > service timestamps debug datetime msec
    > Log events related to enabling privileged mode with 'logging userinfo'
    > Set logging to the highest level with 'logging trap debugging'
    > Configure the router to log to the syslog server with 'logging A.B.C.D' where ABCD is the IP of the syslog server
    > Finally run 'logging on'
