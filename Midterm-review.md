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