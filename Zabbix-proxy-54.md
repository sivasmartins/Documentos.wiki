# Zabbix Proxy 5.4

## Debian - Repositorios
    https://repo.zabbix.com/zabbix/5.4/debian/pool/main/z/zabbix-release/

    * Debian 10.0
    wget https://repo.zabbix.com/zabbix/5.4/debian/pool/main/z/zabbix-release/zabbix-release_5.4-1+debian10_all.deb
    dpkg -i zabbix-release_5.4-1+debian10_all.deb
    apt update

#### Apache/MariaDB
  
    * DB
    apt install mariadb-server -y
    * Server/Frontend
    apt install zabbix-proxy-mysql -y

    * Root password mysql
    mysql_secure_installation

    * Create initial database
    mysql -uroot -p
    password
    mysql> create database zabbix character set utf8 collate utf8_bin;
    mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'zabbix';
    mysql> quit;

    zcat zcat /usr/share/doc/zabbix-proxy-mysql/schema.sql.gz | mysql -uzabbix -p zabbix

    * Configuration
    vim /etc/zabbix/zabbix_proxy.conf
    ProxyMode=0
    Server=x.x.x.x
    DBHost=localhost
    DBName=zabbix
    DBUser=zabbix
    DBPassword=zabbix

