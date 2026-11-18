# Zabbix Server 8.0

## Debian - Repositorios
    https://repo.zabbix.com/zabbix/8.0/release/debian/

    * Debian 13.0
    wget https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb
    dpkg -i zabbix-release_latest_8.0+debian13_all.deb

#### Install Zabbix server, frontend, agent - Mysql/MariaDB
    * Apache/MySQL
    apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
    apt install mariadb-server

#### Create initial database
##### Mysql
    # usuario/senha zabbix    
    mysql -uroot -p
    mysql> create database zabbix character set utf8mb4 collate utf8mb4_bin;
    mysql> create user zabbix@localhost identified by 'password';
    mysql> grant all privileges on zabbix.* to zabbix@localhost;
    mysql> set global log_bin_trust_function_creators = 1;
    mysql> quit;    
    -----
    
    zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
    -----
    After import database schema: disable log_bin_trust_function_creators
    # mysql -uroot -p
    password
    mysql> set global log_bin_trust_function_creators = 0;
    mysql> quit;

#### Configure the database for Zabbix server
    vim /etc/zabbix/zabbix_server.conf
    DBPassword=zabbix

#### Start Zabbix server
    systemctl restart zabbix-server zabbix-agent apache2
    systemctl enable zabbix-server zabbix-agent apache2

#### Open Zabbix UI Web Page
    http://host/zabbix
