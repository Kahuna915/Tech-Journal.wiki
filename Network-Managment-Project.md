## Step 1: Ensure to Disable SELinux
    > vi /etc/selinux/config
    > Change SELINUX= ENABLED --> SELINUX=disabled
    > Restart your whole machine
## Step 2: Download and install and Enable REPOs
    > mkdir download
    > cd download/
    > Run: sudo yum install epel-release -y
    > wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
        > sudo yum install rem-release-7.rpm -y
## Step 3: Install Apache HTTPD On Server
    > sudo yum install httpd httpd-devel -y
    > sudo firewall-cmd --permanent --zone= --add-port=80/tcp
    > sudo firewall-cmd --reload
    > sudo systemctl start httpd
    > sudo systemctl enable httpd
## Step 4: Install SNMP and RRDTool
    > sudo yum  install -y net-snmp net-snmp-utils net-snmp-libs rrdtool net-snmp-devel    
    > sudo systemctl enable snmpd
    > sudo systemctl start snmpd
## Step 5: Install MariaDB Server and Create a Database for Cacti
    > sudo yum install mariadb mariadb-server mariadb-devel -y
    > sudo systemctl enable mariadb
    > sudo systemctl start mariadb
    > mysql_secure_installation
        > Set root password: Y
        > *type your password*
        > Just hit enter until you are out of mariadb
    > mysql -uroot -p
    > create database cactidb;
    > grant all privileges on cactidb.* to cactiuser@localhost identirfied by 'cactipwd';
    > flush privileges;
    > exit;
        > mysql -uroot -p mysql < /usr/share/mysql/mysql_test_data_timezone.sql (MARIADB password)
        > mysql -uroot -p 
            > grant select on mysql.time_zone_name to cactiuser@localhost;
            > flush privileges;
            > exit;

### Modifying database parameters for better performance:
    > vi /etc/my.cnf.d/server.cnf     
    > Right under [mysqld] add these lines:
        > collation-server = utf8_general_ci
        > init-connect='SET NAMES utf8'
        > character-set-server = utf8
        > max_heap_table_size = 128M
        > max_allowed_packet = 16777216
        > tmp_table_size = 64M
        > join_buffer_size = 64M
        > innodb_file_per_table = on
        > innodb_buffer_pool_size = 512M
        > innodb_doublewrite = off
        > innodb_additional_mem_pool_size = 80M
        > innodb_lock_wait_timeout = 50
        > innodb_flush_log_at_trx_commit = 2
   > Make sure each line is tabbed and indented!!! 
   > Save the file!

![image](https://user-images.githubusercontent.com/62860262/108429280-c169a680-720d-11eb-8a75-55ecc28f57f6.png)

## Step 6: Install PHP and packages:
    > sudo yum install -y php-mysql php-pear php-common php-gd php-devel php php-mbstring php-cli php-intl php-snmp
    > vi /etc/php.ini 
        > :set nu
        > :878 
        > Insert get rid of commentor on date.timezone=
            > date.timezone=America/New_York
        > Save and exit file
## Step 7: Install and configure Cacti
    > sudo yum install cacti -y
    > cd /usr/share/doc/cacti-(hit tab)
    > ll
    > mysql -uroot -p cactidb < cacti.sql
    > cd /ysr/share/cacti/include/
    > vi config.php
        > $database_default ='cactidb';
        > $database_username = 'cactiuser';
        > $database_password = 'cactipwd';
        > Save and exit file 
    > cd /etc/cron.d/
    > vi cacti
        > uncomment and change the 5 to a 1
    > save and exit
    > cd /etc/httpd/conf.d
        > vi cacti.conf
            > Change Require host localhost to Require all granted
            > Then a little further down change allow form localhost to Allow from All
         > Save and exit!

    
    