[Linux sheet](https://docs.google.com/document/d/1sL_Xm7usHNV56pvaX3w7zwgQ1x0wwIr_bKYkdPxSwwA/edit?usp=sharing)

### Linux review
    > / (root directory)
    > rmdir (removes diretory)
    > tar (creating, listings, and retrieving from archive files
    > chmod (changes permissions of the file that you own)      
    > chown (changes the ownership of the file/folder)
    > | (pipe command pushes output of command as the input of another)
    > man (gets information about other commands)

### Linux imaging and working with disk images
    > In linux raw disk representation is /dev/sdX (x = a,b,c,...)
    > In linux mounted volumes look like /dev/sdX# (x =a,b,c,.... # = 0,1,2,...
    > To list disks run (fdisk -l) (must be root)

![image](https://user-images.githubusercontent.com/62860262/136284849-cd98a597-ce2c-4e05-b8eb-7c18d55ac3a1.png)

    > Useful commands to query disks/volumes
        > lsblk
    > dd if=<input> of=<output> [options] (copies blocks from input to output, input/output can be file or disk or partition/volume)
    > Example:
        > dd if=dev/sda of=image.dd
    > dd option noerror (conv=noerror)
        > Allows dd to continue without halting on errors, always use this!

## Imaging vs Cloning
    > Disk Imaging: Creates a large compressed file of your drive. You can then restore this file to bring your drive back to life.
    > To restore an image to the disk: dd if=image.dd of=diskPath
        > You can have multiple disk images on the same disk
    > Disk Cloning: Cloning creates an exact, uncompressed replica of your drive. If a hard drive fails, you can remove it and replace it with the cloned drive.  

### Disk Commands
    > To view disks and partitions on your systems
        > fdisk -l
    > To view a portion on a disk
        > fdisk -l /dev/sdX (x = a,b,c,...
    > Let us say you created a new disk to your machine. After starting the machine the disk appeared on the system as /dev/sdb. Let us create the partition on the device. 
        > fdisk /dev/sdb
        > Type the letter m to view the help menu and see options to create the partition
        > Type letter n to add the new partition
        > Click enter to keep all other partition values as default. 
        > Before exiting type w to save the changes
    > Use the command lsblk to view current disks and partitions
    > To add a file system to the partition (an EXT4) we use,
        > sudo mkfs.ext4 /dev/sdb1
        > The new partition will have the number 1
    > Now we need to mount the created partition using the mount command. The command requires a destination folder on the system. So create a directory. and run:
        > mount /dev/sdb1 ~/Desktop/mountDirectory 

### How to clone
    > You have to use 'dd' to create a clone of an entire disk. 
        > dd if=/dev/sdd of=/dev/sdb conv=noerror,sync bs=1M
### Netcat reminders
    > Make sure to have your firewall turned off so the exe file does not get deleted.
    > To get netcat to work on the same machine run:
        > nc -l 4000 (or any port)
        > on the other connect using the IP address
        > nc 192.168.169.128 4000 (make sure the ports are the same)
    > To send a file from ubuntu to windows, first go to the directory and run:
        > echo "hello from ubuntu" > file.txt
        > nc -l -p 5000 < file.txt
    > In windows move to where the nc.exe file is located and run:
        > nc.exe 192.168.169.128(Ip address of Ubuntu) 5000 > redirectedFile.txt