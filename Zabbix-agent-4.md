# Zabbix Agent 4.0

## Debian - Repositorios
    https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/

    * Debian 10.0
    wget https://repo.zabbix.com/zabbix/4.0/debian/pool/main/z/zabbix-release/zabbix-release_4.0-3%2Bbuster_all.deb

#### Install Zabbix server, frontend, agent
    * Apache/MySQL
    apt install zabbix-agent

### Configuration
vim /etc/zabbix/zabbix-agent.conf
...