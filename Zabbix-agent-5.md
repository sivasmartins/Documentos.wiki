# Zabbix Agent 5.0

## Debian - Repositorios
    https://repo.zabbix.com/zabbix/5.0/debian/pool/main/z/zabbix-release/

    * Debian 10.0
    wget https://repo.zabbix.com/zabbix/5.0/debian/pool/main/z/zabbix-release/zabbix-release_5.0-1%2Bbuster_all.deb

#### Install Zabbix server, frontend, agent
    apt install zabbix-agent

### Configuration
vim /etc/zabbix/zabbix-agent.conf

    ...

## CentOS - Repositorios
    https://repo.zabbix.com/zabbix/5.0/rhel/8/x86_64/

    * CentOS 8.0
    rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/8/x86_64/zabbix-release-5.0-1.el8.noarch.rpm
    dnf clean all

#### Install Zabbix Agent
    apt install zabbix-agent

### Configuration
vim /etc/zabbix/zabbix-agent.conf

# Monitoramento Mysql com Agente

cp /usr/share/doc/zabbix-agent/userparameter_mysql.conf /etc/zabbix/zabbix-agent.d/

    CREATE USER 'zabbixmon'@'%' IDENTIFIED BY '<sua_senha>';
    GRANT USAGE,REPLICATION CLIENT,PROCESS,SHOW DATABASES,SHOW VIEW ON *.* TO 'zabbixmon'@'%';
    FLUSH PRIVILEGES;
    quit;

    mkdir -p /var/lib/zabbix
    chown zabbix. -R /var/lib/zabbix/

    vim /var/lib/zabbix/.my.cnf
    [client]
    user=zabbixmon
    password=

systemctl restart zabbix-agent

    #Teste
    su zabbix -s /bin/bash
    zabbix_agentd -t mysql.ping[localhost,3306]

### Erro
    mysql -u root -p
    use mysql;
    UPDATE user SET plugin='mysql_native_password' WHERE User='root';
    FLUSH PRIVILEGES;
    exit;
systemctl restart mysql