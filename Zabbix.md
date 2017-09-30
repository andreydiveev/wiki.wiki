Ubuntu 14.04 LTS:

    # wget http://repo.zabbix.com/zabbix/2.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_2.2-1+trusty_all.deb
    # dpkg -i zabbix-release_2.2-1+trusty_all.deb

Debian 7 (Wheezy):

    # wget http://repo.zabbix.com/zabbix/2.2/debian/pool/main/z/zabbix-release/zabbix-release_2.2-1+wheezy_all.deb
    # dpkg -i zabbix-release_2.2-1+wheezy_all.deb

Debian 8 (Jessie):

    # wget http://repo.zabbix.com/zabbix/3.0/debian/pool/main/z/zabbix-release/zabbix-release_3.0-1+jessie_all.deb
    # dpkg -i zabbix-release_3.0-1+jessie_all.deb

Debian 9 (Stretch):

    wget http://repo.zabbix.com/zabbix/3.0/debian/pool/main/z/zabbix-release/zabbix-release_3.0-2+stretch_all.deb
    dpkg -i zabbix-release_3.0-2+stretch_all.deb

Install:
   
    # apt-get update
    # apt-get install snmpd snmptt zabbix-server-mysql zabbix-frontend-php zabbix-agent
    
    # export ZABBIX_SERVER_IP="$(dig +short zabbix.example.org)"
    
    # sed -i "s/Server=127.0.0.1/Server=$ZABBIX_SERVER_IP/g" /etc/zabbix/zabbix_agentd.conf
    # sed -i "s/ServerActive=127.0.0.1/ServerActive=$ZABBIX_SERVER_IP/g" /etc/zabbix/zabbix_agentd.conf
    
    # service zabbix-agent restart
    # service zabbix-server start
    
    # ln -s /usr/share/zabbix/ /var/www/zabbix
    
    # mysql -uroot -p
    create database zabbix character set utf8 collate utf8_bin;
    grant all privileges on zabbix.* to zabbix@"%" identified by 'password';
    \q
    
    # apt-get source zabbix-server-mysql
    # cd zabbix-*
    # cd database/mysql
    # mysql -uzabbix -p zabbix < schema.sql
