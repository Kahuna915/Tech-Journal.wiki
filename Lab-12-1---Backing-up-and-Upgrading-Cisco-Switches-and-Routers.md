### How to view the contents of the "flash" directory on a switch
    > Run 'dir flash:' or 'show flash'
### How to use TFTP to copy an IOS image file from a switch to a server
    > run copy flash tftp
        > Source Filename: Name of the image(.bin) file. Copy and paste from the output of show flash
        > Address of remote host: IP address of TFTP server
        > Destination filename: If not changing just hit enter
### How to set variables in ROMMON mode
    > After deleting the flash:'delete flash:*filename_of_image*, run 'reload'
    > variable_name=setting
        > IP_ADDRESS :  IP address assigned to the router.
        > IP_SUBNET_MASK :- Must match with the subnet of TFTP Server.
        > DEFAULT_GATEWAY :- For this process it would be IP 
### How to use "tftpdnld" to retrieve an image file from a server
    > After variables are all set:
        > run 'tftpdnld' and select yes
        > If it worked run 'reset'
### How to specify what image a switch should boot from
    > In config run: 'boot system flash:name_of_IOS-file'
    > 'copy run start'
    > 'reload'