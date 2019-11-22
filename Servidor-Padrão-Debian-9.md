## Pacotes

### Stretch - Debian 9

vi /etc/apt/sources.list
    
    deb http://ftp.br.debian.org/debian/ stretch main non-free contrib
    deb http://security.debian.org/debian-security stretch/updates main contrib non-free
    deb http://ftp.br.debian.org/debian/ stretch-updates main contrib non-free
    deb http://ftp.br.debian.org/debian/ stretch-backports main contrib non-free

Atualização dos pacotes

    apt update
    apt upgrade -y

Pacotes básicos

    apt install -y vim aptitude openssh-server less psmisc lsof pciutils ntp telnet rpcbind libpam-cracklib rcconf sysstat

Compactadores

    aptitude install -y unace unrar zip unzip p7zip-full p7zip-rar sharutils rar uudeview mpack arj cabextract

Firmwares

    aptitude install -y firmware-linux firmware-linux-free firmware-linux-nonfree

#### SSH

vim /etc/ssh/sshd_config

    PermitRootLogin yes

#### Editor

Vim

    vim /etc/vim/vimrc

#### Editor Padrão

Sistema

    update-alternatives --config editor

Crontab

    select-editor

#### Identificação

* Hostname

vim /etc/hostname

    srv-xxx

* Hosts

vim /etc/hosts

    127.0.0.1	localhost
    127.0.1.1	srv-xxx

* Motd

vim /etc/motd

    (manter só a 1ª linha)

* Issue

vim /etc/issue

    SUbstituir a informação

* Rc.local

vim /etc/rc.local

    clear

#### Shell

* Bashrc

vim ~/.bashrc

    export PS1='\H:\w\$ '
    umask 022
    export LS_OPTIONS='--color=auto'
    alias ls='ls $LS_OPTIONS'
    alias rm='rm -i'
    alias cp='cp -i'
    alias mv='mv -i'
    export HISTSIZE=9999
    export HISTFILESIZE=999999
    export HISTCONTROL=ignoreboth
    export HISTSIZE=1000
    shopt -s histappend

Profile

    echo "export TMOUT=900" >> /etc/profile

#### NTP

* ntpd

vim /etc/ntp.conf

    driftfile /var/lib/ntp/drift
    statsdir /var/log/ntpstats/
    statistics loopstats peerstats clockstats
    filegen loopstats file loopstats type day enable
    filegen peerstats file peerstats type day enable
    filegen clockstats file clockstats type day enable
    server a.ntp.br iburst
    server b.ntp.br iburst
    server c.ntp.br iburst
    restrict default kod notrap nomodify nopeer


Habilitar

    echo NTPD_OPTS='-g' > /etc/default/ntp

Reiniciar serviço

    /etc/init.d/ntp restart

ntpdate

    aptitude purge ntp
    aptitude install ntpdate

Alterar contrab

crontab -e

    00,30 * * * * root /usr/sbin/ntpdate a.ntp.br

#### SSH

Copiar chaves de Acesso

    scp /chave de acesso/authorized_keys 192.168.x.x:/destino

Permissões

    chmod 600 /root/.ssh/authorized_keys

SSH Server

vim /etc/ssh/sshd_config

    Port 22
    Protocol 2
    HostKey /etc/ssh/ssh_host_rsa_key
    LoginGraceTime 2m
    PermitRootLogin without-password
    #PermitRootLogin yes
    StrictModes yes
    MaxAuthTries 6
    PubkeyAuthentication yes
    AuthorizedKeysFile .ssh/authorized_keys
    PasswordAuthentication no
    PermitEmptyPasswords no
    UsePrivilegeSeparation yes
    Subsystem sftp /usr/lib/sftp-server
    AllowUsers root

Chaves

    ssh localhost
    (no)

Logout

    cp /etc/skel/.bash_logout ~ 

#### Fuso Horário

Reconfigurar horario

    dpkg-reconfigure tzdata; /etc/init.d/ntp stop; ntpd -q -g; hwclock --systohc; /etc/init.d/ntp start; date

#### Cron

Alterar cron

crontab -e

     CRONTZ=""

vim /etc/crontab

    MAILTO=

Alteração do Nome do Servidor (caso necesssário)

vim /etc/hosts

vim /etc/hostname

hostname

ping `hostname`

    rm -f /etc/ssh/ssh_host*

Reconfigurar

    dpkg-reconfigure openssh-server

### Notificação

* Exim

vim /etc/exim4/update-exim4.conf.conf

    dc_eximconfig_configtype='smarthost'
    dc_other_hostnames=
    dc_local_interfaces='127.0.0.1'
    dc_readhost=
    dc_relay_domains=
    dc_minimaldns='false'
    dc_relay_nets='127.0.0.1'
    dc_smarthost='smtp.dominio.com.br'
    CFILEMODE='644'
    dc_use_split_config='false'
    dc_hide_mailname='false'
    dc_mailname_in_oh='true'
    dc_localdelivery='mail_spool'

Configurando usuário de envio
    
    echo "smtp.dominio.com.br:email@dominio.com.br:SENHA" > /etc/exim4/passwd.client

Aliases

    echo "root: email@dominio.com.br" >> /etc/aliases

Gerar novo aliase

    newaliases

Nome do Servidor

    echo "srv-xxx" > /etc/mailname

Email

    echo "root: root@dominio.com.br" > /etc/email-addresses

Reiniciar serviço

    /etc/init.d/exim4 restart

Teste

    date | mail -s "teste `hostname`" destino@dominio.com.br

### Smart 

    aptitude install -y smartmontools

Habilitar Smart (Bios)

    smartctl --smart=on --offlineauto=on --saveauto=on /dev/sda
    smartctl --smart=on --offlineauto=on --saveauto=on /dev/sdb...

Testar suporte

    smartctl --all /dev/sda | grep "SMART support"

Caso não for identificado

    aptitude purge smartmontools

Configuração

vim /etc/default/smartmontools

    enable_smart="/dev/sda" ou enable_smart="/dev/sda /dev/sdb"
    start_smartd=yes
    echo "/dev/sda -a -m email@dominio.com.br -s S/../../7/01" > /etc/smartd.conf
    /etc/init.d/smartmontools restart

Testes

    smartctl -i /dev/sdx # Modelo, nº de série, versão de firmware e status
    smartctl -a /dev/sdx # Auto teste: SMART overall-health self-assessment test result: PASSED
    smartctl -l error /dev/sdx # Busca por erros no log do smart
    smartctl -t short /dev/sdx # Teste curto (2min)
    smartctl -t long /dev/sdx # Teste long (2h)
    smartctl -l selftest /dev/sdx      # Mostrar o resultado do teste
    smartctl -H /dev/sdx | grep result # Mostrar o resultado interno: em caso de passed o disco esta ok

### Sysstat

Habilitar

    echo ENABLED="true" > /etc/default/sysstat

Reiniciar Serviço

    /etc/init.d/sysstat restart

### Sar

    sar
