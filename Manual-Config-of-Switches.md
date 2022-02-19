## Console to switch:
    > To console to a switch with PuTTY, we need to change our connection type to serial, and find the COM number related to our usb and connected switch, and enter it. 
    > The starting settings should be good, but flow control should be changed to None.

# Resetting the Switch aka fresh boot
    > flash_init
    > dir flash: #shows flash directory
    > del flash:config.text #deletes previous config settings
    > del flash:vlan.dat #deletes vlan configs
    > boot
# Basic Switch Modes
    > enable #enable editing
    > config t #config terminal
# Basic switch config commands
    > hostname (hostname) #set hostname
    > vlan (number) #to set up vlan
    > vlan (name) # name of vlan
    > interface range gigabitethernet 1/0/x-y 
    > switchport access vlan x
    > ip routing
    > interface vlan x
    > ip address x.x.x.x subnet_mask
    > switchport trunk encapsulation dot1q #enables trunk ports (needs to be done on port interface or range)
# Save config
    > copy running-config startup-config OR copy run start #copies the current config to starting config so it is enabled on boot.

### Problems that arose
    > vtp off #disables client mode, use if you cannot edit VLANs.
    > Wasn’t able to ping at first - I had to set a static IP 
### Other key notes
    > delete command
    > ? (brings up options of all tabale things)