### Commands to initialize and view the flash file system
    > Connect to switch using minicom -s
    > Power off the switch while connected to minicom and hold the mode button until you get "The system has been ..."
    > When in recovery mode run:
        > flash_init (it mounts the flash file system)
    > To view the contents of the flash run:
        > dir flash
### Commands to delete the switch configuration file and VLAN database
    > After seeing the contents of the flash, to delete the switch config file run:
        > del flash:config.txt (or whatever the file is labeled)
    > To delete the VLAN database run:
        > del flash:vlan.dat
### Commands to rename the switch configuration file
    > After setting up the switch with IP address, a 'enable secret *password*, login, 'service password-encryption', you need to save the settings!
    > Run: copy running-config startup-config and name it to whatever you would like. 
   
### How to reset an unknown password on a switch
    > > Let's say you don't remember the password!
        > In recovery mode run mount (initialize flash)
        > To rename config.text run: 'rename flash:config.txt flash:config.old'
        > Then type boot 
        > Press no and the in enable mode run rename flash:config.old flash:config.text
        > Then copy the former config into running memory
            > copy flash:config.text system:running-config 
            > Then you just need to set a new password and you are all set!