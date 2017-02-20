Open port

    $ iptables -I INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
    $ service iptables save
    $ /etc/init.d/iptables restart

Install Zabbix Agent

    $ yum install http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-agent-3.0.1-1.el6.x86_64.rpm

Netinstall URL

   http://mirror.yandex.ru/centos/6.8/os/x86_64/images/install.img