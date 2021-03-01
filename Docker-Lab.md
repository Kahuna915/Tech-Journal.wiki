## Containerization with Docker
    > Set network adapter to sys265 LAN
    > sudo vi /etc/netplan/00-installer-config.yaml

![image](https://user-images.githubusercontent.com/62860262/109512578-39d43100-7a72-11eb-97b8-327b315e6dda.png)

    > add a user sudo adduser noah
    > It prompts for all information give it a password
    > sudo usermod -aG sudo noah ( you can also type the letters for sudo, and other groups.)
    > Just like: sudo usermod -aG 4,24,27,30,46,116 noah (each number represents a different control group)
    > vi /etc/hostname
    > update cloud.cfg
    > Or set-hostname docker01-noahstiles
    > Make sure to reboot the system
    > Go add a A and PTR dns record.
    > Disable remote root ssh   
 ## How to Install and Use Docker on Ubuntu 20.04
    > sudo apt update
    > sudo apt install apt-transport-https ca-certificates curl software-properties-common
    > curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    > sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
    > sudo apt update
    > apt-cache policy docker-ce
    > sudo apt install docker-ce
    > sudo systemctl status docker
## Executing Docker command without sudo 
    > sudo usermod -aG docker ${USER}
    > su - ${USER}
    > id -nG
    > sudo usermod -aG docker username
## Using the Docker command:
    > type docker and then double hit tab and then you see everything
### docker hello world!
    > docker run hello-world

## How to install and use Docker Compose
    > sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    > sudo chmod +x /usr/local/bin/docker-compose
    > docker-compose --version
    > docker run --rm archlinux:latest /bin/echo "hello sys265"
    > docker images
## Docker Arch Linux Container
    > cat /etc/lsb-release
    > echo "Current Kernel is:$(uname -a)"
    > docker run -it archlinux /bin/unasme -a 
    > docker run -d -P training/webapp python app.py
    > docker ps

## Docker Networking
    > Add 32768 to the firewall 
    > Then go to docker01-noahstiles:49153 or whichever port is present in docker ps
    > docker ps 
    > docker stop gracious_pascal
    > docker ps
# Compose and WordPress
    > mkdir wordpress
    > cd into wordpress 
    > create file docker-compose.yml

![image](https://user-images.githubusercontent.com/62860262/109515942-a7359100-7a75-11eb-9644-27a28abbaf1e.png)
    
    > Do it faster with WINSCP create a notepad.txt file scp it to our docker-machine and then cp it into docker-compose.yml
    > When all set run docker-compose up -d
    > Go to the browser and type in your docker01-noahstiles:8000
    > And complete the setup

### Basic Docker commands
    > docker ps
        > basically you can see the services run and what port
    > docker stop, start, rm, pause, they are all basic commands and basically do with how you say.
    > docker-compose up -d, this starts up the program using the docker-compose.yml file and runs containers in the background