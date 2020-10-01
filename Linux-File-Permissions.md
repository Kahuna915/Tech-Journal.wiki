# Linux File Permissions
## How To Create Groups, add members to the groups
    > Use the command groupadd *Groupname*
    > To add a user to a group the command is:
    > usermod -a -G *groupname* *username*
### Adjusting the rwx permissions and file permissions
    > Basically there is ----------- 
    > The first dash represents a file if it isn't a file it is a directory
    > The next three are the user read, write, execute access, the next three are rwx for groups and the final three are for other people on the system   
    > To change this we use chmod ugo+rwx *path of file/directory*
    > To take away access you do chmod ugo-rwx *path of file/directory*
### File permissions for non root
    > Say you are in a group to and you don't want people to see your file you can limit access to your own group! Using the same format.
### Trouble Shooting
    > I had one problem in which I created the files as root and root didn't work for setting the permissions on a file for a group. I had to switch the file to a user using: chown command 
