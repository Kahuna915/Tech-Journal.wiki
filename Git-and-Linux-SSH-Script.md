# Part 1. Git
    > Install git on docker01 
        > sudo apt-get git
    > git clone *link to your github repositroy* https://github.com/Kahuna915/Tech-Journal
    > Create a directory structure:
        > mkdir -p /Tech-Journal/SYS265/docker01
    > Create a readme file and push it to your GitHub page
        > echo "this is my machine" >> README.md
        > The ">>" is referred to as Gator in linux appends the file 
            > From here do git add .
            > Then sudo git commit -m "added a readme" (The "*Can be anything you want to name it*")
            > Finally git push
            > To delete the file do rm
            > To recover the file run git checkout . (which recovers all files)
### Git on Windows
    > Download git & open git bash
    > Change directories to /Desktop
        > git clone https://github.com/Kahuna915/Tech-Journal
    > Lets make a new directory for our new windows machine:
        > mkdir /Desktop/Tech-Journal/SYS265/*windowsmachine*
    > Lets make a README.md file with our hostname in it
        > echo $HOSTNAME >> README.md
        > git add .
        > git status (tells you files we modified)
        > git commit -m "hostname of our machine"
        > git push
    > Git Pull time:
        > Our repository on docker is out of sync(not up to date with our GitHub repository)
        > git pull on docker and that should fix it, run it as a privileged user

# Hardening SSH
    > First repeat the steps above on web01 and create a README.md file and pull the rest of your systems.
    > On web01 go into the SYS265 directory from here we are going to make two directories at once!
        > mkdir -p linux/{public-keys,centos7}
    > Time to make a script!
        > cd into centos7 and create a script named secure-ssh.sh
        > Make sure to mod it so we can execute it!
            > chmod +x centos7/secure-ssh.sh
### RSA Keypair 
    > On web01 in the public-keys directory run:
        > ssh-keygen -t rsa -C "sys265"
        > Add, commit and push your public key to github
### Hardening Script
    > Change directory into Tech-Journal on docker then update our repository using git pull
    > Create a script that creates a user using your input. 
    > Make sure the user can use keys for authentication
    > Then disable root login in the script

    > I attached my script below but try it before you use it. 
  


![image](https://user-images.githubusercontent.com/62860262/110373239-47af2680-801d-11eb-9698-b2d062e31a32.png)
