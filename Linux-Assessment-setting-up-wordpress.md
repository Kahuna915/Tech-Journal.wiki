* [[Securing SSH]]
* [[Joining a linux domain]]
    > Make sure to add DNS RECORD!
# Adding Privaleged user
    > Type useradd "nameoftheuser"
    > To give "nameofuser" a password tpype passwd "nameofuser"
## Giving admin privalges to "nameofuser"
    > Type "usermod -aG wheel "nameofuser"
# How to Install PHP 5.6 on CentOS 7
    > yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    > yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
    > yum install yum-utils
    > yum-config-manager --enable remi-php55   [Install PHP 5.5]
    > yum-config-manager --enable remi-php56   [Install PHP 5.6]
    > yum-config-manager --enable remi-php72   [Install PHP 7.2]

    > yum-config-manager --enable remi-php56   [Install PHP 5.6]
    > yum install php php-mcrypt php-cli php-gd php-curl php-mysql php-ldap php-zip php-fileinfo
    > To check the version: php -v

# Install Apache
    > yum install httpd
    > firewall-cmd --permanent --add-port=80/tcp | firewall-cmd --permanent --add-port=443/tcp
    > firewall-cmd --reload
    > systemctl enable httpd

# Install MySQL(MariaDB)
    > yum install mariadb-server mariadb
    > systemctl start mariadb
    > mysql_secure_installation
    > New password: *password*
    > Re-enter new password: *password*
    > For everything else hit enter for the defaults 👍 
    > systemctl enable mariadb.service
## Install PHP
    > yum install php php-mysql
    > systemctl restart httpd.service
### Lets test to see if your PHP web server works
    > vi /var/www/html/info.php
    > In that file write: <?php phpinfo(); ?>
    > Make sure to: 
    > sudo firewall-cmd --permanent --zone=public --add-service=http 
    > sudo firewall-cmd --permanent --zone=public --add-service=https
    > sudo firewall-cmd --reload
    > Go to http://ipaddress/info.php
    > If it works delete the file: rm /var/www/html/info.php

# How To Install WordPress on CentOS 7
    >  Logging into MySQL
    > mysql -u root -p
    > CREATE DATABASE *wordpress*;
    > CREATE USER *wordpressuser*@localhost IDENTIFIED BY *'password'*;
    > GRANT ALL PRIVILEGES ON *wordpress*.* TO *wordpressuser*@localhost IDENTIFIED BY *'password'*;
    > FLUSH PRIVILEGES;
    > exit
## Installing WordPress
    > yum install php-gd
    > sudo service httpd restart
    > cd ~ 
    > yum install wget
    > wget http://wordpress.org/latest.tar.gz
    > tar xzvf latest.tar.gz
    > yum install rsync
    > rsync -avP ~/wordpress/ /var/www/html/
    > mkdir /var/www/html/wp-content/uploads
    > chown -R apache:apache /var/www/html/*
### Configuring WordPress
    > cd /var/www/html
    > cp wp-config-sample.php wp-config.php
    > nano/vi wp-config.php
    > Make sure to change these to your setup:

![image](https://user-images.githubusercontent.com/62860262/98995970-28d1d500-2500-11eb-804e-95bc3d56aa2d.png)

    > Go to your IP!
    > Set it up!