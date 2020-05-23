# Zabbix Agent 4.0

## Debian - Repositorios
    https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/

    * Debian 10.0
    wget https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/zabbix-release_4.0-3%2Bbuster_all.deb

#### Install Zabbix Agent
    apt install zabbix-agent

### Configuration
vim /etc/zabbix/zabbix-agent.conf

    ...

## CentOS - Repositorios
    https://repo.zabbix.com/zabbix/4.0/rhel/8/x86_64/

    * CentOS 8.0
    rpm -Uvh https://repo.zabbix.com/zabbix/4.0/rhel/8/x86_64/zabbix-release-4.0-2.el8.noarch.rpm
    dnf clean all

#### Install Zabbix Agent
    apt install zabbix-agent

### Configuration
vim /etc/zabbix/zabbix-agent.conf

    ...